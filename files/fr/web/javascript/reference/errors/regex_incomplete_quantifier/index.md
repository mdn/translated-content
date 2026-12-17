---
title: "SyntaxError: incomplete quantifier in regular expression"
slug: Web/JavaScript/Reference/Errors/Regex_incomplete_quantifier
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;incomplete quantifier in regular expression&nbsp;» se produit lorsqu'un motif d'expression rationnelle contient un `{`, mais qu'il ne commence pas un [quantificateur](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Quantifier) valide.

## Message

```plain
SyntaxError: Invalid regular expression: /1{/u: Incomplete quantifier (basé sur le moteur V8)
SyntaxError: incomplete quantifier in regular expression (Firefox)
SyntaxError: Invalid regular expression: incomplete {} quantifier for Unicode pattern (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

Un caractère `{` dans un motif d'expression rationnelle commence un [quantificateur](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Quantifier). Un quantificateur valide est sous la forme `{n}`, `{n,}` ou `{n,m}`, où `n` et `m` sont des entiers non négatifs et `m` n'est pas inférieur à `n`. Si le caractère `{` ne commence pas un quantificateur valide, une `SyntaxError` se produit.

En mode ignorant l'Unicode, cette syntaxe fait que le `{` devient un caractère littéral au lieu de générer une erreur, mais il s'agit d'une [syntaxe obsolète](/fr/docs/Web/JavaScript/Reference/Deprecated_and_obsolete_features#propriétés_de_regexp) et vous ne devez pas vous y fier.

## Exemples

### Cas invalides

```js example-bad
/1{/u;
/1{a}/u;
/1{}/u;
/1{1,2,3}/u;
/1{1, 2}/u;
```

### Cas valides

```js example-good
/1{1}/u;
/1{1,}/u;
/1{1,2}/u;
```

## Voir aussi

- [Les expressions rationnelles](/fr/docs/Web/JavaScript/Reference/Regular_expressions)
- [Quantificateur&nbsp;: `*`, `+`, `?`, `{n}`, `{n,}`, `{n,m}`](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Quantifier)
