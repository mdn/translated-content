---
title: "RangeError: repeat count must be non-negative"
slug: Web/JavaScript/Reference/Errors/Negative_repetition_count
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;repeat count must be non-negative&nbsp;» se produit lorsque la méthode {{JSxRef("String.prototype.repeat()")}} est utilisée avec un argument `count` qui est un nombre négatif.

## Message

```plain
RangeError: Invalid count value: -1 (basé sur le moteur V8)
RangeError: repeat count must be non-negative (Firefox)
RangeError: String.prototype.repeat argument must be greater than or equal to 0 and not be Infinity (Safari)
```

## Type d'erreur

{{JSxRef("RangeError")}}.

## Quel est le problème ?

La méthode {{JSxRef("String.prototype.repeat()")}} est utilisée avec un argument `count` indiquant le nombre de fois que la chaîne de caractères doit être répétée. Il doit être compris entre 0 et inférieur à {{JSxRef("Infinity")}} positif et ne peut pas être un nombre négatif. L'intervalle des valeurs autorisées peut être décrit ainsi&nbsp;: \[0, +∞).

## Exemples

### Cas invalides

```js example-bad
"abc".repeat(-1); // RangeError
```

### Cas valides

```js example-good
"abc".repeat(0); // ''
"abc".repeat(1); // 'abc'
"abc".repeat(2); // 'abcabc'
"abc".repeat(3.5); // 'abcabcabc' (le count est converti en entier)
```

## Voir aussi

- La méthode {{JSxRef("String.prototype.repeat()")}}
