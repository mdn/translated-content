---
title: "SyntaxError: invalid named capture reference in regular expression"
slug: Web/JavaScript/Reference/Errors/Regex_invalid_named_capture_reference
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;invalid named capture reference in regular expression&nbsp;» se produit lorsqu'un motif d'expression rationnelle contient une [rétro-référence nommée](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Named_backreference) qui ne fait pas référence à un [groupe capturant nommé](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Named_capturing_group) avant lui. Le message d'erreur similaire «&nbsp;invalid named reference in regular expression&nbsp;» est levé lorsque la séquence `\k` est rencontrée mais n'est pas suivie de `<`.

## Message

```plain
SyntaxError: Invalid regular expression: /\k<x>/u: Invalid named capture referenced (basé sur le moteur V8)
SyntaxError: invalid named capture reference in regular expression (Firefox)
SyntaxError: Invalid regular expression: invalid \k<> named backreference (Safari)

SyntaxError: Invalid regular expression: /\k/u: Invalid named reference (basé sur le moteur V8)
SyntaxError: invalid named reference in regular expression (Firefox)
SyntaxError: Invalid regular expression: invalid escaped character for Unicode pattern (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

Vous utilisez la séquence d'échappement `\k` qui est analysée comme une [rétro-référence nommée](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Named_backreference), mais le `\k` est soit syntaxiquement invalide, soit ne fait pas référence à un groupe capturant nommé dans le motif.

`\k` ne commence une rétro-référence nommée que lorsque le motif contient un [groupe capturant nommé](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Named_capturing_group) ou lorsque le motif est [sensible à l'unicode](/fr/docs/Web/JavaScript/Reference/Global_Objects/RegExp/unicode#mode_sensible_à_lunicode)&nbsp;; sinon, il s'agit d'un [échappement d'identité](/fr/docs/Web/JavaScript/Reference/Regular_expressions#séquences_déchappement) pour le caractère `k`.

## Exemples

### Cas invalides

```js example-bad
/\k<x>/u; // Ne fait pas référence à un groupe capturant nommé
/(?<x>.+)\k<y>/u; // Ne fait pas référence à un groupe capturant nommé existant
/(?<x>.+)\k{x}/u; // Syntaxe invalide
```

### Cas valides

```js example-good
/(?<x>.+)\k<x>/u; // Fait référence à un groupe capturant nommé existant
```

## Voir aussi

- [Les expressions rationnelles](/fr/docs/Web/JavaScript/Reference/Regular_expressions)
- [Rétro-référence nommée&nbsp;: `\k<name>`](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Named_backreference)
- [Groupe capturant nommé&nbsp;: `(?<name>...)`](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Named_capturing_group)
