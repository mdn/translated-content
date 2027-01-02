---
title: Affectation après décalage à droite non signé (>>>=)
slug: Web/JavaScript/Reference/Operators/Unsigned_right_shift_assignment
l10n:
  sourceCommit: 20093e6d064fe1a7efd57e70b99b4af9bb5fa970
---

L'opérateur **d'affectation après décalage à droite non signé (`>>>=`)** effectue un [décalage à droite non signé](/fr/docs/Web/JavaScript/Reference/Operators/Unsigned_right_shift) sur les deux opérandes et assigne le résultat à l'opérande de gauche.

{{InteractiveExample("Démonstration JavaScript&nbsp;: l'opérateur d'affectation après décalage à droite non signé (>>>=)")}}

```js interactive-example
let a = 5; //  00000000000000000000000000000101

a >>>= 2; //  00000000000000000000000000000001
console.log(a);
// Résultat attendu : 1

let b = -5; // -00000000000000000000000000000101

b >>>= 2; //  00111111111111111111111111111110
console.log(b);
// Résultat attendu : 1073741822
```

## Syntaxe

```js-nolint
x >>>= y
```

### Paramètres

- `x`
  - : Une cible d'affectation valide, telle qu'un [identifiant](/fr/docs/Web/JavaScript/Reference/Lexical_grammar#identifiants) ou un [accesseur de propriété](/fr/docs/Web/JavaScript/Reference/Operators/Property_accessors). Sa valeur actuelle est convertie en un [entier non signé sur 32 bits](/fr/docs/Web/JavaScript/Reference/Global_Objects/Number#conversion_en_nombre_à_longueur_fixe).
- `y`
  - : Une expression avec une [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 2 (affectation) ou plus. Sa valeur est convertie en un [entier non signé sur 32 bits](/fr/docs/Web/JavaScript/Reference/Global_Objects/Number#conversion_en_nombre_à_longueur_fixe). Les cinq bits les moins significatifs donnent le nombre de décalages.

### Valeur de retour

L'entier non signé sur 32 bits produit par [`x >>> y`](/fr/docs/Web/JavaScript/Reference/Operators/Unsigned_right_shift) en utilisant la valeur originale de `x`.

## Description

`x >>>= y` est équivalent à `x = x >>> y`, sauf que l'expression `x` n'est évaluée qu'une seule fois.

## Exemples

### Utiliser l'affectation après décalage à droite non signé

```js
let a = 5; // (00000000000000000000000000000101)
a >>>= 2; // 1 (00000000000000000000000000000001)

let b = -5; // (-00000000000000000000000000000101)
b >>>= 2; // 1073741822 (00111111111111111111111111111110)

let c = 5n;
c >>>= 2n; // TypeError: BigInts have no unsigned right shift, use >> instead
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [Les opérateurs d'affectation dans le guide JavaScript](/fr/docs/Web/JavaScript/Guide/Expressions_and_operators#opérateurs_daffectation)
- [Décalage à droite non signé (`>>>`)](/fr/docs/Web/JavaScript/Reference/Operators/Unsigned_right_shift)
