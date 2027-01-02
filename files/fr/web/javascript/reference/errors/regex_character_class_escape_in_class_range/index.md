---
title: "SyntaxError: character class escape cannot be used in class range in regular expression"
slug: Web/JavaScript/Reference/Errors/Regex_character_class_escape_in_class_range
l10n:
  sourceCommit: a055fad7a07ef41ec3c8f90a3f1d2ad65f22826c
---

L'exception JavaScript «&nbsp;character class escape cannot be used in class range in regular expression&nbsp;» se produit lorsqu'un motif d'expression rationnelle [sensible à Unicode](/fr/docs/Web/JavaScript/Reference/Global_Objects/RegExp/unicode#unicode-aware_mode) contient une [classe de caractères](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Character_class) où une limite d'une plage de caractères est une autre classe de caractères, comme une [séquence d'échappement de classe de caractères](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Character_class_escape).

## Message

```plain
SyntaxError: Invalid regular expression: /[\s-1]/u: Invalid character class (basé sur le moteur V8)
SyntaxError: character class escape cannot be used in class range in regular expression (Firefox)
SyntaxError: Invalid regular expression: invalid range in character class for Unicode pattern (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

Une classe de caractères peut définir une plage de caractères en utilisant un trait d'union (`-`) entre deux caractères. Par exemple, `[a-z]` correspond à toute lettre minuscule de `a` à `z`. Les deux limites de la plage doivent représenter des caractères uniques pour que la plage ait un sens. Si l'une des limites représente en réalité plusieurs caractères, une erreur est générée. Dans les [classes de caractères en mode non-`v`](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Character_class#classe_de_caractères_hors_du_mode_v), seules les séquences d'échappement de classe de caractères sont autorisées à l'intérieur des classes de caractères&nbsp;; dans les [classes de caractères en mode `v`](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Character_class#classe_de_caractères_du_mode_v), cela peut également se produire si l'une des limites est une autre classe de caractères `[...]`.

En mode non sensible à Unicode, cette syntaxe fait en sorte que le `-` devienne un caractère littéral au lieu de générer une erreur, mais il s'agit d'une [syntaxe obsolète](/fr/docs/Web/JavaScript/Reference/Deprecated_and_obsolete_features#propriétés_de_regexp) et vous ne devez pas vous y fier.

## Exemples

### Cas invalides

```js example-bad
/[\s-_]/u; // \s est une séquence d'échappement de classe de caractères pour les espaces blancs
/[A-\D]/u; // \D est une séquence d'échappement de classe de caractères pour les non-chiffres
/[\p{L}-\p{N}]/u; // \p{L} est une séquence d'échappement de classe de caractères pour les lettres Unicode
/[[A-z]-_]/v; // En mode unicodeSets, les classes de caractères peuvent être imbriquées
```

### Cas valides

```js example-good
// Placez le trait d'union au début de la classe de caractères,
// afin qu'il corresponde au caractère littéral
/[-\s_]/u;
// Échappez le trait d'union afin qu'il corresponde également au caractère littéral
/[\s\-_]/u;
// Supprimez la barre oblique inverse afin que la limite soit un caractère littéral
/[A-D]/u;
// Supprimez le trait d'union afin que les deux limites représentent deux alternatives
/[\p{L}\p{N}]/u;
// Utilisez -- en mode unicodeSets, ce qui représente la soustraction d'ensembles
/[[A-z]--_]/v;
```

## Voir aussi

- [Les expressions rationnelles](/fr/docs/Web/JavaScript/Reference/Regular_expressions)
- [Classe de caractères&nbsp;: `[...]`, `[^...]`](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Character_class)
