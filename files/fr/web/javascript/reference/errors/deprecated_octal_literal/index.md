---
title: 'SyntaxError: "0"-prefixed octal literals are deprecated'
slug: Web/JavaScript/Reference/Errors/Deprecated_octal_literal
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript en [mode strict](/fr/docs/Web/JavaScript/Reference/Strict_mode) seulement «&nbsp;0-prefixed octal literals are deprecated; use the "0o" prefix instead&nbsp;» se produit lorsque des littéraux octaux obsolètes (`0` suivi de chiffres) sont utilisés.

## Message

```plain
SyntaxError: Octal literals are not allowed in strict mode. (basé sur le moteur V8)
SyntaxError: Decimals with leading zeros are not allowed in strict mode. (basé sur le moteur V8)
SyntaxError: Unexpected number (basé sur le moteur V8)
SyntaxError: "0"-prefixed octal literals are deprecated; use the "0o" prefix instead (Firefox)
SyntaxError: Decimal integer literals with a leading zero are forbidden in strict mode (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}} en [mode strict](/fr/docs/Web/JavaScript/Reference/Strict_mode) seulement.

## Quel est le problème ?

Les littéraux en base octale sont obsolètes. Lorsque vous préfixez un entier décimal par `0`, vous le transformez en littéral octal, ce qui peut être surprenant. La syntaxe standardisée utilise un zéro suivi de la lettre latine «&nbsp;O&nbsp;» en minuscule ou en majuscule (`0o` ou `0O`).

Les zéros initiaux sont toujours interdits, même lorsque le littéral n'est pas une syntaxe octale valide (par exemple lorsque le littéral contient les chiffres `8` ou `9`, ou qu'il a un point décimal). Un littéral numérique ne peut commencer par `0` que si ce 0 est sa place des unités.

## Exemples

### Littéraux octaux préfixés par « 0 »

```js-nolint example-bad
"use strict";

03;

// SyntaxError: "0"-prefixed octal literals are deprecated; use the "0o" prefix instead
```

### Nombres octaux valides

Utilisez un zéro initial suivi de la lettre «&nbsp;o&nbsp;» ou «&nbsp;O&nbsp;»&nbsp;:

```js example-good
0o3;
```

## Voir aussi

- [La grammaire lexicale](/fr/docs/Web/JavaScript/Reference/Lexical_grammar#octaux)
