---
title: Paramètres du reste
slug: Web/JavaScript/Reference/Functions/rest_parameters
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

La syntaxe des **paramètres du reste** permet à une fonction d'accepter un nombre indéfini d'arguments sous forme de tableau, ce qui permet de représenter des [fonctions variadiques <sup>(angl.)</sup>](https://en.wikipedia.org/wiki/Variadic_function) en JavaScript.

{{InteractiveExample("Démonstration JavaScript&nbsp;: Paramètres du reste", "taller")}}

```js interactive-example
function sum(...theArgs) {
  let total = 0;
  for (const arg of theArgs) {
    total += arg;
  }
  return total;
}

console.log(sum(1, 2, 3));
// Résultat attendu : 6

console.log(sum(1, 2, 3, 4));
// Résultat attendu : 10
```

## Syntaxe

```js-nolint
function f(a, b, ...theArgs) {
  // …
}
```

Il existe quelques restrictions supplémentaires concernant la syntaxe&nbsp;:

- Une définition de fonction ne peut avoir qu'un seul paramètre du reste.
- Le paramètre du reste doit être le dernier paramètre de la définition de fonction.
- Les [virgules finales](/fr/docs/Web/JavaScript/Reference/Trailing_commas) ne sont pas autorisées après le paramètre du reste.
- Le paramètre du reste ne peut pas avoir de [valeur par défaut](/fr/docs/Web/JavaScript/Reference/Functions/Default_parameters).

## Description

Le dernier paramètre d'une définition de fonction peut être précédé de `...` (trois caractères U+002E FULL STOP), ce qui place tous les paramètres restants (fournis par l'utilisateur·ice) dans un objet {{JSxRef("Array")}}.

```js
function maFonc(a, b, ...autresArguments) {
  console.log("a", a);
  console.log("b", b);
  console.log("autresArguments", autresArguments);
}

maFonc("un", "deux", "trois", "quatre", "cinq", "six");

// Affichage dans la console :
// a, un
// b, deux
// autresArguments, ["trois", "quatre", "cinq", "six"]
```

Le paramètre du reste peut être [décomposé](/fr/docs/Web/JavaScript/Reference/Operators/Destructuring), ce qui permet d'ignorer certaines positions de paramètres.

```js
function ignoreLePremier(...[, b, c]) {
  return b + c;
}
```

Cependant, les exemples suivants sont tous des erreurs de syntaxe&nbsp;:

```js-nolint example-bad
function faux1(...un, ...faux) {}
function faux2(...faux, arg2, arg3) {}
function faux3(...faux,) {}
function faux4(...faux = []) {}
```

Le paramètre du reste n'est pas compté dans la propriété [`length`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Function/length) de la fonction.

### Les différences entre les paramètres du reste et l'objet `arguments`

Il y a quatre principales différences entre les paramètres du reste et l'objet {{JSxRef("Functions/arguments", "arguments")}}&nbsp;:

- L'objet `arguments` **n'est pas un véritable tableau**, tandis que les paramètres du reste sont des instances de {{JSxRef("Array")}}, ce qui signifie que des méthodes comme {{JSxRef("Array/sort", "sort()")}}, {{JSxRef("Array/map", "map()")}}, {{JSxRef("Array/forEach", "forEach()")}} ou {{JSxRef("Array/pop", "pop()")}} peuvent être appliquées directement dessus.
- L'objet `arguments` possède la propriété supplémentaire (obsolète) [`callee`](/fr/docs/Web/JavaScript/Reference/Functions/arguments/callee).
- Dans une fonction non stricte avec des paramètres simples, l'objet `arguments` [synchronise ses indices avec les valeurs des paramètres](/fr/docs/Web/JavaScript/Reference/Functions/arguments#affecter_aux_indices). Le tableau du paramètre du reste ne met jamais à jour sa valeur lorsque les paramètres nommés sont réaffectés.
- Le paramètre du reste regroupe tous les paramètres _supplémentaires_ dans un seul tableau, mais ne contient aucun argument nommé défini _avant_ le `...restParam`. L'objet `arguments` contient tous les paramètres — y compris les paramètres du tableau `...restParam` — regroupés dans un objet de type tableau.

## Exemples

### Utiliser les paramètres du reste

Dans cet exemple, le premier argument est associé à `a` et le second à `b`, donc ces arguments nommés sont utilisés normalement.

Cependant, le troisième argument, `autresArguments`, est un tableau qui contient le troisième, quatrième, cinquième, sixième, …, Nième — autant d'arguments que l'utilisateur·ice défini.

```js
function maFonc(a, b, ...autresArguments) {
  console.log("a", a);
  console.log("b", b);
  console.log("autresArguments", autresArguments);
}

maFonc("un", "deux", "trois", "quatre", "cinq", "six");

// a, "un"
// b, "deux"
// autresArguments, ["trois", "quatre", "cinq", "six"] <-- an array
```

Ci-dessous, même s'il n'y a qu'une seule valeur, le dernier argument est toujours mis dans un tableau.

```js
// Utilise la même définition de fonction que dans l'exemple ci-dessus

maFonc("un", "deux", "trois");

// a, "un"
// b, "deux"
// autresArguments, ["trois"] <-- un tableau avec une seule valeur
```

En dessous, le troisième argument n'est pas fourni, mais `autresArguments` est toujours un tableau (même s'il est vide).

```js
// Utilise la même définition de fonction que dans l'exemple ci-dessus

maFonc("un", "deux");

// a, "un"
// b, "deux"
// autresArguments, [] <-- toujours un tableau
```

En dessous, un seul argument est fourni, donc `b` obtient la valeur par défaut `undefined`, mais `autresArguments` est toujours un tableau vide.

```js
// Utilise la même définition de fonction que dans l'exemple ci-dessus

maFonc("un");

// a, "un"
// b, undefined
// autresArguments, [] <-- toujours un tableau
```

### Longueur de l'argument

Comme `lesArgs` est un tableau, le nombre de ses éléments est donné par la propriété {{JSxRef("Array/length", "length")}}. Si le seul paramètre de la fonction est un paramètre du reste, `restParams.length` est égal à [`arguments.length`](/fr/docs/Web/JavaScript/Reference/Functions/arguments/length).

```js
function fonc1(...lesArgs) {
  console.log(lesArgs.length);
}

fonc1(); // 0
fonc1(5); // 1
fonc1(5, 6, 7); // 3
```

### Utiliser les paramètres du reste en combinaison avec des paramètres ordinaires

Dans l'exemple suivant, un paramètre du reste est utilisé pour collecter tous les paramètres après le premier paramètre dans un tableau. Chacune des valeurs de paramètre collectées dans le tableau est ensuite multipliée par le premier paramètre, et le tableau est retourné&nbsp;:

```js
function multiplier(multiplicateur, ...lesArgs) {
  return lesArgs.map((element) => multiplicateur * element);
}

const tab = multiplier(2, 15, 25, 42);
console.log(tab); // [30, 50, 84]
```

### Convertir `arguments` en tableau

Les méthodes de {{JSxRef("Array")}} s'utilisent avec les paramètres du reste, mais pas avec l'objet `arguments`&nbsp;:

```js
function trierArgumentsDuReste(...argumentsDuReste) {
  const argumentsTries = argumentsDuReste.sort();
  return argumentsTries;
}

console.log(trierArgumentsDuReste(5, 3, 7, 1)); // 1, 3, 5, 7

function trierArguments() {
  const argumentsTries = arguments.sort();
  return argumentsTries; // cela n'arrive jamais
}

console.log(trierArguments(5, 3, 7, 1));
// lève une TypeError (arguments.sort n'est pas une fonction)
```

Les paramètres du reste ont été introduits pour réduire le code passe-partout couramment utilisé pour convertir un ensemble d'arguments en tableau.

Avant les paramètres du reste, `arguments` doit être converti en tableau normal avant l'appel de méthodes de tableau sur cet objet&nbsp;:

```js
function fn(a, b) {
  const tableauNormal = Array.prototype.slice.call(arguments);
  // — or —
  const tableauNormal2 = [].slice.call(arguments);
  // — or —
  const tableauNormalDepuisArguments = Array.from(arguments);

  const premier = tableauNormal.shift(); // OK, retourne le premier argument
  const premierInvalide = arguments.shift(); // ERREUR (arguments n'est pas un tableau normal)
}
```

Maintenant, il est facile d'accéder à un tableau normal avec un paramètre du reste&nbsp;:

```js
function fn(...argumentsDuReste) {
  const tableauNormal = argumentsDuReste;
  const premier = tableauNormal.shift(); // OK, retourne le premier argument
}
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- Le guide [des fonctions](/fr/docs/Web/JavaScript/Guide/Functions)
- [Les fonctions](/fr/docs/Web/JavaScript/Reference/Functions)
- [La syntaxe de décomposition (`...`)](/fr/docs/Web/JavaScript/Reference/Operators/Spread_syntax)
- [Les paramètres par défaut](/fr/docs/Web/JavaScript/Reference/Functions/Default_parameters)
- L'objet {{JSxRef("Functions/arguments", "arguments")}}
- L'objet natif {{JSxRef("Array")}}
