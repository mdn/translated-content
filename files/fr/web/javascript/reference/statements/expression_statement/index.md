---
title: Expression d'instruction
slug: Web/JavaScript/Reference/Statements/Expression_statement
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

Une **expression d'instruction** est une expression utilisée à un endroit où une instruction est attendue. L'expression est évaluée et son résultat est ignoré — elle n'a donc de sens que pour les expressions ayant des effets secondaires, comme l'exécution d'une fonction ou la mise à jour d'une variable.

## Syntaxe

```js-nolint
expression;
```

- `expression`
  - : Une [expression](/fr/docs/Web/JavaScript/Reference/Operators) arbitraire à évaluer. Il existe [certaines expressions](#expressions_interdites) qui peuvent être ambiguës avec d'autres instructions et sont donc interdites.

## Description

À part les [syntaxes d'instruction dédiées](/fr/docs/Web/JavaScript/Reference/Statements), vous pouvez également utiliser presque n'importe quelle [expression](/fr/docs/Web/JavaScript/Reference/Operators) comme instruction autonome. La syntaxe d'expression d'instruction nécessite un point-virgule à la fin, mais le processus [d'insertion automatique de point-virgule](/fr/docs/Web/JavaScript/Reference/Lexical_grammar#insertion_automatique_de_points-virgules) peut en insérer un pour vous si l'absence de point-virgule entraîne une syntaxe invalide.

Parce que l'expression est évaluée puis ignorée, le résultat de l'expression n'est pas disponible. Par conséquent, l'expression doit avoir un effet secondaire pour être utile. Les expressions d'instruction sont couramment&nbsp;:

- Les appels de fonction (`console.log("Bonjour");`, `[1, 2, 3].forEach((i) => console.log(i));`)
- [Les littéraux de gabarits étiquetés](/fr/docs/Web/JavaScript/Reference/Template_literals#gabarits_étiquetés)
- [Les expressions d'affectation](/fr/docs/Web/JavaScript/Reference/Operators#opérateurs_daffectation), y compris les affectations composées
- [Les opérateurs d'incrémentation et de décrémentation](/fr/docs/Web/JavaScript/Reference/Operators#incrémenter_et_décrémenter)
- [`delete`](/fr/docs/Web/JavaScript/Reference/Operators/delete)
- [`import()`](/fr/docs/Web/JavaScript/Reference/Operators/import)
- [`yield`](/fr/docs/Web/JavaScript/Reference/Operators/yield) et [`yield*`](/fr/docs/Web/JavaScript/Reference/Operators/yield*)

D'autres peuvent également avoir des effets secondaires s'ils invoquent des [accesseurs](/fr/docs/Web/JavaScript/Reference/Functions/get) ou déclenchent des [conversions de type](/fr/docs/Web/JavaScript/Guide/Data_structures#conversion_de_type).

### Expressions interdites

Pour qu'une expression puisse être utilisée comme instruction, elle ne doit pas être ambiguë avec d'autres syntaxes d'instruction. Par conséquent, l'expression ne doit pas commencer par l'un des jetons suivants&nbsp;:

- `function`&nbsp;: c'est une [déclaration de `function`](/fr/docs/Web/JavaScript/Reference/Statements/function) ou une [déclaration de `function*`](/fr/docs/Web/JavaScript/Reference/Statements/function*), et non une [expression de `function`](/fr/docs/Web/JavaScript/Reference/Operators/function) ou une [expression de `function*`](/fr/docs/Web/JavaScript/Reference/Operators/function*)
- `async function`&nbsp;: c'est une [déclaration de `async function`](/fr/docs/Web/JavaScript/Reference/Statements/async_function) ou une [déclaration de `async function*`](/fr/docs/Web/JavaScript/Reference/Statements/async_function*), et non une [expression de `async function`](/fr/docs/Web/JavaScript/Reference/Operators/async_function) ou une [expression de `async function*`](/fr/docs/Web/JavaScript/Reference/Operators/async_function*)
- `class`&nbsp;: c'est une [déclaration de `class`](/fr/docs/Web/JavaScript/Reference/Statements/class), pas une [expression de `class`](/fr/docs/Web/JavaScript/Reference/Operators/class)
- `let[`&nbsp;: c'est une [déclaration de `let`](/fr/docs/Web/JavaScript/Reference/Statements/let) avec [décomposition de tableau](/fr/docs/Web/JavaScript/Reference/Operators/Destructuring), et non un [accesseur de propriété](/fr/docs/Web/JavaScript/Reference/Operators/Property_accessors) sur une variable appelée `let` (`let` ne peut être qu'un identifiant hors [mode strict](/fr/docs/Web/JavaScript/Reference/Strict_mode#mots_réservés_supplémentaires))
- `{`: c'est un [bloc d'instructions](/fr/docs/Web/JavaScript/Reference/Statements/block), et non un [littéral d'objet](/fr/docs/Web/JavaScript/Reference/Operators/Object_initializer)

Par conséquent, toutes les expressions suivantes sont invalides&nbsp;:

```js-nolint example-bad
function toto() {
  console.log("toto");
}(); // SyntaxError: Unexpected token '('

// Pour une raison quelconque, vous avez une variable appelée `let`
var let = [1, 2, 3];
let[0] = 4; // SyntaxError: Invalid destructuring assignment target

{
  toto: 1,
  truc: 2, // SyntaxError: Unexpected token ':'
};
```

Plus dangereusement, parfois le code est syntaxiquement valide, mais ce n'est pas ce que vous souhaitez.

```js-nolint example-bad
// Pour une raison quelconque, vous avez une variable appelée `let`
var let = [1, 2, 3];

function setIndex(index, value) {
  if (index >= 0) {
    // L'affectation est censée se faire sur le tableau `let`, mais crée à la place une variable supplémentaire !
    let[index] = value;
  }
}

setIndex(0, [1, 2]);
console.log(let); // [1, 2, 3]

// Ce n'est pas un littéral d'objet, mais un bloc d'instructions,
// où `toto` est une étiquette et `1` est une instruction d'expression.
// Cela se produit souvent dans la console
{ toto: 1 };
```

Pour éviter ces problèmes, vous pouvez utiliser des parenthèses, de sorte que l'instruction soit sans ambiguïté une instruction d'expression.

```js example-good
(function toto() {
  console.log("toto");
})();
```

## Exemples

### Éviter les instructions de contrôle de flux

Vous pouvez éviter presque toutes les utilisations des instructions de contrôle de flux en utilisant des instructions d'expression. Par exemple, `if...else` peut être remplacé par des [opérateurs ternaires](/fr/docs/Web/JavaScript/Reference/Operators/Conditional_operator) et des [opérateurs logiques](/fr/docs/Web/JavaScript/Reference/Operators#opérateurs_logiques). Les instructions itératives comme `for` ou `for...of` peuvent être remplacées par des [méthodes de tableau](/fr/docs/Web/JavaScript/Reference/Global_Objects/Array#méthodes_dinstance).

```js
// Utilise des instructions de contrôle de flux
function portee(debut, fin) {
  if (debut > fin) {
    [debut, fin] = [fin, debut];
  }
  const resultat = [];
  for (let i = debut; i < fin; i++) {
    resultat.push(i);
  }
  return resultat;
}

// Utilise des instructions d'expression
function portee2(debut, fin) {
  debut > fin && ([debut, fin] = [fin, debut]);
  return Array.from({ length: fin - debut }, (_, i) => debut + i);
}
```

> [!WARNING]
> Cela ne fait que démontrer une capacité du langage. Une utilisation excessive des instructions d'expression comme substitut aux instructions de contrôle de flux peut rendre le code beaucoup moins lisible.

## Spécifications

{{Specifications}}

## Voir aussi

- [Les instructions et déclarations](/fr/docs/Web/JavaScript/Reference/Statements)
- [Les expressions et opérateurs](/fr/docs/Web/JavaScript/Reference/Operators)
