---
title: "SyntaxError: invalid identity escape in regular expression"
slug: Web/JavaScript/Reference/Errors/Regex_invalid_identity_escape
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;invalid identity escape in regular expression&nbsp;» se produit lorsqu'un motif d'expression rationnelle [sensible à l'unicode](/fr/docs/Web/JavaScript/Reference/Global_Objects/RegExp/unicode#mode_sensible_à_lunicode) contient une [séquence d'échappement](/fr/docs/Web/JavaScript/Reference/Regular_expressions#séquences_déchappement) qui ne représente pas une séquence d'échappement reconnue.

## Message

```plain
SyntaxError: Invalid regular expression: /\q/u: Invalid escape (basé sur le moteur V8)
SyntaxError: invalid identity escape in regular expression (Firefox)
SyntaxError: Invalid regular expression: invalid escaped character for Unicode pattern (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

En mode non sensible à l'unicode, `\` peut être utilisé pour échapper n'importe quel caractère, y compris ceux sans signification définie. Dans ces cas, le caractère échappé représente lui-même. Par exemple, `\q` correspond au caractère `q`. Cela limite fortement la possibilité d'ajouter de nouvelles séquences d'échappement à l'avenir, donc en mode sensible à l'unicode, seules les séquences d'échappement reconnues sont autorisées. Ne rajoutez pas `\` de manière redondante.

Cette erreur est également levée lorsque [l'échappement de caractère](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Character_escape) `\x` n'est pas suivi de deux chiffres hexadécimaux.

Pour une liste exhaustive des séquences d'échappement disponibles, voir la [référence des expressions rationnelles](/fr/docs/Web/JavaScript/Reference/Regular_expressions#séquences_déchappement). Pour un tableau des caractères pouvant apparaître littéralement échappés ou non échappés dans chaque contexte, voir [caractères littéraux](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Literal_character).

## Exemples

### Cas invalides

```js example-bad
/[\f\v\n\t\ ]/u;
```

### Cas valides

```js example-good
// Il n'est pas nécessaire d'échapper l'espace
/[\f\v\n\t ]/u;
```

## Voir aussi

- [Les expressions rationnelles](/fr/docs/Web/JavaScript/Reference/Regular_expressions)
- [Les séquences d'échappement](/fr/docs/Web/JavaScript/Reference/Regular_expressions#séquences_déchappement)
- [Échappement de caractère&nbsp;: `\n`, `\u{...}`](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Character_escape)
- [Caractère littéral&nbsp;: `a`, `b`](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Literal_character)
