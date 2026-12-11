---
title: "SyntaxError: invalid unicode escape in regular expression"
slug: Web/JavaScript/Reference/Errors/Regex_invalid_unicode_escape
l10n:
  sourceCommit: 977386fc14a76dec21374aef1e0571900b28dab4
---

L'exception JavaScript «&nbsp;invalid unicode escape in regular expression&nbsp;» se produit lorsque les [caractères échappés](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Character_escape) `\c` et `\u` ne sont pas suivies de caractères valides.

## Message

```plain
SyntaxError: Invalid regular expression: /\u{123456}/u: Invalid Unicode escape (basé sur le moteur V8)
SyntaxError: invalid unicode escape in regular expression (Firefox)
SyntaxError: Invalid regular expression: invalid Unicode code point \u{} escape (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

En [mode sensible à l'Unicode](/fr/docs/Web/JavaScript/Reference/Global_Objects/RegExp/unicode#mode_sensible_à_lunicode), la [séquence d'échappement](/fr/docs/Web/JavaScript/Reference/Regular_expressions#séquences_déchappement) `\c` doit être suivie d'une lettre de `A` à `Z` ou de `a` à `z`, et la séquence d'échappement `\u` doit être suivie soit de 4 chiffres hexadécimaux, soit de 1 à 6 chiffres hexadécimaux entre accolades (`{}`). De plus, lors de l'utilisation de la séquence d'échappement `\u{xxx}`, les chiffres doivent représenter un point de code Unicode valide, ce qui signifie que sa valeur ne peut pas dépasser `10FFFF`.

## Exemples

### Cas invalides

```js example-bad
/\u{123456}/u; // Le point de code Unicode est trop grand
/\u65/u; // Pas assez de chiffres
/\c1/u; // Pas une lettre
```

### Cas valides

```js example-good
/\u0065/u; // Lettre "e" minuscule
/\u{1f600}/u; // Emoji visage souriant
/\cA/u; // U+0001 (Début de l'en-tête)
```

## Voir aussi

- [Les expressions rationnelles](/fr/docs/Web/JavaScript/Reference/Regular_expressions)
- [Caractères échappés&nbsp;: `\n`, `\u{...}`](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Character_escape)
