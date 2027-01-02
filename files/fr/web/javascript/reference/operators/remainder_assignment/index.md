---
title: Affectation après reste (%=)
slug: Web/JavaScript/Reference/Operators/Remainder_assignment
l10n:
  sourceCommit: 20093e6d064fe1a7efd57e70b99b4af9bb5fa970
---

L'opérateur **d'affectation après reste (`%=`)** effectue le [reste](/fr/docs/Web/JavaScript/Reference/Operators/Remainder) sur les deux opérandes et assigne le résultat à l'opérande de gauche.

{{InteractiveExample("Démonstration JavaScript&nbsp;: l'opérateur d'affectation après reste (%=)")}}

```js interactive-example
let a = 3;

console.log((a %= 2));
// Résultat attendu : 1

console.log((a %= 0));
// Résultat attendu : NaN

console.log((a %= "hello"));
// Résultat attendu : NaN
```

## Syntaxe

```js-nolint
x %= y
```

### Paramètres

- `x`
  - : Une cible d'affectation valide, telle qu'un [identifiant](/fr/docs/Web/JavaScript/Reference/Lexical_grammar#identifiants) ou un [accesseur de propriété](/fr/docs/Web/JavaScript/Reference/Operators/Property_accessors). Sa valeur actuelle est convertie en [nombre ou grand entier](/fr/docs/Web/JavaScript/Guide/Data_structures#conversion_en_nombre).
- `y`
  - : Une expression avec [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 2 (assignment) ou plus. Sa valeur est convertie en [nombre ou grand entier](/fr/docs/Web/JavaScript/Guide/Data_structures#conversion_en_nombre).

### Valeur de retour

Le nombre ou grand entier produit par [`x % y`](/fr/docs/Web/JavaScript/Reference/Operators/Remainder) en utilisant la valeur originale de `x`.

## Description

`x %= y` est équivalent à `x = x % y`, sauf que l'expression `x` n'est évaluée qu'une seule fois.

## Exemples

### Utiliser l'opérateur d'affectation après reste

```js
let truc = 5;

truc %= 2; // 1
truc %= "toto"; // NaN
truc %= 0; // NaN

let toto = 3n;
toto %= 2n; // 1n
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [Les opérateurs d'affectation dans le guide JavaScript](/fr/docs/Web/JavaScript/Guide/Expressions_and_operators#opérateurs_daffectation)
- [Reste (`%`)](/fr/docs/Web/JavaScript/Reference/Operators/Remainder)
