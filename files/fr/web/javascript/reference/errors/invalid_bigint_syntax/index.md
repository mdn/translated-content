---
title: "SyntaxError: invalid BigInt syntax"
slug: Web/JavaScript/Reference/Errors/Invalid_BigInt_syntax
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;invalid BigInt syntax&nbsp;» se produit lorsqu'une valeur de type chaîne de caractères est convertie en {{JSxRef("BigInt")}} mais qu'elle n'a pas pu être analysée comme un entier.

## Message

```plain
SyntaxError: Cannot convert x to a BigInt (basé sur le moteur V8)
SyntaxError: invalid BigInt syntax (Firefox)
SyntaxError: Failed to parse String to BigInt (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème&nbsp;?

Lorsque vous utilisez la fonction {{JSxRef("BigInt/BigInt", "BigInt()")}} afin de convertir une chaîne de caractères en grand entier, la chaîne de caractères est analysée de la même manière que le code source, et la valeur résultante doit être un nombre entier.

## Exemples

### Cas invalides

```js example-bad
const a = BigInt("1.5");
const b = BigInt("1n");
const c = BigInt.asIntN(4, "8n");
// SyntaxError: invalid BigInt syntax
```

### Cas valides

```js example-good
const a = BigInt("1");
const b = BigInt("  1   ");
const c = BigInt.asIntN(4, "8");
```

## Voir aussi

- L'objet natif {{JSxRef("BigInt")}}
