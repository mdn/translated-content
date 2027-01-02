---
title: Affectation après décalage à droite (>>=)
slug: Web/JavaScript/Reference/Operators/Right_shift_assignment
l10n:
  sourceCommit: 20093e6d064fe1a7efd57e70b99b4af9bb5fa970
---

L'opérateur **d'affectation après décalage à droite (`>>=`)** effectue un [décalage à droite](/fr/docs/Web/JavaScript/Reference/Operators/Right_shift) sur les deux opérandes et assigne le résultat à l'opérande de gauche.

{{InteractiveExample("Démonstration JavaScript&nbsp;: l'opérateur d'affectation après décalage à droite (>>=)")}}

```js interactive-example
let a = 5; //  00000000000000000000000000000101

a >>= 2; //  00000000000000000000000000000001
console.log(a);
// Résultat attendu : 1

let b = -5; //  11111111111111111111111111111011

b >>= 2; //  11111111111111111111111111111110
console.log(b);
// Résultat attendu : -2
```

## Syntaxe

```js-nolint
x >>= y
```

### Paramètres

- `x`
  - : Une cible d'affectation valide, telle qu'un [identifiant](/fr/docs/Web/JavaScript/Reference/Lexical_grammar#identifiants) ou un [accesseur de propriété](/fr/docs/Web/JavaScript/Reference/Operators/Property_accessors). Sa valeur actuelle est convertie en [entier signé sur 32 bits](/fr/docs/Web/JavaScript/Reference/Global_Objects/Number#conversion_en_nombre_à_longueur_fixe) ou en [grand entier](/fr/docs/Web/JavaScript/Reference/Global_Objects/BigInt#conversion_en_grand_entier).
- `y`
  - : Une expression avec [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 2 (affectation) ou plus. Sa valeur est convertie en [entier non signé sur 32 bits](/fr/docs/Web/JavaScript/Reference/Global_Objects/Number#conversion_en_nombre_à_longueur_fixe) ou en [grand entier](/fr/docs/Web/JavaScript/Reference/Global_Objects/BigInt#conversion_en_grand_entier). Pour les nombres, les cinq bits les plus bas donnent le nombre de décalages. Pour les grands entiers, un compte négatif inverse la direction du décalage.

### Valeur de retour

Le nombre ou grand entier produit par [`x >> y`](/fr/docs/Web/JavaScript/Reference/Operators/Right_shift) en utilisant la valeur originale de `x`.

## Description

`x >>= y` est équivalent à `x = x >> y`, sauf que l'expression `x` n'est évaluée qu'une seule fois.

## Exemples

### Utiliser l'opérateur d'affectation après décalage à droite

```js
let a = 5; //   (00000000000000000000000000000101)
a >>= 2; //   1 (00000000000000000000000000000001)

let b = -5; //  (-00000000000000000000000000000101)
b >>= 2; //  -2 (-00000000000000000000000000000010)

let c = 5n;
c >>= 2n; // 1n
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [Les opérateurs d'affectation dans le guide JavaScript](/fr/docs/Web/JavaScript/Guide/Expressions_and_operators#opérateurs_daffectation)
- [Décalage à droite (`>>`)](/fr/docs/Web/JavaScript/Reference/Operators/Right_shift)
