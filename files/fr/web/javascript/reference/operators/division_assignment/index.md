---
title: Affectation après division (/=)
slug: Web/JavaScript/Reference/Operators/Division_assignment
l10n:
  sourceCommit: 20093e6d064fe1a7efd57e70b99b4af9bb5fa970
---

L'opérateur **d'affectation après division (`/=`)** effectue une [division](/fr/docs/Web/JavaScript/Reference/Operators/Division) sur les deux opérandes et assigne le résultat à l'opérande de gauche.

{{InteractiveExample("Démonstration JavaScript&nbsp;: l'opérateur d'affectation après division (/=)")}}

```js interactive-example
let a = 3;

a /= 2;
console.log(a);
// Résultat attendu : 1.5

a /= 0;
console.log(a);
// Résultat attendu : Infinity

a /= "hello";
console.log(a);
// Résultat attendu : NaN
```

## Syntaxe

```js-nolint
x /= y
```

### Paramètres

- `x`
  - : Une cible d'affectation valide, telle qu'un [identifiant](/fr/docs/Web/JavaScript/Reference/Lexical_grammar#identifiants) ou un [accès à une propriété](/fr/docs/Web/JavaScript/Reference/Operators/Property_accessors). Sa valeur actuelle est convertie en [un nombre ou un grand entier](/fr/docs/Web/JavaScript/Guide/Data_structures#conversion_numérique).
- `y`
  - : Une expression avec une [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) de 2 (affectation) ou plus. Sa valeur est convertie en [un nombre ou un grand entier](/fr/docs/Web/JavaScript/Guide/Data_structures#conversion_numérique).

### Valeur de retour

Un nombre ou un grand entier produit par [`x / y`](/fr/docs/Web/JavaScript/Reference/Operators/Division) en utilisant la valeur originale de `x`.

## Description

`x /= y` est équivalent à `x = x / y`, sauf que l'expression `x` n'est évaluée qu'une seule fois.

## Exemples

### Affecter après une division en utilisant des nombres

```js
let truc = 5;

truc /= 2; // 2.5
truc /= 2; // 1.25
truc /= 0; // Infinity
```

Les autres valeurs qui ne sont pas des grands entiers sont converties en nombres&nbsp;:

```js
let truc = 5;
truc /= "2"; // 2.5
truc /= "toto"; // NaN
```

### Affecter après une division en utilisant des grands entiers

```js
let toto = 3n;
toto /= 2n; // 1n
toto /= 2n; // 0n

toto /= 0n; // RangeError: BigInt division by zero
toto /= 1; // TypeError: Cannot mix BigInt and other types, use explicit conversions
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [Les opérateurs d'affectation dans le guide JavaScript](/fr/docs/Web/JavaScript/Guide/Expressions_and_operators#opérateurs_daffectation)
- [Division (`/`)](/fr/docs/Web/JavaScript/Reference/Operators/Division)
