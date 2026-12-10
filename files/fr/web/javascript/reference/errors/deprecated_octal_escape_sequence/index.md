---
title: "SyntaxError: octal escape sequences can't be used in untagged template literals or in strict mode code"
slug: Web/JavaScript/Reference/Errors/Deprecated_octal_escape_sequence
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;octal escape sequences can't be used in untagged template literals or in strict mode code&nbsp;» se produit lorsque des séquences d'échappement octales sont utilisées dans des littéraux de chaîne de caractères en [mode strict](/fr/docs/Web/JavaScript/Reference/Strict_mode) ou dans des littéraux de gabarit non étiquetés.

## Message

```plain
SyntaxError: Octal escape sequences are not allowed in strict mode. (basé sur le moteur V8)
SyntaxError: \8 and \9 are not allowed in strict mode. (basé sur le moteur V8)
SyntaxError: Octal escape sequences are not allowed in template strings. (basé sur le moteur V8)
SyntaxError: \8 and \9 are not allowed in template strings. (basé sur le moteur V8)
SyntaxError: octal escape sequences can't be used in untagged template literals or in strict mode code (Firefox)
SyntaxError: the escapes \8 and \9 can't be used in untagged template literals or in strict mode code (Firefox)
SyntaxError: The only valid numeric escape in strict mode is '\0' (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

La [séquence d'échappement de chaîne de caractères](/fr/docs/Web/JavaScript/Reference/Lexical_grammar#séquences_déchappement) de la forme `\` suivie de n'importe quel nombre de chiffres, sauf un seul `0`, est obsolète. Si vous voulez représenter un caractère par sa valeur de point de code, vous devez utiliser la séquence d'échappement `\x` ou `\u` à la place, comme `\x01` ou `\u0001` au lieu de `\1`.

Les [littéraux de gabarit non étiquetés](/fr/docs/Web/JavaScript/Reference/Template_literals) ne sont jamais autorisés à contenir des séquences d'échappement octales, que ce soit en mode strict ou non. Cependant, les littéraux de gabarit _étiquetés_ peuvent contenir n'importe quelle forme de séquence d'échappement, et font en sorte que le tableau de gabarit reçu par la fonction d'étiquette contienne `undefined`.

## Exemples

### Séquences d'échappement octales

```js-nolint example-bad
"use strict";

"\251";

// SyntaxError: octal escape sequences can't be used in untagged template literals or in strict mode code
```

### Nombres octaux valides

Pour les séquences d'échappement octales, vous pouvez utiliser des séquences d'échappement hexadécimales à la place&nbsp;:

```js example-good
"\xA9";
```

Si vous voulez représenter littéralement du texte source sans interpréter aucune séquence d'échappement, utilisez {{JSxRef("String.raw")}}&nbsp;:

```js example-good
String.raw`\251`; // Une chaîne de caractères contenant quatre caractères
```

## Voir aussi

- [La grammaire lexicale](/fr/docs/Web/JavaScript/Reference/Lexical_grammar#séquences_déchappement)
