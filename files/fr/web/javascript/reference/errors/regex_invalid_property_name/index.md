---
title: "SyntaxError: invalid property name in regular expression"
slug: Web/JavaScript/Reference/Errors/Regex_invalid_property_name
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;invalid property name in regular expression&nbsp;» ou «&nbsp;invalid class property name in regular expression&nbsp;» se produit lorsque les séquences d'échappement [Unicode](`\p` et `\P`) ne sont pas suivies d'un nom et/ou d'une valeur de propriété Unicode valide.

## Message

```plain
SyntaxError: Invalid regular expression: /\p{x}/u: Invalid property name (basé sur le moteur V8)
SyntaxError: Invalid regular expression: /[\p{x}]/u: Invalid property name in character class (basé sur le moteur V8)
SyntaxError: invalid property name in regular expression (Firefox)
SyntaxError: invalid class property name in regular expression (Firefox)
SyntaxError: Invalid regular expression: invalid property expression (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

En [mode sensible à l'unicode](/fr/docs/Web/JavaScript/Reference/Global_Objects/RegExp/unicode#mode_sensible_à_lunicode), les séquences d'échappement `\p` et `\P` sont utilisées pour faire correspondre des caractères ou des séquences de caractères en fonction de leurs propriétés Unicode. La séquence d'échappement `\p` correspond aux caractères ayant la propriété Unicode définie, tandis que la séquence d'échappement `\P` correspond aux caractères ne possédant pas la propriété Unicode définie. La syntaxe est&nbsp;:

```regex
\p{proprieteSeule}
\P{proprieteSeule}

\p{propriete=valeur}
\P{propriete=valeur}
```

Si elle n'est pas suivie de `{`, puis d'un nom/valeur de propriété reconnaissable, puis de `}`, cette erreur de syntaxe est levée. Pour plus d'informations sur les propriétés seules et les noms de propriétés autorisés, voir la référence [Classe de caractères Unicode échappés](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Unicode_character_class_escape).

## Exemples

### Cas invalides

```js example-bad
/\p{x}/u; // "x" n'est pas un nom de propriété Unicode valide
/\p{Script=x}/u; // "x" n'est pas une valeur valide pour Script
/\property/u; // "\p" n'est pas suivi de la bonne syntaxe
/\p{RGI_Emoji_Flag_Sequence}/u;
// "RGI_Emoji_Flag_Sequence" est une propriété des chaînes de caractères, donc le indicateur "v" doit être utilisé
/\P{RGI_Emoji_Flag_Sequence}/v; // \P ne correspond pas aux propriétés des chaînes de caractères
```

### Cas valides

```js example-good
/\p{Script=Latin}/u; // "Script=Latin" est une propriété Unicode valide
/\p{Letter}/u; // "Letter" est une valeur valide pour General_Category
/\p{RGI_Emoji_Flag_Sequence}/v; // La propriété des chaînes de caractères ne peut être utilisée qu'en mode "v"
```

## Voir aussi

- [Les expressions rationnelles](/fr/docs/Web/JavaScript/Reference/Regular_expressions)
- [Classe de caractères Unicode échappés&nbsp;: `\p{...}`, `\P{...}`](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Unicode_character_class_escape)
