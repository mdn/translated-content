---
title: Soustraction (-)
slug: Web/JavaScript/Reference/Operators/Subtraction
l10n:
  sourceCommit: 20093e6d064fe1a7efd57e70b99b4af9bb5fa970
---

L'opérateur de **soustraction (`-`)** effectue la soustraction entre les deux opérandes et fournit la différence obtenue.

{{InteractiveExample("Démonstration JavaScript&nbsp;: l'opérateur de soustraction (-)")}}

```js interactive-example
console.log(5 - 3);
// Résultat attendu : 2

console.log(3.5 - 5);
// Résultat attendu : -1.5

console.log(5 - "bonjour");
// Résultat attendu : NaN

console.log(5 - true);
// Résultat attendu : 4
```

## Syntaxe

```js-nolint
x - y
```

### Paramètres

- `x`
  - : Une expression avec [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 11 (addition) ou plus. Sa valeur est convertie en [un nombre ou un grand entier](/fr/docs/Web/JavaScript/Guide/Data_structures#conversion_en_nombre).
- `y`
  - : Une expression avec [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 12 (multiplication) ou plus. Sa valeur est convertie en [un nombre ou un grand entier](/fr/docs/Web/JavaScript/Guide/Data_structures#conversion_en_nombre).

### Valeur de retour

Un nombre ou un grand entier représentant la différence entre `x` et `y`.

## Description

L'opérateur `-` est surchargé pour deux types d'opérandes&nbsp;: nombre et [grand entier](/fr/docs/Web/JavaScript/Reference/Global_Objects/BigInt). Il [convertit d'abord les deux opérandes en valeurs numériques](/fr/docs/Web/JavaScript/Guide/Data_structures#conversion_en_nombre) et teste leur type. Il effectue une soustraction de grands entiers si les deux opérandes deviennent des grands entiers&nbsp;; sinon, il effectue une soustraction de nombres. Une {{JSxRef("TypeError")}} est levée si un opérande devient un grand entier mais que l'autre devient un nombre.

Lorsque la soustraction numérique est effectuée, `x - y` est défini comme étant équivalent à `x + -y`, donc les règles de [l'addition](/fr/docs/Web/JavaScript/Reference/Operators/Addition) s'appliquent&nbsp;:

- Si l'un des opérandes est `NaN`, le résultat est `NaN`
- `Infinity - Infinity` est `NaN`
- Lorsque le résultat mathématique est 0, `0` est retourné sauf si la soustraction est `-0 - 0`, auquel cas `-0` est retourné.

## Exemples

### Soustraction avec des nombres

```js
5 - 3; // 2
3 - 5; // -2
```

Les autres valeurs qui ne sont pas des grands entiers sont converties en nombres&nbsp;:

```js
"toto" - 3; // NaN ; "toto" est converti en le nombre NaN
5 - "3"; // 2; "3" est converti en le nombre 3
```

### Soustraction avec des grands entiers

```js
2n - 1n; // 1n
```

Vous ne pouvez pas mélanger des opérandes grands entiers et des nombres dans une soustraction.

```js example-bad
2n - 1; // TypeError: Cannot mix BigInt and other types, use explicit conversions
2 - 1n; // TypeError: Cannot mix BigInt and other types, use explicit conversions
```

Pour effectuer une soustraction avec un grand entier et une valeur qui n'est pas un grand entier, convertissez l'un des opérandes&nbsp;:

```js
2n - BigInt(1); // 1n
Number(2n) - 1; // 1
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [Addition (`+`)](/fr/docs/Web/JavaScript/Reference/Operators/Addition)
- [Division (`/`)](/fr/docs/Web/JavaScript/Reference/Operators/Division)
- [Multiplication (`*`)](/fr/docs/Web/JavaScript/Reference/Operators/Multiplication)
- [Reste (`%`)](/fr/docs/Web/JavaScript/Reference/Operators/Remainder)
- [Exponentiation (`**`)](/fr/docs/Web/JavaScript/Reference/Operators/Exponentiation)
- [Incrémentation (`++`)](/fr/docs/Web/JavaScript/Reference/Operators/Increment)
- [Décrémentation (`--`)](/fr/docs/Web/JavaScript/Reference/Operators/Decrement)
- [Négation unaire (`-`)](/fr/docs/Web/JavaScript/Reference/Operators/Unary_negation)
- [Plus unaire (`+`)](/fr/docs/Web/JavaScript/Reference/Operators/Unary_plus)
