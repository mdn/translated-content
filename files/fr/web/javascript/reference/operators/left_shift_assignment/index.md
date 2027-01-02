---
title: Affectation après décalage à gauche (<<=)
slug: Web/JavaScript/Reference/Operators/Left_shift_assignment
l10n:
  sourceCommit: 20093e6d064fe1a7efd57e70b99b4af9bb5fa970
---

L'opérateur **d'affectation après décalage à gauche (`<<=`)** effectue un [décalage à gauche](/fr/docs/Web/JavaScript/Reference/Operators/Left_shift) sur les deux opérandes et assigne le résultat à l'opérande gauche.

{{InteractiveExample("Démonstration JavaScript&nbsp;: l'opérateur d'affectation après décalage à gauche (<<=)", "shorter")}}

```js interactive-example
let a = 5; // 00000000000000000000000000000101

a <<= 2; // 00000000000000000000000000010100

console.log(a);
// Résultat attendu : 20
```

## Syntaxe

```js-nolint
x <<= y
```

### Paramètres

- `x`
  - : Une cible d'affectation valide, telle qu'un [identifiant](/fr/docs/Web/JavaScript/Reference/Lexical_grammar#identifiants) ou un [accès à une propriété](/fr/docs/Web/JavaScript/Reference/Operators/Property_accessors). Sa valeur actuelle est convertie en un [entier signé sur 32 bits](/fr/docs/Web/JavaScript/Reference/Global_Objects/Number#conversion_en_nombre_à_longueur_fixe) ou un [grand entier](/fr/docs/Web/JavaScript/Reference/Global_Objects/BigInt#conversion_en_grand_entier).
- `y`
  - : Une expression avec [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 2 (affectation) ou plus. Sa valeur est convertie en un [entier non signé sur 32 bits](/fr/docs/Web/JavaScript/Reference/Global_Objects/Number#conversion_en_nombre_à_longueur_fixe) ou un [grand entier](/fr/docs/Web/JavaScript/Reference/Global_Objects/BigInt#conversion_en_grand_entier). Pour les nombres, les cinq bits les plus bas donnent le nombre de décalages. Pour les grands entiers, un nombre négatif inverse la direction du décalage.

### Valeur de retour

Le nombre ou grand entier produit par [`x << y`](/fr/docs/Web/JavaScript/Reference/Operators/Left_shift) en utilisant la valeur originale de `x`.

## Description

`x <<= y` est équivalent à `x = x << y`, sauf que l'expression `x` n'est évaluée qu'une seule fois.

## Exemples

### Utiliser l'opérateur d'affectation après décalage à gauche

```js
let a = 5;
// 00000000000000000000000000000101

a <<= 2; // 20
// 00000000000000000000000000010100

let b = 5n;
b <<= 2n; // 20n
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [Les opérateurs d'affectation dans le guide JavaScript](/fr/docs/Web/JavaScript/Guide/Expressions_and_operators#opérateurs_daffectation)
- [Décalage à gauche (`<<`)](/fr/docs/Web/JavaScript/Reference/Operators/Left_shift)
