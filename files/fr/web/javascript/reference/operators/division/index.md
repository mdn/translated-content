---
title: Division (/)
slug: Web/JavaScript/Reference/Operators/Division
l10n:
  sourceCommit: 02bb697305ecef5f5dbc58f88ffd56d1604779a4
---

L'opérateur de **division (`/`)** produit le quotient de ses opérandes, où l'opérande de gauche est le dividende et l'opérande de droite est le diviseur.

{{InteractiveExample("Démonstration JavaScript&nbsp;: l'opérateur de division (/)")}}

```js interactive-example
console.log(12 / 2);
// Résultat attendu : 6

console.log(3 / 2);
// Résultat attendu : 1.5

console.log(6 / "3");
// Résultat attendu : 2

console.log(2 / 0);
// Résultat attendu : Infinity
```

## Syntaxe

```js-nolint
x / y
```

### Paramètres

- `x`
  - : Une expression avec une [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) de 12 (multiplication) ou plus. Sa valeur est convertie en [un nombre ou un grand entier](/fr/docs/Web/JavaScript/Guide/Data_structures#conversion_numérique).
- `y`
  - : Une expression avec une [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) de 13 (exponentiation) ou plus. Sa valeur est convertie en [un nombre ou un grand entier](/fr/docs/Web/JavaScript/Guide/Data_structures#conversion_numérique).

### Valeur de retour

Un nombre ou un grand entier représentant le quotient de `x` divisé par `y`. La division de grands entiers tronque le quotient vers zéro.

## Description

L'opérateur `/` est surchargé pour deux types d'opérandes&nbsp;: nombre et [grand entier](/fr/docs/Web/JavaScript/Reference/Global_Objects/BigInt). Il commence par [forcer les deux opérandes à des valeurs numériques](/fr/docs/Web/JavaScript/Guide/Data_structures#conversion_numérique) et teste leurs types. Il effectue une division de grands entiers si les deux opérandes deviennent des grands entiers&nbsp;; sinon, il effectue une division de nombres. Une {{JSxRef("TypeError")}} est levée si un opérande devient un grand entier mais que l'autre devient un nombre.

Lorsque la division numérique est effectuée, les résultats sont généralement cohérents avec les mathématiques (sauf pour les erreurs d'arrondi), y compris les interactions avec `Infinity` (par exemple, `Infinity` divisé par un nombre positif fini reste `Infinity`). Le signe du résultat est positif lorsque les deux opérandes ont le même signe, et négatif sinon (`0` et `-0` ont des signes différents). Quelques cas limites&nbsp;:

- Si l'un des opérandes est `NaN`, le résultat est `NaN`
- Si les deux opérandes sont ±Infinity, le résultat est `NaN`
- Si les deux opérandes sont ±0, le résultat est `NaN`
- Si seul `y` est ±0, le résultat est ±Infinity en fonction des signes de `x` et `y` (0 dans ce contexte est interprété comme une valeur infiniment petite)

Pour la division de grands entiers, le résultat est le quotient des deux opérandes tronqué vers zéro, et le reste est ignoré. Une {{JSxRef("RangeError")}} est levée si le diviseur `y` est `0n`. En effet, la division d'un nombre par zéro retourne `Infinity`, `-Infinity` ou `NaN`, mais les grands entiers n'ont pas de concept d'infini.

## Exemples

### Utiliser la division avec des nombres

```js
1 / 2; // 0.5
Math.floor(3 / 2); // 1
1.0 / 2.0; // 0.5

2 / 0; // Infinity
2.0 / 0.0; // Infinity, parce que 0.0 === 0
2.0 / -0.0; // -Infinity
0 / 0; // NaN
```

D'autres valeurs non grands entiers sont converties en nombres&nbsp;:

```js
5 / "2"; // 2.5
5 / "foo"; // NaN
```

### Utiliser la division avec des grands entiers

```js
1n / 2n; // 0n
5n / 3n; // 1n
-1n / 3n; // 0n
1n / -3n; // 0n

2n / 0n; // RangeError: BigInt division by zero
```

Vous ne pouvez pas mélanger des opérandes de type de grands entiers et nombre dans une division.

```js example-bad
2n / 2; // TypeError: Cannot mix BigInt and other types, use explicit conversions
2 / 2n; // TypeError: Cannot mix BigInt and other types, use explicit conversions
```

Pour effectuer une division avec un grand entier et une valeur non grand entier, convertissez l'un des opérandes&nbsp;:

```js
2n / BigInt(2); // 1n
Number(2n) / 2; // 1
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [Addition (`+`)](/fr/docs/Web/JavaScript/Reference/Operators/Addition)
- [Soustraction (`-`)](/fr/docs/Web/JavaScript/Reference/Operators/Subtraction)
- [Multiplication (`*`)](/fr/docs/Web/JavaScript/Reference/Operators/Multiplication)
- [Reste (`%`)](/fr/docs/Web/JavaScript/Reference/Operators/Remainder)
- [Exponentiation (`**`)](/fr/docs/Web/JavaScript/Reference/Operators/Exponentiation)
- [Incrémentation (`++`)](/fr/docs/Web/JavaScript/Reference/Operators/Increment)
- [Décrémentation (`--`)](/fr/docs/Web/JavaScript/Reference/Operators/Decrement)
- [Négation unaire (`-`)](/fr/docs/Web/JavaScript/Reference/Operators/Unary_negation)
- [Plus unaire (`+`)](/fr/docs/Web/JavaScript/Reference/Operators/Unary_plus)
