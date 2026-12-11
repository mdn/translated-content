---
title: "SyntaxError: invalid decimal escape in regular expression"
slug: Web/JavaScript/Reference/Errors/Regex_invalid_decimal_escape
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;invalid decimal escape in regular expression&nbsp;» se produit lorsqu'une [séquence d'échappement octale](/fr/docs/Web/JavaScript/Reference/Deprecated_and_obsolete_features#séquences_déchappement) héritée est utilisée dans un motif d'expression rationnelle [sensible à l'Unicode](/fr/docs/Web/JavaScript/Reference/Global_Objects/RegExp/unicode#mode_sensible_à_lunicode).

## Message

```plain
SyntaxError: Invalid regular expression: /\00/u: Invalid decimal escape (basé sur le moteur V8)
SyntaxError: invalid decimal escape in regular expression (Firefox)
SyntaxError: Invalid regular expression: invalid octal escape for Unicode pattern (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

Dans une expression rationnelle, `\0` suivi d'un autre chiffre est une _séquence d'échappement octale héritée_. La même syntaxe est interdite dans les chaînes de caractères de modèles et les littéraux de chaînes de caractères en mode strict. Dans les expressions rationnelles, cette fonctionnalité est désactivée par les modes sensibles à l'Unicode (`u` et `v`). `\0` _non_ suivi d'un autre chiffre est une séquence d'échappement valide qui représente le caractère nul (U+0000).

`\` suivi d'un chiffre non nul est une [rétro-référence](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Backreference), et est invalide en mode sensible à l'Unicode s'il ne fait pas référence à un groupe capturant&nbsp;; voir [séquence d'échappement d'identité invalide](/fr/docs/Web/JavaScript/Reference/Errors/Regex_invalid_identity_escape) pour plus d'informations.

## Exemples

### Cas invalides

```js example-bad
/\00/u;
/\01/u;
```

### Cas valides

```js example-good
// Si vous voulez correspondre à NULL suivi d'un chiffre, utilisez une classe de caractères
/[\0]0/u;
// Si vous voulez correspondre à un caractère par sa valeur, utilisez \x
/\x01/u;
```

## Voir aussi

- [Les expressions rationnelles](/fr/docs/Web/JavaScript/Reference/Regular_expressions)
- [Les séquences d'échappement](/fr/docs/Web/JavaScript/Reference/Regular_expressions#séquences_déchappement)
- [Échappement de caractère&nbsp;: `\n`, `\u{...}`](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Character_escape)
