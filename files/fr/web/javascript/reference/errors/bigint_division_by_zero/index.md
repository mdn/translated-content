---
title: "RangeError: BigInt division by zero"
slug: Web/JavaScript/Reference/Errors/BigInt_division_by_zero
l10n:
  sourceCommit: 61f27416f7cfa79bd102042eeb3e44fe629d9c95
---

L'exception JavaScript «&nbsp;BigInt division by zero&nbsp;» se produit lorsqu'une valeur {{JSxRef("BigInt")}} est divisée par `0n`.

## Message

```plain
RangeError: Division by zero (basé sur le moteur V8)
RangeError: BigInt division by zero (Firefox)
RangeError: 0 is an invalid divisor value. (Safari)
```

## Type d'erreur

{{JSxRef("RangeError")}}.

## Quel est le problème ?

Le diviseur utilisé pour une [division](/fr/docs/Web/JavaScript/Reference/Operators/Division) ou [le calcul d'un reste](/fr/docs/Web/JavaScript/Reference/Operators/Remainder) est `0n`. Pour les valeurs de type {{JSxRef("Number")}}, la division arithmétique par 0 produit [`Infinity`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Infinity), mais il n'existe pas de «&nbsp;valeur infinie&nbsp;» avec les grands entiers, et une erreur est donc déclenchée. Vérifiez si le diviseur vaut `0n` avant d'effectuer la division.

## Exemples

### Division par `0n`

```js example-bad
const a = 1n;
const b = 0n;
const quotient = a / b;
// RangeError: BigInt division by zero
```

À la place, vérifiez d'abord si le diviseur vaut `0n`, puis produisez soit une erreur avec un message plus spécifique, soit utilisez une valeur différente, comme `Infinity` ou `undefined`.

```js example-good
const a = 1n;
const b = 0n;
const quotient = b === 0n ? undefined : a / b;
```

## Voir aussi

- L'objet natif {{JSxRef("BigInt")}}
- [La division (`/`)](/fr/docs/Web/JavaScript/Reference/Operators/Division)
- [Le reste (`%`)](/fr/docs/Web/JavaScript/Reference/Operators/Remainder)
