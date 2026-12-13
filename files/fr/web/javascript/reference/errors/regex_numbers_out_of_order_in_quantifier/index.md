---
title: "SyntaxError: numbers out of order in {} quantifier."
slug: Web/JavaScript/Reference/Errors/Regex_numbers_out_of_order_in_quantifier
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;numbers out of order in {} quantifier&nbsp;» se produit lorsqu'un [quantificateur](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Quantifier) dans une expression rationnelle utilise la syntaxe `{n,m}` mais que `m` est inférieur à `n`.

## Message

```plain
SyntaxError: Invalid regular expression: /1{2,1}/: numbers out of order in {} quantifier (basé sur le moteur V8)
SyntaxError: numbers out of order in {} quantifier. (Firefox)
SyntaxError: Invalid regular expression: numbers out of order in {} quantifier (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

La syntaxe `{n,m}` dans une expression rationnelle est utilisée pour définir que l'élément précédent doit correspondre au moins `n` fois, mais pas plus de `m` fois. Si `m` est inférieur à `n`, le quantificateur n'a pas de sens car, par exemple, un caractère ne peut pas apparaître au moins 2 fois mais pas plus d'une fois. Par conséquent, une erreur est levée.

## Exemples

### Cas invalides

```js example-bad
/1{2,1}/;
```

### Cas valides

```js example-good
/1{1,2}/;
```

## Voir aussi

- [Les expressions rationnelles](/fr/docs/Web/JavaScript/Reference/Regular_expressions)
- [Quantificateur&nbsp;: `*`, `+`, `?`, `{n}`, `{n,}`, `{n,m}`](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Quantifier)
