---
title: Affectation après OU exclusif binaire (^=)
slug: Web/JavaScript/Reference/Operators/Bitwise_XOR_assignment
l10n:
  sourceCommit: 20093e6d064fe1a7efd57e70b99b4af9bb5fa970
---

L'opérateur **d'affectation après OU exclusif binaire (`^=`)** effectue un [OU exclusif binaire](/fr/docs/Web/JavaScript/Reference/Operators/Bitwise_XOR) sur les deux opérandes et affecte le résultat à l'opérande de gauche.

{{InteractiveExample("Démonstration JavaScript&nbsp;: opérateur d'affectation après OU exclusif binaire (^=)", "shorter")}}

```js interactive-example
let a = 5; // 00000000000000000000000000000101
a ^= 3; // 00000000000000000000000000000011

console.log(a); // 00000000000000000000000000000110
// Résultat attendu : 6
```

## Syntaxe

```js-nolint
x ^= y
```

### Paramètres

- `x`
  - : Une cible d'affectation valide, telle qu'un [identifiant](/fr/docs/Web/JavaScript/Reference/Lexical_grammar#identifiants) ou un [accesseur de propriété](/fr/docs/Web/JavaScript/Reference/Operators/Property_accessors). Sa valeur actuelle est convertie en [entier signé sur 32 bits](/fr/docs/Web/JavaScript/Reference/Global_Objects/Number#conversion_en_nombre_à_longueur_fixe) ou en [grand entier](/fr/docs/Web/JavaScript/Reference/Global_Objects/BigInt#conversion_en_grand_entier).
- `y`
  - : Une expression avec [la précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 2 (affectation) ou plus. Sa valeur est convertie en [entier signé sur 32 bits](/fr/docs/Web/JavaScript/Reference/Global_Objects/Number#conversion_en_nombre_à_longueur_fixe) ou en [grand entier](/fr/docs/Web/JavaScript/Reference/Global_Objects/BigInt#conversion_en_grand_entier).

### Valeur de retour

Le nombre ou grand entier produit par [`x ^ y`](/fr/docs/Web/JavaScript/Reference/Operators/Bitwise_XOR) en utilisant la valeur originale de `x`.

## Description

`x ^= y` est équivalent à `x = x ^ y`, sauf que l'expression `x` n'est évaluée qu'une seule fois.

## Exemples

### Utiliser l'opérateur d'affectation après OU exclusif binaire

```js
let a = 5; // (00000000000000000000000000000101)
a ^= 3; // (00000000000000000000000000000011)

console.log(a); // 6 (00000000000000000000000000000110)

let b = 5; // (00000000000000000000000000000101)
b ^= 0; // (00000000000000000000000000000000)

console.log(b); // 5 (00000000000000000000000000000101)

let c = 5n;
c ^= 3n;
console.log(c); // 6n
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [Les opérateurs d'affectation dans le guide JavaScript](/fr/docs/Web/JavaScript/Guide/Expressions_and_operators#opérateurs_daffectation)
- [OU exclusif binaire (`^`)](/fr/docs/Web/JavaScript/Reference/Operators/Bitwise_XOR)
