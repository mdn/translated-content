---
title: arguments.callee
short-title: callee
slug: Web/JavaScript/Reference/Functions/arguments/callee
l10n:
  sourceCommit: ca6052779ddca9f6d99665f12c39aa2d85d85733
---

> [!NOTE]
> L'accesseur `arguments.callee` en [mode strict](/fr/docs/Web/JavaScript/Reference/Strict_mode) lève une {{JSxRef("TypeError")}}. Si une fonction doit se référencer elle-même, donnez soit un nom à [l'expression de fonction](/fr/docs/Web/JavaScript/Reference/Operators/function) ou utilisez une [déclaration de fonction](/fr/docs/Web/JavaScript/Reference/Statements/function).

La propriété de données **`arguments.callee`** contient la fonction en cours d'exécution à laquelle appartiennent les arguments.

## Valeur

Une référence à la fonction en cours d'exécution.

{{js_property_attributes(1, 0, 1)}}

> [!NOTE]
> `callee` est une propriété de données uniquement dans les fonctions non strictes avec des paramètres simples (dans ce cas, l'objet `arguments` est également [auto-synchronisé](/fr/docs/Web/JavaScript/Reference/Functions/arguments#affecter_aux_indices)). Sinon, c'est une propriété d'accès dont l'accesseur et le mutateur lèvent tous deux une {{JSxRef("TypeError")}}.

## Description

`callee` est une propriété de l'objet `arguments`. Elle peut être utilisée pour faire référence à la fonction en cours d'exécution à l'intérieur du corps de cette fonction. C'est utile lorsque le nom de la fonction est inconnu, comme dans le cas d'une expression de fonction sans nom (également appelée «&nbsp;fonction anonyme&nbsp;»).

(Le texte ci-dessous est largement adapté d'une [réponse Stack Overflow par olliej <sup>(angl.)</sup>](https://stackoverflow.com/questions/103598/why-was-the-arguments-callee-caller-property-deprecated-in-javascript/235760))

Les premières versions de JavaScript n'autorisaient pas les expressions de fonction nommées, et pour cette raison, vous ne pouviez pas créer une expression de fonction récursive.

Par exemple, cette syntaxe fonctionnait&nbsp;:

```js
function facteur(n) {
  return n <= 1 ? 1 : facteur(n - 1) * n;
}

[1, 2, 3, 4, 5].map(facteur);
```

mais&nbsp;:

```js
[1, 2, 3, 4, 5].map(function (n) {
  return n <= 1 ? 1 : /* qu'est-ce qui va ici ? */ (n - 1) * n;
});
```

ne fonctionnait pas. Pour contourner ce problème, `arguments.callee` a été ajouté afin que vous puissiez faire

```js
[1, 2, 3, 4, 5].map(function (n) {
  return n <= 1 ? 1 : arguments.callee(n - 1) * n;
});
```

Cependant, la conception de `arguments.callee` présente plusieurs problèmes. Le premier problème est que l'appel récursif obtient une valeur `this` différente. Par exemple&nbsp;:

```js
function fonctionSotte(recursif) {
  if (this !== globalThis) {
    console.log("C'est :", this);
  } else {
    console.log("C'est global");
  }

  if (!recursif) {
    return arguments.callee(true);
  }
}

fonctionSotte();
// C'est global
// C'est : [object Arguments]
```

De plus, les références à `arguments.callee` rendent les insertions directes et la récursivité de queue impossibles dans le cas général. (Il est possible d'y parvenir dans certains cas particuliers grâce au traçage, etc., mais même le meilleur code reste sous-optimal en raison de vérifications qui ne sont pas nécessaires autrement.)

ECMAScript 3 a résolu ces problèmes en autorisant les expressions de fonction nommées. Par exemple&nbsp;:

```js
[1, 2, 3, 4, 5].map(function facteur(n) {
  return n <= 1 ? 1 : facteur(n - 1) * n;
});
```

Cela présente de nombreux avantages&nbsp;:

- la fonction peut être appelée comme n'importe quelle autre depuis l'intérieur de votre code
- elle ne crée pas de variable dans la portée externe ([sauf pour IE 8 et versions antérieures <sup>(angl.)</sup>](https://kangax.github.io/nfe/#example_1_function_expression_identifier_leaks_into_an_enclosing_scope))
- elle offre de meilleures performances que l'accès à l'objet arguments

Le strict mode a interdit d'autres propriétés qui divulguent des informations sur la pile, comme la propriété [`caller`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Function/caller) des fonctions. Cela s'explique par le fait que regarder la pile d'appels a un seul effet majeur&nbsp;: cela rend un grand nombre d'optimisations impossibles, ou beaucoup plus difficiles. Par exemple, si vous ne pouvez pas garantir qu'une fonction `f` n'appelle pas une fonction inconnue, il est impossible d'inciser `f`.

```js
function f(a, b, c, d, e) {
  return a ? b * c : d * e;
}
```

Si l'interpréteur JavaScript ne peut pas garantir que tous les arguments fournis sont des nombres au moment de l'appel, il doit soit insérer des vérifications pour tous les arguments avant le code en incise, soit ne pas inciser la fonction. Cela signifie que tout site d'appel qui peut facilement être en incise accumule un grand nombre de garde-fous. Dans ce cas précis, un interpréteur intelligent peut réorganiser les vérifications afin de mieux les optimiser et ne pas vérifier les valeurs qui ne sont pas utilisées. Cependant, dans bien des cas, cela n'est tout simplement pas possible et l'inciser devient donc impossible.

## Exemples

### Utiliser `arguments.callee` dans une fonction récursive anonyme

Une fonction récursive doit pouvoir se référer à elle-même. En général, une fonction se réfère à elle-même par son nom. Cependant, une fonction anonyme (qui peut être créée par une [expression de fonction](/fr/docs/Web/JavaScript/Reference/Operators/function) ou le constructeur [`Function`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Function)) n'a pas de nom. Par conséquent, s'il n'y a pas de variable accessible qui s'y réfère, le seul moyen pour la fonction de se référer à elle-même est `arguments.callee`.

L'exemple suivant définit une fonction, qui, à son tour, définit et retourne une fonction factorielle. Cet exemple n'est pas très pratique, et il existe presque toujours des cas où le même résultat ne peut pas être obtenu avec des [expressions de fonction nommées](/fr/docs/Web/JavaScript/Reference/Operators/function).

```js
function creer() {
  return function (n) {
    if (n <= 1) {
      return 1;
    }
    return n * arguments.callee(n - 1);
  };
}

const resultat = creer()(5); // retourne 120 (5 * 4 * 3 * 2 * 1)
```

### Récursivité des fonctions anonymes avec un combinateur Y

Bien que les expressions de fonction puissent maintenant être nommées, les [fonctions fléchées](/fr/docs/Web/JavaScript/Reference/Functions/Arrow_functions) restent toujours anonymes, ce qui signifie qu'elles ne peuvent pas se référencer elles-mêmes sans être d'abord assignées à une variable. Heureusement, en calcul lambda, une très bonne solution permet à une fonction d'être à la fois anonyme et autoréférentielle. Cette technique s'appelle un [combinateur Y <sup>(angl.)</sup>](https://en.wikipedia.org/wiki/Fixed-point_combinator#Y_combinator). Ici, nous n'expliquons pas _comment_ il fonctionne, seulement _qu'il_ fonctionne.

```js
// Le combinateur Y: une fonction utilitaire !
const Y = (hof) => ((x) => x(x))((x) => hof((y) => x(x)(y)));

console.log(
  [1, 2, 3, 4, 5].map(
    // Enveloppe la fonction d'ordre supérieur dans le combinateur Y
    // "facteur" n'est pas le nom d'une fonction: ce nom est introduit comme paramètre
    Y((facteur) => (n) => (n <= 1 ? 1 : facteur(n - 1) * n)),
  ),
);
// [ 1, 2, 6, 24, 120 ]
```

> [!NOTE]
> Cette méthode alloue une nouvelle fermeture pour chaque itération, ce qui peut augmenter considérablement l'utilisation de la mémoire. Elle est uniquement présentée ici pour démontrer la possibilité, mais doit être évitée en production. Utilisez plutôt une variable temporaire ou une expression de fonction nommée.

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- Le guide [des fonctions](/fr/docs/Web/JavaScript/Guide/Functions)
- [Les fonctions](/fr/docs/Web/JavaScript/Reference/Functions)
- L'objet {{JSxRef("Functions/arguments", "arguments")}}
- La propriété {{JSxRef("Function.prototype.caller")}}
