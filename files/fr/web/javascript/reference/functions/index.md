---
title: Fonctions
slug: Web/JavaScript/Reference/Functions
l10n:
  sourceCommit: 389605121ed8ea78cc1878f31bbca6759cc7417d
---

De manière générale, une fonction est un «&nbsp;sous-programme&nbsp;» qui peut être _appelé_ par du code extérieur (ou du code interne dans le cas d'une récursion) à la fonction. Comme le programme lui-même, une fonction est composée d'une suite d'instructions appelée le _corps de la fonction_. Des valeurs peuvent être _passées_ à une fonction en tant que paramètres, et la fonction _retourne_ une valeur.

En JavaScript, les fonctions sont des [objets de première classe](/fr/docs/Glossary/First-class_Function), car elles peuvent être passées à d'autres fonctions, retournées par des fonctions, et assignées à des variables et des propriétés. Elles peuvent également avoir des propriétés et des méthodes comme n'importe quel autre objet. Ce qui les distingue des autres objets est que les fonctions peuvent être _appelées_.

Pour plus d'exemples et d'explications, voir le [guide JavaScript sur les fonctions](/fr/docs/Web/JavaScript/Guide/Functions).

## Description

Les valeurs de fonction sont généralement des instances de {{JSxRef("Function")}}. Voir {{JSxRef("Function")}} pour des informations sur les propriétés et méthodes des objets `Function`. Les valeurs appelables font que [`typeof`](/fr/docs/Web/JavaScript/Reference/Operators/typeof) retourne `"function"` au lieu de `"object"`.

> [!NOTE]
> Toutes les valeurs appelables ne sont pas des instances de `Function`. Par exemple, l'objet `Function.prototype` est appelable mais n'est pas une instance de `Function`. Vous pouvez également définir manuellement la [chaîne de prototypes](/fr/docs/Web/JavaScript/Guide/Inheritance_and_the_prototype_chain) de votre fonction afin qu'elle n'hérite plus de `Function.prototype`. Cependant, de tels cas sont extrêmement rares.

### Valeur de retour

Par défaut, si l'exécution d'une fonction ne se termine pas par une instruction {{JSxRef("return")}}, ou si le mot-clé `return` n'a pas d'expression après lui, alors la valeur de retour est {{JSxRef("undefined")}}. L'instruction `return` permet de retourner une valeur arbitraire depuis la fonction. Un appel de fonction ne peut retourner qu'une seule valeur, mais vous pouvez simuler l'effet de retourner plusieurs valeurs en retournant un objet ou un tableau et en [déstructurant](/fr/docs/Web/JavaScript/Reference/Operators/Destructuring) le résultat.

> [!NOTE]
> Les constructeurs appelés avec [`new`](/fr/docs/Web/JavaScript/Reference/Operators/new) ont un ensemble de règles différent pour déterminer leurs valeurs de retour.

### Passer des arguments

Les [paramètres et arguments <sup>(angl.)</sup>](<https://en.wikipedia.org/wiki/Parameter_(computer_programming)#Parameters_and_arguments>) ont des significations légèrement différentes, mais dans les pages du MDN Web Docs, nous les utilisons souvent de manière interchangeable. Pour une référence rapide&nbsp;:

```js
function formatterNombre(nb) {
  return nb.toFixed(2);
}

formatterNombre(2);
```

Dans cet exemple, la variable `nb` est appelée le _paramètre_ de la fonction&nbsp;: elle est déclarée dans la liste entre parenthèses de la définition de la fonction. La fonction attend que le paramètre `nb` soit un nombre — bien que cela ne soit pas vérifiable en JavaScript sans écrire de code de validation à l'exécution. Dans l'appel `formatterNombre(2)`, le nombre `2` est _l'argument_ de la fonction&nbsp;: c'est la valeur qui est réellement passée à la fonction lors de l'appel. La valeur de l'argument peut être accédée à l'intérieur du corps de la fonction avec le nom du paramètre correspondant ou l'objet [`arguments`](/fr/docs/Web/JavaScript/Reference/Functions/arguments).

Les arguments sont toujours [_passés par valeur_ <sup>(angl.)</sup>](https://en.wikipedia.org/wiki/Evaluation_strategy#Call_by_value) et jamais [_passés par référence_ <sup>(angl.)</sup>](https://en.wikipedia.org/wiki/Evaluation_strategy#Call_by_reference). Cela signifie que si une fonction réaffecte un paramètre, la valeur ne change pas en dehors de la fonction. Plus précisément, les arguments objets sont [_passés par partage_ <sup>(angl.)</sup>](https://en.wikipedia.org/wiki/Evaluation_strategy#Call_by_sharing), ce qui signifie que si les propriétés de l'objet sont modifiées, le changement a l'extérieur de la fonction. Par exemple&nbsp;:

```js
function mettreAJourMarque(obj) {
  // Mute l'objet est visible en dehors de la fonction
  obj.marque = "Toyota";
  // Essaye de réaffecter le paramètre, mais cela n'affecte pas
  // la valeur de la variable en dehors de la fonction
  obj = null;
}

const voiture = {
  marque: "Honda",
  modele: "Accord",
  annee: 1998,
};

console.log(voiture.marque); // Honda

// Passe la référence de l'objet à la fonction
mettreAJourMarque(voiture);

// mettreAJourMarque modifie voiture
console.log(voiture.marque); // Toyota
```

Le mot-clé [`this`](/fr/docs/Web/JavaScript/Reference/Operators/this) fait référence à l'objet sur lequel la fonction est appelée — il ne fait pas référence à la fonction en cours d'exécution, donc vous devez vous référer à la valeur de la fonction par son nom, même à l'intérieur du corps de la fonction.

### Définir des fonctions

De manière générale, JavaScript a quatre types de fonctions&nbsp;:

- Fonction régulière&nbsp;: peut retourner n'importe quoi&nbsp;; s'exécute toujours jusqu'à la fin après son invocation
- Fonction génératrice&nbsp;: retourne un objet {{JSxRef("Generator")}}&nbsp;; peut être mise en pause et reprise avec l'opérateur {{JSxRef("yield")}}
- Fonction asynchrone&nbsp;: retourne une {{JSxRef("Promise")}}&nbsp;; peut être mise en pause et reprise avec l'opérateur {{JSxRef("await")}}
- Fonction génératrice asynchrone&nbsp;: retourne un objet {{JSxRef("AsyncGenerator")}}&nbsp;; les opérateurs `await` et `yield` peuvent être utilisés

Pour chaque type de fonction, il existe plusieurs façons de la définir&nbsp;:

- Déclaration
  - : [`function`](/fr/docs/Web/JavaScript/Reference/Statements/function), [`function*`](/fr/docs/Web/JavaScript/Reference/Statements/function*), [`async function`](/fr/docs/Web/JavaScript/Reference/Statements/async_function), [`async function*`](/fr/docs/Web/JavaScript/Reference/Statements/async_function*)
- Expression
  - : [`function`](/fr/docs/Web/JavaScript/Reference/Operators/function), [`function*`](/fr/docs/Web/JavaScript/Reference/Operators/function*), [`async function`](/fr/docs/Web/JavaScript/Reference/Operators/async_function), [`async function*`](/fr/docs/Web/JavaScript/Reference/Operators/async_function*)
- Constructeur
  - : {{JSxRef("Function/Function", "Function()")}}, {{JSxRef("GeneratorFunction/GeneratorFunction", "GeneratorFunction()")}}, {{JSxRef("AsyncFunction/AsyncFunction", "AsyncFunction()")}}, {{JSxRef("AsyncGeneratorFunction/AsyncGeneratorFunction", "AsyncGeneratorFunction()")}}

De plus, il existe des syntaxes spéciales pour définir des [fonctions fléchées](/fr/docs/Web/JavaScript/Reference/Functions/Arrow_functions) et des [méthodes](/fr/docs/Web/JavaScript/Reference/Functions/Method_definitions), qui fournissent une sémantique plus précise pour leur utilisation. Les [classes](/fr/docs/Web/JavaScript/Reference/Classes) ne sont conceptuellement pas des fonctions (car elles génèrent une erreur lorsqu'elles sont appelées sans `new`), mais elles héritent également de `Function.prototype` et ont `typeof MaClasse === "function"`.

```js
// Constructeur
const multiplier = new Function("x", "y", "return x * y");

// Déclaration
function multiplier(x, y) {
  return x * y;
} // Pas besoin de point-virgule ici

// Expression ; la fonction est anonyme mais assignée à une variable
const multiplier = function (x, y) {
  return x * y;
};
// Expression ; la fonction a son propre nom
const multiplier = function funcName(x, y) {
  return x * y;
};

// Fonction fléchée
const multiplier = (x, y) => x * y;

// Méthode
const obj = {
  multiplier(x, y) {
    return x * y;
  },
};
```

Toutes les syntaxes font à peu près la même chose, mais il existe quelques différences subtiles de comportement.

- Le constructeur `Function()`, l'expression `function` et la syntaxe de déclaration `function` créent des objets fonction complets, qui peuvent être construits avec {{JSxRef("new")}}. Cependant, les fonctions fléchées et les méthodes ne peuvent pas être construites. Les fonctions asynchrones, les fonctions génératrices et les fonctions génératrices asynchrones ne sont pas constructibles quelle que soit la syntaxe.
- La déclaration `function` crée des fonctions qui sont [_remontées_](/fr/docs/Web/JavaScript/Guide/Functions#remonter_une_fonction). Les autres syntaxes ne remontent pas la fonction et la valeur de la fonction n'est visible qu'après la définition.
- La fonction fléchée et le constructeur `Function()` créent toujours des fonctions _anonymes_, ce qui signifie qu'elles ne peuvent pas facilement s'appeler elles-mêmes de manière récursive. Une façon d'appeler une fonction fléchée de manière récursive est de l'assigner à une variable.
- La syntaxe de la fonction fléchée ne crée pas ses propres liaisons pour `arguments` ou `this`.
- Le constructeur `Function()` ne peut pas accéder à des variables locales — il n'a accès qu'à la portée globale.
- Le constructeur `Function()` provoque une compilation à l'exécution et est souvent plus lent que les autres syntaxes.

Pour les expressions de fonction `function`, il existe une distinction entre le nom de la fonction et la variable à laquelle la fonction est assignée. Le nom de la fonction ne peut pas être modifié, tandis que la variable à laquelle la fonction est assignée peut être réaffectée. Le nom de la fonction peut être différent de la variable à laquelle la fonction est assignée — ils n'ont aucune relation entre eux. Le nom de la fonction ne peut être utilisé que dans le corps de la fonction. Tenter de l'utiliser en dehors du corps de la fonction entraîne une erreur (ou obtient une autre valeur, si le même nom est déclaré ailleurs). Par exemple&nbsp;:

```js
const y = function x() {};
console.log(x); // ReferenceError: x is not defined
```

D'autre part, la variable à laquelle la fonction est assignée est limitée uniquement par sa portée, qui est garantie d'inclure la portée dans laquelle la fonction est déclarée.

Une déclaration de fonction crée également une variable portant le même nom que le nom de la fonction. Ainsi, contrairement à celles définies par des expressions de fonction, les fonctions définies par des déclarations de fonction peuvent être accessibles par leur nom dans la portée dans laquelle elles ont été définies, ainsi que dans leur propre corps.

Une fonction définie par `new Function` voit sa source assemblée dynamiquement, ce qui est observable lorsque vous la sérialisez. Par exemple, `console.log(new Function().toString())` donne&nbsp;:

```js-nolint
function anonyme(
) {

}
```

C'est la source réelle utilisée pour compiler la fonction. Cependant, bien que le constructeur `Function()` crée la fonction avec le nom `anonyme`, ce nom n'est pas ajouté à la portée du corps. Le corps n'a accès qu'aux variables globales. Par exemple, ce qui suit entraîne une erreur&nbsp;:

```js
new Function("alert(anonyme);")();
```

Une fonction définie par une expression de fonction ou par une déclaration de fonction hérite de la portée actuelle. Autrement dit, la fonction forme une fermeture. En revanche, une fonction définie par un constructeur `Function` n'hérite d'aucune portée autre que la portée globale (que toutes les fonctions héritent).

```js
// p est une variable globale
globalThis.p = 5;
function maFonc() {
  // p est une variable locale
  const p = 9;

  function decl() {
    console.log(p);
  }
  const expr = function () {
    console.log(p);
  };
  const cons = new Function("\tconsole.log(p);");

  decl();
  expr();
  cons();
}
maFonc();

// Affiche :
// 9 (pour 'decl' par déclaration de fonction (portée actuelle))
// 9 (pour 'expr' par expression de fonction (portée actuelle))
// 5 (pour 'cons' par constructeur Function (portée globale))
```

Les fonctions définies par des expressions de fonction et des déclarations de fonction ne sont analysées qu'une seule fois, tandis qu'une fonction définie par le constructeur `Function` analyse la chaîne de caractères qui lui est passée à chaque appel du constructeur. Bien qu'une expression de fonction crée une fermeture à chaque fois, le corps de la fonction n'est pas réanalysé, donc les expressions de fonction sont toujours plus rapides que `new Function(...)`. Par conséquent, le constructeur `Function` doit généralement être évité autant que possible.

Une déclaration de fonction peut être transformée involontairement en expression de fonction lorsqu'elle apparaît dans un contexte d'expression.

```js
// Une déclaration de fonction
function toto() {
  console.log("TOTO !");
}

faireQuelqueChose(
  // Une expression de fonction passée en argument
  function toto() {
    console.log("TOTO !");
  },
);
```

D'autre part, une expression de fonction peut également être transformée en déclaration de fonction. Une [instruction d'expression](/fr/docs/Web/JavaScript/Reference/Statements/Expression_statement) ne peut pas commencer par les mots-clés `function` ou `async function`, ce qui est une erreur courante lors de l'implémentation des <abbr>[IIFE](/fr/docs/Glossary/IIFE)</abbr> (<i lang="en">Immediately Invoked Function Expressions</i> en anglais).

```js-nolint example-bad
function () { // SyntaxError: Function statements require a function name
  console.log("TOTO !");
}();

function toto() {
  console.log("TOTO !");
}(); // SyntaxError: Unexpected token ')'
```

Au lieu de cela, commencez l'instruction d'expression par autre chose, de sorte que le mot-clé `function` commence sans ambiguïté une expression de fonction. Les options courantes incluent [le regroupement](/fr/docs/Web/JavaScript/Reference/Operators/Grouping) et l'utilisation de [`void`](/fr/docs/Web/JavaScript/Reference/Operators/void).

```js-nolint example-good
(function () {
  console.log("TOTO !");
})();

void function () {
  console.log("TOTO !");
}();
```

### Les paramètres d'une fonction

Chaque paramètre de fonction est un identifiant simple que vous pouvez accéder dans la portée locale.

```js
function maFonc(a, b, c) {
  // Vous pouvez accéder aux valeurs de a, b et c ici
}
```

Il existe trois syntaxes de paramètres spéciales&nbsp;:

- Les [_paramètres par défaut_](/fr/docs/Web/JavaScript/Reference/Functions/Default_parameters) permettent d'initialiser les paramètres formels avec des valeurs par défaut si aucune valeur ou `undefined` n'est passé.
- Le [_paramètres du reste_](/fr/docs/Web/JavaScript/Reference/Functions/rest_parameters) permet de représenter un nombre indéfini d'arguments sous forme de tableau.
- La [_destructuration_](/fr/docs/Web/JavaScript/Reference/Operators/Destructuring) permet de décomposer des éléments provenant de tableaux, ou des propriétés provenant d'objets, en variables distinctes.

```js
function maFonc({ a, b }, c = 1, ...rest) {
  // Vous pouvez accéder aux valeurs de a, b, c et les arguments restants ici
}
```

Il y a certaines conséquences si l'une des syntaxes de paramètres non simples ci-dessus est utilisée&nbsp;:

- Il est impossible d'appliquer `"use strict"` au corps de la fonction — cela provoque une [erreur de syntaxe](/fr/docs/Web/JavaScript/Reference/Errors/Strict_non_simple_params).
- Même si la fonction n'est pas en [mode strict](/fr/docs/Web/JavaScript/Reference/Strict_mode), certaines fonctionnalités des fonctions en mode strict s'appliquent, notamment que l'objet [`arguments`](/fr/docs/Web/JavaScript/Reference/Functions/arguments) cesse de se synchroniser avec les paramètres nommés, que [`arguments.callee`](/fr/docs/Web/JavaScript/Reference/Functions/arguments/callee) génère une erreur lorsqu'il est accédé, et que les noms de paramètres en double ne sont pas autorisés.

### L'objet `arguments`

Vous pouvez faire référence aux arguments d'une fonction à l'intérieur de celle-ci en utilisant l'objet [`arguments`](/fr/docs/Web/JavaScript/Reference/Functions/arguments).

- [`arguments`](/fr/docs/Web/JavaScript/Reference/Functions/arguments)
  - : Un objet de type tableau contenant les arguments passés à la fonction en cours d'exécution.
- [`arguments.callee`](/fr/docs/Web/JavaScript/Reference/Functions/arguments/callee)
  - : La fonction en cours d'exécution.
- [`arguments.length`](/fr/docs/Web/JavaScript/Reference/Functions/arguments/length)
  - : Le nombre d'arguments passés à la fonction.

### Les fonctions accesseurs et mutateurs

Vous pouvez définir des propriétés accesseurs sur n'importe quel objet standard intégré ou objet défini par l'utilisateur·ice qui prend en charge l'ajout de nouvelles propriétés. Dans les [littéraux d'objet](/fr/docs/Web/JavaScript/Reference/Operators/Object_initializer) et les [classes](/fr/docs/Web/JavaScript/Reference/Classes), vous pouvez utiliser des syntaxes spéciales pour définir l'accesseur et le mutateur d'une propriété accesseur.

- {{JSxRef("Functions/get", "get")}}
  - : Lie une propriété d'un objet à une fonction qui l'appelle lorsque cette propriété est consultée.
- {{JSxRef("Functions/set", "set")}}
  - : Lie une propriété d'un objet à une fonction qui l'appelle lorsqu'une tentative de modification de cette propriété est effectuée.

Notez que ces syntaxes créent une _propriété d'objet_, et non une _méthode_. Les fonctions accesseur et mutateur elles-mêmes ne peuvent être consultées qu'en utilisant des API réflexives telles que {{JSxRef("Object.getOwnPropertyDescriptor()")}}.

### Fonctions de niveau bloc

En [mode strict](/fr/docs/Web/JavaScript/Reference/Strict_mode), les fonctions définies dans un bloc sont limitées à ce bloc. Avant ES2015, les fonctions de niveau bloc étaient interdites en mode strict.

```js
"use strict";

function f() {
  return 1;
}

{
  function f() {
    return 2;
  }
}

f() === 1; // true

// f() === 2 en mode non-strict
```

### Les fonctions de niveau bloc dans du code non-strict

En un mot&nbsp;: **Non.**

Dans du code non-strict, les déclarations de fonctions placées dans des blocs peuvent se comporter de façon étrange. Par exemple&nbsp;:

```js
if (doitDefinirZero) {
  function zero() {
    // DANGER : risque de compatibilité
    console.log("C'est un zéro.");
  }
}
```

La sémantique de ceci en mode strict est bien définie — `zero` n'existe que dans la portée du bloc `if`. Si `doitDefinirZero` vaut `false`, alors `zero` ne doit jamais être défini, puisque le bloc n'est jamais exécuté. Cependant, historiquement, cela n'est pas défini, donc différents navigateurs l'ont implémenté différemment en mode non-strict. Pour plus d'informations, voir la référence de la déclaration [`function`](/fr/docs/Web/JavaScript/Reference/Statements/function#déclarer_une_fonction_de_niveau_bloc).

Une manière plus sûre de définir des fonctions de manière conditionnelle est d'assigner une expression de fonction à une variable&nbsp;:

```js
// Utiliser une var la rend disponible comme variable globale,
// avec un comportement plus proche d'une déclaration de fonction de
// niveau supérieur
var zero;
if (doitDefinirZero) {
  zero = function () {
    console.log("C'est un zéro.");
  };
}
```

## Exemples

### Retourner un nombre formaté

La fonction qui suit retourne une chaîne de caractères contenant la représentation formatée d'un nombre avec un certain nombre de zéros préfixant le nombre.

```js
// Cette fonction retourne une chaîne de caractères complétée par un préfixe composé de zéros
function prefixeZeros(nomb, longTotal) {
  let nombChaine = nomb.toString(); // On initialise la valeur à retourner en chaîne de caractères
  const nombZeros = longTotal - nombChaine.length; // On calcule le nombre de zéros
  for (let i = 1; i <= nombZeros; i++) {
    nombChaine = `0${nombChaine}`;
  }
  return nombChaine;
}
```

Les instructions qui suivent appellent la fonction `prefixeZeros`.

```js
let resultat;
resultat = prefixeZeros(42, 4); // retourne "0042"
resultat = prefixeZeros(42, 2); // retourne "42"
resultat = prefixeZeros(5, 4); // retourne "0005"
```

### Déterminer si une fonction existe

Vous pouvez déterminer si une fonction existe en utilisant l'opérateur {{JSxRef("typeof")}}. Dans l'exemple qui suit, on teste pour savoir si l'objet `window` possède une propriété appelée `noFunc` qui est une fonction. Si c'est le cas, elle est utilisée&nbsp;; sinon, une autre action est effectuée.

```js
if ("function" === typeof window.noFunc) {
  // utilisation de noFunc()
} else {
  // faire autre chose
}
```

Notez que dans le test `if`, on utilise une référence à `noFunc` — il n'y a pas de parenthèses `()` après le nom de la fonction, donc la fonction réelle n'est pas appelée.

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- Le guide [des fonctions](/fr/docs/Web/JavaScript/Guide/Functions)
- [Les classes](/fr/docs/Web/JavaScript/Reference/Classes)
- La déclaration {{JSxRef("Statements/function", "function")}}
- [L'expression `function`](/fr/docs/Web/JavaScript/Reference/Operators/function)
- L'objet natif {{JSxRef("Function")}}
