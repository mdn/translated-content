---
title: Opérateur de groupement ( )
slug: Web/JavaScript/Reference/Operators/Grouping
l10n:
  sourceCommit: 20093e6d064fe1a7efd57e70b99b4af9bb5fa970
---

L'opérateur de **groupement `( )`** contrôle la précédence de l'évaluation dans les expressions. Il agit également comme un conteneur pour des expressions arbitraires dans certaines constructions syntaxiques, où une ambiguïté ou des erreurs de syntaxe surviennent autrement.

{{InteractiveExample("Démonstration JavaScript&nbsp;: l'opérateur de groupement")}}

```js-nolint interactive-example
console.log(1 + 2 * 3); // 1 + 6
// Résultat attendu : 7

console.log(1 + (2 * 3)); // 1 + 6
// Résultat attendu : 7

console.log((1 + 2) * 3); // 3 * 3
// Résultat attendu : 9

console.log(1 * 3 + 2 * 3); // 3 + 6
// Résultat attendu : 9
```

## Syntaxe

```js-nolint
(expression)
```

### Paramètres

- `expression`
  - : Une expression de n'importe quelle [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau), y compris les expressions [jointes par des virgules](/fr/docs/Web/JavaScript/Reference/Operators/Comma_operator).

### Valeur de retour

Le résultat de `expression`. Le groupement préserve les références, donc `(obj.method)()` appelle la méthode avec `obj` comme valeur de `this`.

## Description

L'opérateur de groupement consiste en une paire de parenthèses encadrant une expression et permettant de surcharger la [précédence normale des opérateurs](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence), afin que les opérateurs de précédence plus basse (jusqu'à l'opérateur [virgule](/fr/docs/Web/JavaScript/Reference/Operators/Comma_operator)) puissent être évalués avant un opérateur de précédence plus élevée.

## Exemples

### Utiliser l'opérateur de groupement

Évaluer l'addition et la soustraction avant la multiplication et la division.

```js-nolint
const a = 1;
const b = 2;
const c = 3;

// précédence par défaut
a + b * c; // 7
// évalué par défaut comme ceci
a + (b * c); // 7

// surcharge de la précédence
// addition avant multiplication
(a + b) * c; // 9

// ce qui est équivalent à
a * c + b * c; // 9
```

Notez que dans ces exemples, l'ordre dans lequel les _opérateurs_ sont évalués a changé, mais l'ordre dans lequel les _opérandes_ sont évalués n'a pas changé. Par exemple, dans ce code, les appels de fonction `a()`, `b()`, et `c()` sont évalués de gauche à droite (l'ordre normal d'évaluation) avant que l'ordre des opérateurs ne soit pris en compte.

```js
a() * (b() + c());
```

La fonction `a` est appelée avant la fonction `b`, qui est appelée avant la fonction `c`. Pour plus d'informations sur la précédence des opérateurs, consultez sa [page de référence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence).

### Utiliser l'opérateur de groupement pour éliminer l'ambiguïté de l'analyse

Une [instruction d'expression](/fr/docs/Web/JavaScript/Reference/Statements/Expression_statement) ne peut pas commencer par le mot-clé `function`, car l'analyseur le voit comme le début d'une [déclaration de fonction](/fr/docs/Web/JavaScript/Reference/Statements/function). Cela signifie que la syntaxe {{Glossary("IIFE")}} suivante est invalide&nbsp;:

```js-nolint example-bad
function () {
  // code
}();
```

L'opérateur de groupement peut être utilisé pour éliminer cette ambiguïté, car lorsque l'analyseur voit la parenthèse ouvrante, il sait que ce qui suit doit être une expression et non une déclaration.

```js
(function () {
  // code
})();
```

Vous pouvez également utiliser l'opérateur [`void`](/fr/docs/Web/JavaScript/Reference/Operators/void#expressions_de_fonction_appelées_immédiatement) pour éliminer l'ambiguïté.

Dans le corps d'une expression de [fonction fléchée](/fr/docs/Web/JavaScript/Reference/Functions/Arrow_functions) (celle qui retourne directement une expression sans le mot-clé `return`), l'opérateur de groupement peut être utilisé pour retourner une expression littérale d'objet, car sinon l'accolade ouvrante est interprétée comme le début du corps de la fonction.

```js
const f = () => ({ a: 1 });
```

Si une propriété est accédée sur un littéral numérique, le point `.` de [l'accesseur de propriétés](/fr/docs/Web/JavaScript/Reference/Operators/Property_accessors) peut être ambigu avec un point décimal, sauf si le nombre a déjà un point décimal. Vous pouvez entourer les littéraux entiers de parenthèses pour éliminer cette ambiguïté.

```js
(1).toString(); // "1"
```

### L'opérateur de groupement et l'insertion automatique de points-virgules

L'opérateur de groupement peut atténuer les pièges de [l'insertion automatique de points-virgules](/fr/docs/Web/JavaScript/Reference/Lexical_grammar#insertion_automatique_de_points-virgules) (ASI). Par exemple, le mot-clé `return` et l'expression retournée ne peuvent pas être séparés par un saut de ligne&nbsp;:

```js-nolint example-bad
function sum(a, b) {
  return
    a + b;
}
```

Ce code retourne `undefined`, car un point-virgule est inséré directement après le mot-clé `return`, ce qui fait que la fonction retourne immédiatement sans évaluer `a + b`. Si l'expression retournée est longue et que vous souhaitez conserver un formatage lisible, vous pouvez utiliser l'opérateur de groupement pour indiquer que le mot-clé `return` est suivi d'une expression et éviter l'insertion automatique de points-virgules&nbsp;:

```js-nolint example-good
function sum(a, b) {
  return (
    a + b
  );
}
```

Cependant, le groupement peut également _introduire_ des pièges liés à l'ASI. Lorsque qu'une ligne commence par une parenthèse ouvrante et que la ligne précédente se termine par une expression, l'analyseur ne va pas insérer de point-virgule avant le saut de ligne, car cela peut être au milieu d'un appel de fonction. Par exemple&nbsp;:

```js-nolint example-bad
const a = 1
(1).toString()
```

Ce code est interprété comme&nbsp;:

```js
const a = 1(1).toString();
```

Ce code lève une «&nbsp;<i lang="en">TypeError: 1 is not a function</i>&nbsp;». Si votre style de codage n'utilise pas de points-virgules, souvenez-vous que lorsqu'une ligne commence par une parenthèse ouvrante, il faut _la préfixer_ avec un point-virgule. Cette pratique est recommandée par plusieurs formateurs et/ou guides de style, y compris [Prettier <sup>(angl.)</sup>](https://prettier.io/docs/rationale.html#semicolons) et [standard <sup>(angl.)</sup>](https://standardjs.com/rules.html#semicolons).

```js-nolint example-good
const a = 1
;(1).toString()
```

Pour plus de conseils sur le travail avec l'ASI, consultez sa [section de référence](/fr/docs/Web/JavaScript/Reference/Lexical_grammar#insertion_automatique_de_points-virgules).

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [La précédence des opérateurs](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence)
- L'opérateur {{JSxRef("delete")}}
- L'opérateur {{JSxRef("typeof")}}
