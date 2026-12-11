---
title: "SyntaxError: raw bracket is not allowed in regular expression with unicode flag"
slug: Web/JavaScript/Reference/Errors/Regex_raw_bracket
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;raw bracket is not allowed in regular expression with unicode flag&nbsp;» se produit lorsqu'un motif d'expression rationnelle [sensible à l'Unicode](/fr/docs/Web/JavaScript/Reference/Global_Objects/RegExp/unicode#mode_sensible_à_lunicode) contient une parenthèse brute (`{`, `}`, `]`) qui ne fait pas partie d'un [quantificateur](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Quantifier) ou d'une [classe de caractères](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Character_class).

## Message

```plain
SyntaxError: Invalid regular expression: /{/u: Lone quantifier brackets (basé sur le moteur V8)
SyntaxError: raw bracket is not allowed in regular expression with unicode flag (Firefox)
SyntaxError: Invalid regular expression: incomplete {} quantifier for Unicode pattern (Safari)
SyntaxError: Invalid regular expression: unmatched ] or } bracket for Unicode pattern (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

En mode non sensible à l'Unicode, `{`, `}` et `]` qui ne font pas partie d'un quantificateur ou d'une classe de caractères sont traités comme des caractères littéraux. Cela peut masquer des erreurs dans votre code et est donc obsolète et interdit en mode sensible à l'Unicode. Vous devez soit vérifier si vous avez une syntaxe invalide, soit [échappez](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Character_escape) les caractères pour les faire correspondre littéralement.

Si `{` apparaît dans un contexte qui accepte un [quantificateur](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Quantifier), il est traité comme le début d'un quantificateur. Si ce qui suit n'est pas un quantificateur valide, une autre erreur de syntaxe, [quantificateur incomplet](/fr/docs/Web/JavaScript/Reference/Errors/Regex_incomplete_quantifier), est levée.

## Exemples

### Cas invalides

```js example-bad
/\{{MDN_Macro}}/u;
/\[sic]/u;
```

### Cas valides

```js example-good
// Tous les { et } doivent être échappés
/\\{\\{MDN_Macro\\}\\}/u;
// Le ] doit être échappé
/\[sic\]/u;
```

## Voir aussi

- [Les expressions rationnelles](/fr/docs/Web/JavaScript/Reference/Regular_expressions)
- [Classe de caractères&nbsp;: `[...]`, `[^...]`](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Character_class)
- [Caractères échappés&nbsp;: `\n`, `\u{...}`](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Character_escape)
- [Quantificateur&nbsp;: `*`, `+`, `?`, `{n}`, `{n,}`, `{n,m}`](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Quantifier)
