---
title: "SyntaxError: duplicate capture group name in regular expression"
slug: Web/JavaScript/Reference/Errors/Regex_duplicate_capture_group_name
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;duplicate capture group name in regular expression&nbsp;» se produit lorsqu'un motif d'expression rationnelle contient deux [groupes de capture nommés](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Named_capturing_group) ou plus avec le même nom, et que ces groupes de capture peuvent être appariés en même temps.

## Message

```plain
SyntaxError: Invalid regular expression: /(?<a>)(?<a>)/: Duplicate capture group name (basé sur le moteur V8)
SyntaxError: duplicate capture group name in regular expression (Firefox)
SyntaxError: Invalid regular expression: duplicate group specifier name (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

Tous les [groupes de capture nommés](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Named_capturing_group) dans un motif d'expression rationnelle doivent avoir des noms uniques. Une fonctionnalité plus récente permet aux groupes de capture nommés de partager des noms, tant qu'ils appartiennent à différentes [alternatives de disjonction](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Disjunction) et ne peuvent pas être appariés en même temps (voir la [compatibilité des navigateurs](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Named_capturing_group#compatibilité_des_navigateurs) à ce sujet). Cependant, il s'agit toujours d'une erreur si les groupes de capture nommés portant le même nom peuvent être appariés en même temps, car cela rend d'autres fonctionnalités, telles que les [rétro-références nommées](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Named_backreference), ambiguës.

## Exemples

### Cas invalides

```js example-bad
/(?<name>\w+) (?<name>\w+)/;
```

### Cas valides

```js example-good
/(?<firstName>\w+) (?<lastName>\w+)/;
/(?<year>\d{4})-\d{2}|\d{2}-(?<year>\d{4})/;
```

## Voir aussi

- [Les expressions rationnelles](/fr/docs/Web/JavaScript/Reference/Regular_expressions)
- [Groupe de capture nommé&nbsp;: `(?<name>...)`](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Named_capturing_group)
