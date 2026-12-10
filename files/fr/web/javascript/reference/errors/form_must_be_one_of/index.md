---
title: "RangeError: form must be one of 'NFC', 'NFD', 'NFKC', or 'NFKD'"
slug: Web/JavaScript/Reference/Errors/Form_must_be_one_of
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;form must be one of 'NFC', 'NFD', 'NFKC', or 'NFKD'&nbsp;» se produit lorsqu'une chaîne de caractères non reconnue est passée à la méthode {{JSxRef("String.prototype.normalize()")}}.

## Message

```plain
RangeError: The normalization form should be one of NFC, NFD, NFKC, NFKD. (basé sur le moteur V8)
RangeError: form must be one of 'NFC', 'NFD', 'NFKC', or 'NFKD' (Firefox)
RangeError: argument does not match any normalization form (Safari)
```

## Type d'erreur

{{JSxRef("RangeError")}}.

## Quel est le problème ?

La méthode {{JSxRef("String.prototype.normalize()")}} n'accepte que les quatre valeurs suivantes comme argument `form`&nbsp;: `"NFC"`, `"NFD"`, `"NFKC"`, ou `"NFKD"`. Si vous passez une autre valeur, une erreur est levée. Consultez la référence de `normalize()` pour en savoir plus sur les différentes formes de normalisation.

## Exemples

### Cas invalides

```js example-bad
"toto".normalize("nfc"); // RangeError
"toto".normalize(" NFC "); // RangeError
```

### Cas valides

```js example-good
"toto".normalize("NFC"); // 'toto'
```

## Voir aussi

- La méthode {{JSxRef("String.prototype.normalize()")}}
