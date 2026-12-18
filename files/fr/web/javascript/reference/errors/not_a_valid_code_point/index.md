---
title: "RangeError: argument is not a valid code point"
slug: Web/JavaScript/Reference/Errors/Not_a_valid_code_point
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;Invalid code point&nbsp;» se produit lorsque des valeurs {{JSxRef("NaN")}}, des entiers négatifs (-1), des non-entiers (5.4) ou des valeurs supérieures à 0x10FFFF (1114111) sont utilisées avec {{JSxRef("String.fromCodePoint()")}}.

## Message

```plain
RangeError: Invalid code point -1 (basé sur le moteur V8)
RangeError: -1 is not a valid code point (Firefox)
RangeError: Arguments contain a value that is out of range of code points (Safari)
```

## Type d'erreur

{{JSxRef("RangeError")}}.

## Quel est le problème ?

{{JSxRef("String.fromCodePoint()")}} lève cette erreur lorsqu'elle reçoit des valeurs {{JSxRef("NaN")}}, des entiers négatifs (-1), des non-entiers (5.4) ou des valeurs supérieures à 0x10FFFF (1114111).

Un [point de code <sup>(angl.)</sup>](https://en.wikipedia.org/wiki/Code_point) est une valeur dans l'espace de codes Unicode&nbsp;; c'est-à-dire la plage d'entiers allant de `0` à `0x10FFFF`.

## Examples

### Cas invalides

```js example-bad
String.fromCodePoint("_"); // RangeError
String.fromCodePoint(Infinity); // RangeError
String.fromCodePoint(-1); // RangeError
String.fromCodePoint(3.14); // RangeError
String.fromCodePoint(3e-2); // RangeError
String.fromCodePoint(NaN); // RangeError
```

### Cas valides

```js example-good
String.fromCodePoint(42); // "*"
String.fromCodePoint(65, 90); // "AZ"
String.fromCodePoint(0x404); // 'Є' (U+0404)
String.fromCodePoint(0x2f804); // '你' (U+2F804)
String.fromCodePoint(194564); // '你'
String.fromCodePoint(0x1d306, 0x61, 0x1d307); // '𝌆a𝌇'
```

## Voir aussi

- La méthode statique {{JSxRef("String.fromCodePoint()")}}
