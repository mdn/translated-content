---
title: "SyntaxError: a declaration in the head of a for-of loop can't have an initializer"
slug: Web/JavaScript/Reference/Errors/Invalid_for-of_initializer
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;a declaration in the head of a for-of loop can't have an initializer&nbsp;» se produit lorsque l'en-tête d'une boucle {{JSxRef("Statements/for...of", "for...of")}} contient une expression d'initialisation, telle que `for (const i = 0 of iterable)`. Ceci n'est pas autorisé dans les boucles for-of.

## Message

```plain
SyntaxError: for-of loop variable declaration may not have an initializer. (basé sur le moteur V8)
SyntaxError: a declaration in the head of a for-of loop can't have an initializer (Firefox)
SyntaxError: Cannot assign to the loop variable inside a for-of loop header. (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

L'en-tête d'une boucle {{JSxRef("Statements/for...of", "for...of")}} contient une expression d'initialisation. C'est-à-dire qu'une variable est déclarée et qu'on lui affecte une valeur `for (const i = 0 of iterable)`. Ceci n'est pas autorisé dans les boucles for-of. Vous pouvez vouloir utiliser une boucle {{JSxRef("for")}} qui permet d'avoir une initialisation.

## Exemples

### Boucles `for-of` invalides

```js-nolint example-bad
const iterable = [10, 20, 30];

for (const valeur = 50 of iterable) {
  console.log(valeur);
}

// SyntaxError: a declaration in the head of a for-of loop can't
// have an initializer
```

### Boucles `for-of` valides

Vous devez retirer l'initialisation (`valeur = 50`) de l'en-tête de la boucle `for-of`. Peut-être voulez-vous faire de 50 une valeur de décalage, dans ce cas vous pouvez l'ajouter au corps de la boucle, par exemple.

```js example-good
const iterable = [10, 20, 30];

for (let valeur of iterable) {
  valeur += 50;
  console.log(valeur);
}
// 60
// 70
// 80
```

## Voir aussi

- L'instruction {{JSxRef("Statements/for...of", "for...of")}}
- L'instruction {{JSxRef("Statements/for...in", "for...in")}}
- L'instruction {{JSxRef("for")}}
