---
title: "SyntaxError: \\ at end of pattern"
slug: Web/JavaScript/Reference/Errors/Regex_backslash_at_end_of_pattern
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;\ at end of pattern&nbsp;» se produit lorsqu'un motif d'expression rationnelle se termine par une barre oblique inverse non échappée (`\`). Dans un littéral d'expression rationnelle, la barre oblique inverse fait en sorte que la barre oblique de fermeture `/` soit interprétée comme un caractère littéral, donc cela ne peut apparaître que lors de l'utilisation du constructeur {{JSxRef("RegExp/RegExp", "RegExp()")}}.

## Message

```plain
SyntaxError: Invalid regular expression: /\/: \ at end of pattern (basé sur le moteur V8)
SyntaxError: \ at end of pattern (Firefox)
SyntaxError: Invalid regular expression: \ at end of pattern (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

Une barre oblique inverse ne peut pas apparaître littéralement dans une expression rationnelle. Elle précède soit un autre caractère pour [l'échapper](/fr/docs/Web/JavaScript/Reference/Regular_expressions#séquences_déchappement), soit elle est elle-même échappée par une autre barre oblique inverse. Une barre oblique inverse à la fin d'un motif d'expression rationnelle est invalide, car elle n'échappe rien.

## Exemples

### Double échappement des barres obliques inverses

Cette erreur ne peut se produire que lors de l'utilisation du constructeur `RegExp()`. Considérons le code suivant, qui a pour but de correspondre à un seul caractère de barre oblique inverse&nbsp;:

```js example-bad
const motif = new RegExp("\\");
```

Dans les chaînes de caractères JavaScript, les barres obliques inverses sont également des séquences d'échappement. Par conséquent, les deux barres obliques inverses dans le littéral de chaîne de caractères `"\\"` sont interprétés comme un seul caractère de barre oblique inverse. Le constructeur `RegExp()` ne voit alors qu'un seul caractère de barre oblique inverse dans la source de l'expression rationnelle. Pour corriger cela, vous devez doublement échapper la barre oblique inverse&nbsp;:

```js example-good
const motif = new RegExp("\\\\");
```

Les quatre barres obliques inverses dans le littéral de chaîne de caractères représentent deux barres obliques inverses dans la source de l'expression rationnelle, ce qui devient ensuite une [séquence d'échappement de caractère](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Character_escape) pour un seul caractère de barre oblique inverse littéral.

## Voir aussi

- [Les expressions rationnelles](/fr/docs/Web/JavaScript/Reference/Regular_expressions)
- [Les séquences d'échappement](/fr/docs/Web/JavaScript/Reference/Regular_expressions#séquences_déchappement)
