---
title: "RangeError: repeat count must be less than infinity"
slug: Web/JavaScript/Reference/Errors/Resulting_string_too_large
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;repeat count must be less than infinity&nbsp;» se produit lorsque la méthode {{JSxRef("String.prototype.repeat()")}} est utilisée avec un argument `count` qui est infini.

## Message

```plain
RangeError: Invalid string length (basé sur le moteur V8)
RangeError: Invalid count value: Infinity (basé sur le moteur V8)
RangeError: repeat count must be less than infinity and not overflow maximum string size (Firefox)
RangeError: Out of memory (Safari)
RangeError: String.prototype.repeat argument must be greater than or equal to 0 and not be Infinity (Safari)
```

## Type d'erreur

{{JSxRef("RangeError")}}.

## Quel est le problème ?

La méthode {{JSxRef("String.prototype.repeat()")}} a été utilisée. Elle possède un paramètre `count` indiquant le nombre de fois que la chaîne de caractères doit être répétée. Il doit être compris entre 0 et moins que {{JSxRef("Infinity")}} positif et ne peut pas être un nombre négatif. L'intervalle des valeurs autorisées peut être décrit ainsi&nbsp;: \[0, +∞).

La chaîne de caractères résultante ne peut pas non plus dépasser la taille maximale d'une chaîne de caractères, qui peut varier selon les moteurs JavaScript. Pour Firefox (SpiderMonkey), la taille maximale d'une chaîne de caractères est de 2<sup>30</sup> - 2 (\~2GiB).

## Exemples

### Cas invalides

```js example-bad
"abc".repeat(Infinity); // RangeError
"a".repeat(2 ** 30); // RangeError
```

### Cas valides

```js example-good
"abc".repeat(0); // ''
"abc".repeat(1); // 'abc'
"abc".repeat(2); // 'abcabc'
"abc".repeat(3.5); // 'abcabcabc' (le compteur est converti en entier)
```

## Voir aussi

- La méthode {{JSxRef("String.prototype.repeat()")}}
