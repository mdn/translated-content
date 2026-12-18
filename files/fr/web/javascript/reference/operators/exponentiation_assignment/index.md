---
title: Affectation après exponentiation (**=)
slug: Web/JavaScript/Reference/Operators/Exponentiation_assignment
l10n:
  sourceCommit: 20093e6d064fe1a7efd57e70b99b4af9bb5fa970
---

L'opérateur **d'affectation après exponentiation (`**=`)** effectue une [exponentiation](/fr/docs/Web/JavaScript/Reference/Operators/Exponentiation) sur les deux opérandes et assigne le résultat à l'opérande de gauche.

{{InteractiveExample("Démonstration JavaScript&nbsp;: l'opérateur d'affectation après exponentiation (**=)")}}

```js interactive-example
let a = 3;

console.log((a **= 2));
// Résultat attendu : 9

console.log((a **= 0));
// Résultat attendu : 1

console.log((a **= "bonjour"));
// Résultat attendu : NaN
```

## Syntaxe

```js-nolint
x **= y
```

### Paramètres

- `x`
  - : Une cible d'affectation valide, telle qu'un [identifiant](/fr/docs/Web/JavaScript/Reference/Lexical_grammar#identifiants) ou un [accesseur de propriété](/fr/docs/Web/JavaScript/Reference/Operators/Property_accessors). Sa valeur actuelle est convertie en [nombre ou grand entier](/fr/docs/Web/JavaScript/Guide/Data_structures#conversion_numérique).
- `y`
  - : Une expression avec [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 2 (assignment) ou plus. Sa valeur est convertie en [nombre ou grand entier](/fr/docs/Web/JavaScript/Guide/Data_structures#conversion_numérique).

### Valeur de retour

Le nombre ou grand entier produit par [`x ** y`](/fr/docs/Web/JavaScript/Reference/Operators/Exponentiation) en utilisant la valeur originale de `x`.

## Description

`x **= y` est équivalent à `x = x ** y`, sauf que l'expression `x` n'est évaluée qu'une seule fois.

## Exemples

### Affecter après exponentiation en utilisant des nombres

```js
let truc = 5;
truc **= 2; // 25
```

D'autres valeurs qui ne sont pas des grands entiers sont converties en nombres&nbsp;:

```js
let machin = 5;
machin **= "toto"; // NaN
```

### Affectation après exponentiation en utilisant des grands entiers

```js
let toto = 3n;
toto **= 2n; // 9n
toto **= 1; // TypeError: Cannot mix BigInt and other types, use explicit conversions
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [Les opérateurs d'affectation dans le guide JavaScript](/fr/docs/Web/JavaScript/Guide/Expressions_and_operators#opérateurs_daffectation)
- [Exponentiation (`**`)](/fr/docs/Web/JavaScript/Reference/Operators/Exponentiation)
