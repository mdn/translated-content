---
title: "SyntaxError: unparenthesized unary expression can't appear on the left-hand side of '**'"
slug: Web/JavaScript/Reference/Errors/Unparenthesized_unary_expr_lhs_exponentiation
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;unparenthesized unary expression can't appear on the left-hand side of '\*\*'&nbsp;» se produit lorsqu'un opérateur unaire (parmi `typeof`, `void`, `delete`, `await`, `!`, `~`, `+`, `-`) est utilisé sur l'opérande gauche de [l'opérateur d'exponentiation](/fr/docs/Web/JavaScript/Reference/Operators/Exponentiation) sans parenthèse.

## Message

```plain
SyntaxError: Unary operator used immediately before exponentiation expression. Parenthesis must be used to disambiguate operator precedence (basé sur le moteur V8)
SyntaxError: unparenthesized unary expression can't appear on the left-hand side of '**' (Firefox)
SyntaxError: Unexpected token '**'. Ambiguous unary expression in the left hand side of the exponentiation expression; parentheses must be used to disambiguate the expression. (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

Cela provient vraisemblablement d'une écriture comme celle-ci&nbsp;:

```js example-bad
-a ** b
```

Qu'il faille l'évaluer comme `(-a) ** b` ou `-(a ** b)` est ambigu. En mathématiques, -x<sup>2</sup> signifie `-(x ** 2)` — et c'est ainsi que de nombreux langages, y compris Python, Haskell et PHP, le gèrent. Mais faire en sorte que l'opérateur unaire moins ait la priorité sur `**` rompt la symétrie avec `a ** -b`, qui s'évalue sans ambiguïté comme `a ** (-b)`. Par conséquent, le langage interdit cette syntaxe et exige que vous mettiez des parenthèses d'un côté ou de l'autre pour résoudre l'ambiguïté.

```js-nolint example-good
(-a) ** b;
-(a ** b);
```

D'autres opérateurs unaires ne peuvent pas être utilisés sur l'opérande gauche non plus.

```js example-bad
await a ** b;
!a ** b;
+a ** b;
~a ** b;
```

## Exemples

Lorsqu'on écrit des expressions mathématiques complexes utilisant l'exponentiation, on peut aboutir à quelque chose comme&nbsp;:

```js example-bad
function taylorSin(x) {
  return (n) => -1 ** n * x ** (2 * n + 1) / factorial(2 * n + 1);
  // SyntaxError: unparenthesized unary expression can't appear on the left-hand side of '**'
}
```

Cependant, le fragment `-1 ** n` est interdit en JavaScript. À la place, il faut utiliser des parenthèses sur l'opérande gauche&nbsp;:

```js example-good
function taylorSin(x) {
  return (n) => ((-1) ** n * x ** (2 * n + 1)) / factorial(2 * n + 1);
}
```

Cela a également l'avantage de rendre le code plus compréhensible et explicite.

## Voir aussi

- [L'exponentiation (`**`)](/fr/docs/Web/JavaScript/Reference/Operators/Exponentiation)
- [La précédence des opérateurs](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence)
- [Discussion originale à propos de la précédence de l'opérateur d'exponentiation <sup>(angl.)</sup>](https://esdiscuss.org/topic/exponentiation-operator-precedence) sur esdiscuss.org
