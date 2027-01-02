---
title: "SyntaxError: invalid class set operation in regular expression"
slug: Web/JavaScript/Reference/Errors/Regex_invalid_class_set_operation
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;invalid class set operation in regular expression&nbsp;» se produit lorsqu'une séquence de double ponctuation apparaît dans une [classe de caractères en mode `v`](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Character_class#classe_de_caractères_du-mode-v) mais qu'elle n'est pas reconnue par la syntaxe.

## Message

```plain
SyntaxError: Invalid regular expression: /[&&]/v: Invalid set operation in character class (basé sur le moteur V8)
SyntaxError: invalid class set operation in regular expression (Firefox)
SyntaxError: Invalid regular expression: invalid operation in class set (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

Il y a trois façons possibles pour que cela se produise&nbsp;:

- Vous essayez d'utiliser `&&` ou `--`, mais la syntaxe est incorrecte. Chacun de ces opérateurs doit relier deux caractères ou ensembles de caractères.
- Vous mélangez des opérateurs au même niveau. Par exemple, `[\w&&[A-z]--_]` est invalide, car il utilise `&&` et `--` au même niveau. Vous devez utiliser des classes de caractères imbriquées pour lever l'ambiguïté, comme `[\w&&[[A-z]--_]]`. Notez que l'opération d'union utilise un opérateur qui n'a pas de texte&nbsp;; par exemple, `[AB&&C]` est invalide, car `A` et `B` sont implicitement reliés par l'opérateur d'union. Vous devez utiliser `[A[B&&C]]` à la place.
- Vous utilisez une séquence de double ponctuation qui n'est pas `&&` ou `--`. Ces séquences sont réservées pour de futures extensions de syntaxe. Elles incluent&nbsp;: `&&`, `!!`, `##`, `$$`, `%%`, `**`, `++`, `,,`, `..`, `::`, `;;`, `<<`, `==`, `>>`, `??`, `@@`, `^^`, ` `` `, `~~`. Cependant, ces séquences n'ont pas beaucoup de sens de toute façon, et peuvent soit être remplacées par un seul caractère, soit provoquer la fusion de deux plages adjacentes.

## Voir aussi

- [Les expressions rationnelles](/fr/docs/Web/JavaScript/Reference/Regular_expressions)
- [Classe de caractères&nbsp;: `[...]`, `[^...]`](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Character_class)
