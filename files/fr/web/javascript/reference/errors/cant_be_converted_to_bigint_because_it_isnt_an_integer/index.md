---
title: "RangeError: x can't be converted to BigInt because it isn't an integer"
slug: Web/JavaScript/Reference/Errors/Cant_be_converted_to_BigInt_because_it_isnt_an_integer
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;x can't be converted to BigInt because it isn't an integer&nbsp;» se produit lorsque la fonction {{JSxRef("BigInt/BigInt", "BigInt()")}} est utilisée sur un nombre qui n'est pas entier.

## Message

```plain
RangeError: The number 1.5 cannot be converted to a BigInt because it is not an integer (basé sur le moteur V8 et Firefox)
RangeError: Not an integer (Safari)
```

## Type d'erreur

{{JSxRef("RangeError")}}.

## Quel est le problème ?

Lorsqu'on utilise la fonction {{JSxRef("BigInt/BigInt", "BigInt()")}} afin de convertir un nombre en un grand entier, le nombre doit être une valeur entière (telle que {{JSxRef("Number.isInteger()")}} retourne vrai).

## Exemples

### Cas invalides

```js example-bad
const a = BigInt(1.5);
// RangeError: The number 1.5 cannot be converted to a BigInt because it is not an integer
const b = BigInt(NaN);
// RangeError: NaN cannot be converted to a BigInt because it is not an integer
```

### Cas valides

```js example-good
const a = BigInt(1);
```

## Voir aussi

- Le constructeur {{JSxRef("BigInt/BigInt", "BigInt()")}}
- La méthode statique {{JSxRef("Number.isInteger()")}}
