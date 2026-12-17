---
title: "SyntaxError: for-in loop head declarations may not have initializers"
slug: Web/JavaScript/Reference/Errors/Invalid_for-in_initializer
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript en [mode strict](/fr/docs/Web/JavaScript/Reference/Strict_mode) seulement «&nbsp;for-in loop head declarations may not have initializers&nbsp;» se produit lorsque l'en-tête d'une boucle {{JSxRef("Statements/for...in", "for...in")}} contient une expression d'initialisation, telle que `for (var i = 0 in obj)`.
Ceci n'est pas autorisé dans les boucles for-in en mode strict. De plus, les déclarations lexicales avec une initialisation comme `for (const i = 0 in obj)` ne sont pas, non plus, autorisées en dehors du mode strict.

## Message

```plain
SyntaxError: for-in loop variable declaration may not have an initializer. (basé sur le moteur V8)
SyntaxError: for-in loop head declarations may not have initializers (Firefox)
SyntaxError: a lexical declaration in the head of a for-in loop can't have an initializer (Firefox)
SyntaxError: Cannot assign to the loop variable inside a for-in loop header. (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

L'en-tête d'une boucle {{JSxRef("Statements/for...in", "for...in")}} contient une expression d'initialisation.
C'est-à-dire qu'une variable est déclarée et qu'on lui affecte une valeur `for (var i = 0 in obj)`.
En mode non strict, cette déclaration dans l'en-tête est silencieusement ignorée et se comporte comme `for (var i in obj)`.
En [mode strict](/fr/docs/Web/JavaScript/Reference/Strict_mode), cependant, une `SyntaxError` est levée. De plus, les déclarations lexicales avec initialisation comme `for (const i = 0 in obj)` ne sont pas autorisées en dehors du mode strict non plus, et produisent toujours une `SyntaxError`.

## Exemples

Cet exemple lève une `SyntaxError`&nbsp;:

```js-nolint example-bad
const obj = { a: 1, b: 2, c: 3 };

for (const i = 0 in obj) {
  console.log(obj[i]);
}

// SyntaxError: for-in loop head declarations may not have initializers
```

### Boucle `for-in` valide

Vous pouvez retirer l'initialisation (`i = 0`) de l'en-tête de la boucle `for-in`.

```js example-good
const obj = { a: 1, b: 2, c: 3 };

for (const i in obj) {
  console.log(obj[i]);
}
```

### Parcourir un tableau

La boucle `for...in` [ne doit pas être utilisée pour l'itération des tableaux](/fr/docs/Web/JavaScript/Reference/Statements/for...in#utiliser_for...in_et_parcourir_un_tableau).
Vouliez-vous utiliser une boucle {{JSxRef("for")}} au lieu d'une boucle `for-in` pour itérer sur un {{JSxRef("Array")}}&nbsp;? La boucle `for` permet également de définir une initialisation&nbsp;:

```js example-good
const tableau = ["a", "b", "c"];

for (let i = 2; i < tableau.length; i++) {
  console.log(tableau[i]);
}

// "c"
```

## Voir aussi

- L'instruction {{JSxRef("Statements/for...in", "for...in")}}
- L'instruction {{JSxRef("Statements/for...of", "for...of")}}
- L'instruction {{JSxRef("for")}}
