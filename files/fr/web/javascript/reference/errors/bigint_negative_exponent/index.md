---
title: "RangeError: BigInt negative exponent"
slug: Web/JavaScript/Reference/Errors/BigInt_negative_exponent
l10n:
  sourceCommit: 61f27416f7cfa79bd102042eeb3e44fe629d9c95
---

L'exception JavaScript «&nbsp;BigInt negative exponent&nbsp;» se produit lorsqu'une valeur {{JSxRef("BigInt")}} est élevée à une puissance négative exprimée avec une valeur `BigInt`.

## Message

```plain
RangeError: Exponent must be positive (basé sur le moteur V8)
RangeError: BigInt negative exponent (Firefox)
RangeError: Negative exponent is not allowed (Safari)
```

## Type d'erreur

{{JSxRef("RangeError")}}.

## Quel est le problème ?

L'exposant utilisé pour une opération [d'exponentiation](/fr/docs/Web/JavaScript/Reference/Operators/Exponentiation) doit être positif. Un exposant négatif conduit à prendre un inverse de la base, le résultat est entre -1 et 1 dans presque tous les cas, ce qui est arrondi en `0n`. Pour éviter de tels problèmes, les exposants négatifs ne sont pas autorisés. Vérifiez le signe de l'exposant avant de réaliser l'exponentiation.

## Exemples

### Utiliser un grand entier négatif comme exposant

```js example-bad
const a = 1n;
const b = -1n;
const c = a ** b;
// RangeError: BigInt negative exponent
```

À la place, vérifiez d'abord si l'exposant est négatif, puis produisez soit une erreur avec un message plus spécifique, soit utilisez une valeur différente, comme `0n` ou `undefined`.

```js example-good
const a = 1n;
const b = -1n;
const quotient = b >= 0n ? a ** b : 0n;
```

## Voir aussi

- L'objet natif {{JSxRef("BigInt")}}
- [L'exponentiation (`**`)](/fr/docs/Web/JavaScript/Reference/Operators/Exponentiation)
