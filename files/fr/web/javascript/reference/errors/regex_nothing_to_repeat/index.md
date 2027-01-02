---
title: "SyntaxError: nothing to repeat"
slug: Web/JavaScript/Reference/Errors/Regex_nothing_to_repeat
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;nothing to repeat&nbsp;» ou «&nbsp;invalid quantifier in regular expression&nbsp;» se produit lorsqu'un [quantificateur](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Quantifier) dans une expression rationnelle est appliqué à rien ou appliqué à une [assertion](/fr/docs/Web/JavaScript/Reference/Regular_expressions#assertions).

## Message

```plain
SyntaxError: Invalid regular expression: /\b+/: Nothing to repeat (basé sur le moteur V8)
SyntaxError: Invalid regular expression: /(?=)+/u: Invalid quantifier (basé sur le moteur V8)
SyntaxError: nothing to repeat (Firefox)
SyntaxError: invalid quantifier in regular expression (Firefox)
SyntaxError: Invalid regular expression: nothing to repeat (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

Les [quantificateurs](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Quantifier) sont utilisés pour définir combien de fois un caractère ou un groupe de caractères peut apparaître dans une expression rationnelle. Par exemple, `a{3}` correspond exactement trois fois au caractère `a`. Par conséquent, si l'élément précédant le quantificateur n'est pas quelque chose qui correspond à des caractères, le quantificateur est invalide. Par exemple&nbsp;: les quantificateurs au début d'un [groupe capturant](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Capturing_group), au début d'une [alternative de disjonction](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Disjunction), etc., ne peuvent rien répéter. Les [assertions](/fr/docs/Web/JavaScript/Reference/Regular_expressions#assertions) ne consomment pas de caractères, il n'est donc pas non plus logique de les répéter.

En [mode non sensible à l'unicode](/fr/docs/Web/JavaScript/Reference/Global_Objects/RegExp/unicode#mode_sensible_à_lunicode), il existe une syntaxe obsolète qui permet de quantifier les [assertions anticipées](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Lookahead_assertion). Il s'agit d'une syntaxe obsolète et vous ne devez pas vous y fier.

## Exemples

### Cas invalides

```js example-bad
/\b+/; // \b est une assertion de limite de mot, elle ne consomme pas de caractères
/(*hello*)/;
```

### Cas valides

```js example-good
/b+/; // b est un caractère, il peut être répété
/(\*hello\*)/; // Échappez les astérisques pour les faire correspondre littéralement
```

## Voir aussi

- [Les expressions rationnelles](/fr/docs/Web/JavaScript/Reference/Regular_expressions)
- [Quantificateur&nbsp;: `*`, `+`, `?`, `{n}`, `{n,}`, `{n,m}`](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Quantifier)
