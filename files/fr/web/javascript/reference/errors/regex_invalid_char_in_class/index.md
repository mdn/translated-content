---
title: "SyntaxError: invalid character in class in regular expression"
slug: Web/JavaScript/Reference/Errors/Regex_invalid_char_in_class
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;invalid character in class in regular expression&nbsp;» se produit lorsqu'un caractère apparaît dans une [classe de caractères en mode `v`](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Character_class#classe_de_caractères_du_mode_v) mais qu'il n'est pas autorisé à apparaître littéralement.

## Message

```plain
SyntaxError: Invalid regular expression: /[|]/v: Invalid character in character class (basé sur le moteur V8)
SyntaxError: invalid character in class in regular expression (Firefox)
SyntaxError: Invalid regular expression: invalid class set character (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

Normalement, les classes de caractères peuvent contenir presque tous les caractères littéralement. Cependant, le mode `v` a rendu la syntaxe des classes de caractères plus sophistiquée, et afin de laisser de la place pour de futures extensions de syntaxe, certains caractères de syntaxe sont interdits de figurer littéralement dans une classe de caractères. Ils incluent&nbsp;: `(`, `)`, `[`, `]`, `{`, `}`, `/`, `-`, `|`. Si vous voulez correspondre à ces caractères littéraux, échappez-les&nbsp;; par exemple&nbsp;: `/[\|]/v`.

## Exemples

### Cas invalides

```js example-bad
/[(){}]/v;
```

### Cas valides

```js example-good
/[\(\)\\{\\}]/v;
```

## Voir aussi

- [Les expressions rationnelles](/fr/docs/Web/JavaScript/Reference/Regular_expressions)
- [Classe de caractères&nbsp;: `[...]`, `[^...]`](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Character_class)
