---
title: Multiplication (*)
slug: Web/JavaScript/Reference/Operators/Multiplication
l10n:
  sourceCommit: 02bb697305ecef5f5dbc58f88ffd56d1604779a4
---

L'opérateur **de multiplication (`*`)** fournit le produit des opérandes.

{{InteractiveExample("Démonstration JavaScript&nbsp;: l'opérateur de multiplication (*)")}}

```js interactive-example
console.log(3 * 4);
// Résultat attendu : 12

console.log(-3 * 4);
// Résultat attendu : -12

console.log("3" * 2);
// Résultat attendu : 6

console.log("toto" * 2);
// Résultat attendu : NaN
```

## Syntaxe

```js-nolint
x * y
```

### Paramètres

- `x`
  - : Une expression avec [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 12 (multiplication) ou plus. Sa valeur est convertie en [nombre ou grand entier](/fr/docs/Web/JavaScript/Guide/Data_structures#conversion_numérique).
- `y`
  - : Une expression avec [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 13 (exponentiation) ou plus. Sa valeur est convertie en [nombre ou grand entier](/fr/docs/Web/JavaScript/Guide/Data_structures#conversion_numérique).

### Valeur de retour

Un nombre ou un grand entier représentant le produit de `x` et `y`.

## Description

L'opérateur `*` est surchargé pour deux types d'opérandes&nbsp;: nombre et [grand entier](/fr/docs/Web/JavaScript/Reference/Global_Objects/BigInt). Il commence par [convertir les deux opérandes en valeurs numériques](/fr/docs/Web/JavaScript/Guide/Data_structures#conversion_numérique) et teste leurs types. Il effectue une multiplication de grands entiers si les deux opérandes deviennent des grands entiers&nbsp;; sinon, il effectue une multiplication de nombres. Une {{JSxRef("TypeError")}} est levée si un opérande devient un grand entier mais que l'autre devient un nombre.

Lorsque la multiplication numérique est effectuée, les résultats sont généralement cohérents avec les mathématiques (sauf pour les erreurs d'arrondi), y compris les interactions avec `Infinity` (par exemple, `Infinity` multiplié par tout nombre positif fini est toujours `Infinity`). Le signe du résultat est positif lorsque les deux opérandes ont le même signe, et négatif sinon (`0` et `-0` ont des signes différents). Quelques cas particuliers&nbsp;:

- Si l'un des opérandes est `NaN`, le résultat est `NaN`
- Si un opérande est ±Infinity et l'autre est ±0, le résultat est `NaN` (0 dans ce contexte est interprété comme une valeur infinitésimale)

## Exemples

### Multiplication avec des nombres

```js
2 * 2; // 4
-2 * 2; // -4

Infinity * 0; // NaN
Infinity * Infinity; // Infinity
```

Les autres valeurs qui ne sont pas des grands entiers sont converties en nombres&nbsp;:

```js
"toto" * 2; // NaN
"2" * 2; // 4
```

### Multiplication avec des grands entiers

```js
2n * 2n; // 4n
-2n * 2n; // -4n
```

Vous ne pouvez pas mélanger des opérandes de type grand entier et nombre dans une multiplication.

```js example-bad
2n * 2; // TypeError: Cannot mix BigInt and other types, use explicit conversions
2 * 2n; // TypeError: Cannot mix BigInt and other types, use explicit conversions
```

Pour effectuer une multiplication avec un grand entier et une valeur autre qu'un grand entier, convertissez l'un des opérandes&nbsp;:

```js
2n * BigInt(2); // 4n
Number(2n) * 2; // 4
```

### Multiplication non associative

Faites attention à l'ordre des opérations. Contrairement aux mathématiques, la multiplication en JavaScript n'est pas toujours associative en raison de la manière dont les résultats intermédiaires sont arrondis. Par exemple, `a * (b * c) !== (a * b) * c`&nbsp;:

```js
const a = 3;
const b = 0.1;
const c = 10;

console.log(a * b * c); // 3.0000000000000004
console.log(a * (b * c)); // 3
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [Addition (`+`)](/fr/docs/Web/JavaScript/Reference/Operators/Addition)
- [Soustraction (`-`)](/fr/docs/Web/JavaScript/Reference/Operators/Subtraction)
- [Division (`/`)](/fr/docs/Web/JavaScript/Reference/Operators/Division)
- [Reste (`%`)](/fr/docs/Web/JavaScript/Reference/Operators/Remainder)
- [Exponentiation (`**`)](/fr/docs/Web/JavaScript/Reference/Operators/Exponentiation)
- [Incrémentation (`++`)](/fr/docs/Web/JavaScript/Reference/Operators/Increment)
- [Décrémentation (`--`)](/fr/docs/Web/JavaScript/Reference/Operators/Decrement)
- [Négation unaire (`-`)](/fr/docs/Web/JavaScript/Reference/Operators/Unary_negation)
- [Plus unaire (`+`)](/fr/docs/Web/JavaScript/Reference/Operators/Unary_plus)
