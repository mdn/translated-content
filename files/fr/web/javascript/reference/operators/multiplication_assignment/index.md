---
title: Affectation après multiplication (*=)
slug: Web/JavaScript/Reference/Operators/Multiplication_assignment
l10n:
  sourceCommit: 20093e6d064fe1a7efd57e70b99b4af9bb5fa970
---

L'opérateur **d'affectation après multiplication (`*=`)** effectue une [multiplication](/fr/docs/Web/JavaScript/Reference/Operators/Multiplication) sur les deux opérandes et assigne le résultat à l'opérande de gauche.

{{InteractiveExample("Démonstration JavaScript&nbsp;: l'opérateur d'affectation après multiplication (*=)")}}

```js interactive-example
let a = 2;

console.log((a *= 3));
// Résultat attendu : 6

console.log((a *= "bonjour"));
// Résultat attendu : NaN
```

## Syntaxe

```js-nolint
x *= y
```

### Paramètres

- `x`
  - : Une cible d'affectation valide, telle qu'un [identifiant](/fr/docs/Web/JavaScript/Reference/Lexical_grammar#identifiants) ou un [accesseur de propriété](/fr/docs/Web/JavaScript/Reference/Operators/Property_accessors). Sa valeur actuelle est convertie en [nombre ou grand entier](/fr/docs/Web/JavaScript/Guide/Data_structures#conversion_numérique).
- `y`
  - : Une expression avec [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 2 (affectation) ou plus. Sa valeur est convertie en [nombre ou grand entier](/fr/docs/Web/JavaScript/Guide/Data_structures#conversion_numérique).

### Valeur de retour

Le nombre ou grand entier produit par [`x * y`](/fr/docs/Web/JavaScript/Reference/Operators/Multiplication) en utilisant la valeur originale de `x`.

## Description

`x *= y` est équivalent à `x = x * y`, sauf que l'expression `x` n'est évaluée qu'une seule fois.

## Exemples

### Affectation après multiplication avec des nombres

```js
let truc = 5;
truc *= 2; // 10
```

Les autres valeurs qui ne sont pas des grands entiers sont converties en nombres&nbsp;:

```js
let truc = 5;
truc *= "toto"; // NaN
```

### Affectation après multiplication avec des grands entiers

```js
let toto = 3n;
toto *= 2n; // 6n
toto *= 1; // TypeError: Cannot mix BigInt and other types, use explicit conversions
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [Les opérateurs d'affectation dans le guide JavaScript](/fr/docs/Web/JavaScript/Guide/Expressions_and_operators#opérateurs_daffectation)
- [Multiplication (`*`)](/fr/docs/Web/JavaScript/Reference/Operators/Multiplication)
