---
title: "SyntaxError: cannot use ?? unparenthesized within || and && expressions"
slug: Web/JavaScript/Reference/Errors/Cant_use_nullish_coalescing_unparenthesized
l10n:
  sourceCommit: 848dba3f268442d9c91a08c5c825af77c583789b
---

L'exception JavaScript «&nbsp;cannot use `??` unparenthesized within `||` and `&&` expressions&nbsp;» se produit lorsqu'un [opérateur de coalescence des nuls](/fr/docs/Web/JavaScript/Reference/Operators/Nullish_coalescing) est utilisé avec un [OU logique](/fr/docs/Web/JavaScript/Reference/Operators/Logical_OR) ou un [ET logique](/fr/docs/Web/JavaScript/Reference/Operators/Logical_AND) dans la même expression et sans parenthèses.

## Message

```plain
SyntaxError: Unexpected token '??' (basé sur le moteur V8)
SyntaxError: cannot use `??` unparenthesized within `||` and `&&` expressions (Firefox)
SyntaxError: Unexpected token '??'. Coalescing and logical operators used together in the same expression; parentheses must be used to disambiguate. (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

La [précédence des opérateurs](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence) ressemble à ceci&nbsp;:

```plain
|   >   &&   >   ||   >   =
|   >   ??   >   =
```

Cependant, la précédence _entre_ `??` et `&&`/`||` est intentionnellement indéfinie, car le comportement en court-circuit des opérateurs logiques peut rendre l'évaluation d'une expression contre-intuitive. Ainsi, toutes les combinaisons qui suivent entraînent des erreurs de syntaxe, car le langage ne permet pas de savoir quelle opération a la priorité&nbsp;:

```js-nolint example-bad
a ?? b || c;
a || b ?? c;
a ?? b && c;
a && b ?? c;
```

À la place, faites en sorte que votre intention soit claire en mettant explicitement des parenthèses autour de l'un ou l'autre côté&nbsp;:

```js example-good
(a ?? b) || c;
a ?? (b && c);
```

## Exemples

Lorsqu'on migre du code historique qui utilise `||` et `&&` afin de se protéger des valeurs `null` ou `undefined`, on peut aboutir à une conversion partielle&nbsp;:

```js-nolint example-bad
function getId(user, fallback) {
  // Précédemment : user && user.id || fallback
  return user && user.id ?? fallback; // SyntaxError: cannot use `??` unparenthesized within `||` and `&&` expressions
}
```

À la place, privilégiez l'utilisation de parenthèses autour des opérandes de `&&`&nbsp;:

```js
function getId(user, fallback) {
  return (user && user.id) ?? fallback;
}
```

Encore mieux, envisagez d'utiliser le [chaînage optionnel](/fr/docs/Web/JavaScript/Reference/Operators/Optional_chaining) à la place de `&&`&nbsp;:

```js example-good
function getId(user, fallback) {
  return user?.id ?? fallback;
}
```

## Voir aussi

- [Le problème de la précédence de l'opérateur de coalescence des nuls <sup>(angl.)</sup>](https://github.com/tc39/proposal-nullish-coalescing/issues/15) dans la proposition TC39 sur la coalescence des nuls
- [L'opérateur de coalescence des nuls (`??`)](/fr/docs/Web/JavaScript/Reference/Operators/Nullish_coalescing)
- [La précédence des opérateurs](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence)
