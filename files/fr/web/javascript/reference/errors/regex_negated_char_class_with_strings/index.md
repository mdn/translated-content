---
title: "SyntaxError: negated character class with strings in regular expression"
slug: Web/JavaScript/Reference/Errors/Regex_negated_char_class_with_strings
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;negated character class with strings in regular expression&nbsp;» se produit lorsqu'une [classe de caractères en mode `v`](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Character_class#classe_de_caractères_du_mode_v) est niée et peut correspondre à une chaîne de caractères (plus d'un caractère).

## Message

```plain
SyntaxError: Invalid regular expression: /[^\p{RGI_Emoji_Flag_Sequence}]/v: Negated character class may contain strings (basé sur le moteur V8)
SyntaxError: negated character class with strings in regular expression (Firefox)
SyntaxError: Invalid regular expression: negated class set may contain strings (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

En mode `v`, les classes de caractères peuvent correspondre à plus d'un caractère. Par exemple, `/[\q{abc}]/v` correspond à la séquence `"abc"`, et `/[\p{RGI_Emoji_Flag_Sequence}]/v` correspond à toute séquence de caractères représentant un indicateur emoji. Cependant, les classes de caractères niées `[^...]` ne sont pas autorisées à correspondre à des chaînes de caractères, donc `/[^\p{RGI_Emoji_Flag_Sequence}]/v` est invalide, car il n'est pas clair combien de caractères elle doit correspondre. Pour plus d'informations, voir la référence sur la [classe de caractères en mode `v`](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Character_class#classe_de_caractères_du_mode_v).

## Exemples

### Cas invalides

```js example-bad
/[^\p{RGI_Emoji_Flag_Sequence}]/v;
```

### Cas valides

```js example-good
// Correspond à deux caractères qui ne sont pas une séquence d'indicateur emoji
/(?!\p{RGI_Emoji_Flag_Sequence})../v;
```

## Voir aussi

- [Les expressions rationnelles](/fr/docs/Web/JavaScript/Reference/Regular_expressions)
- [Classe de caractères&nbsp;: `[...]`, `[^...]`](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Character_class)
- [Classe de caractères Unicode échappée&nbsp;: `\p{...}`, `\P{...}`](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Unicode_character_class_escape)
