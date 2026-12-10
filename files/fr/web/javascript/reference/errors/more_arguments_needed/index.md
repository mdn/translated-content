---
title: "TypeError: More arguments needed"
slug: Web/JavaScript/Reference/Errors/More_arguments_needed
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;more arguments needed&nbsp;» se produit lorsqu'il y a une erreur dans la manière dont une fonction est appelée. Il faut fournir plus d'arguments.

## Message

```plain
TypeError: Object prototype may only be an Object or null: undefined (basé sur le moteur V8)
TypeError: Object.create requires at least 1 argument, but only 0 were passed (Firefox)
TypeError: Object.setPrototypeOf requires at least 2 arguments, but only 0 were passed (Firefox)
TypeError: Object.defineProperties requires at least 1 argument, but only 0 were passed (Firefox)
TypeError: Object prototype may only be an Object or null. (Safari)
```

## Type d'erreur

{{JSxRef("TypeError")}}.

## Quel est le problème ?

Il y a une erreur dans la manière dont une fonction est appelée. Il faut fournir plus d'arguments.

## Exemples

### Arguments requis manquants

La méthode {{JSxRef("Object.create()")}} nécessite au moins un argument et la méthode {{JSxRef("Object.setPrototypeOf()")}} nécessite au moins deux arguments&nbsp;:

```js example-bad
const obj = Object.create();
// TypeError: Object.create requires at least 1 argument, but only 0 were passed

const obj2 = Object.setPrototypeOf({});
// TypeError: Object.setPrototypeOf requires at least 2 arguments, but only 1 were passed
```

Vous pouvez corriger cela en définissant {{JSxRef("null")}} comme prototype, par exemple&nbsp;:

```js example-good
const obj = Object.create(null);

const obj2 = Object.setPrototypeOf({}, null);
```

## Voir aussi

- Le guide [des fonctions](/fr/docs/Web/JavaScript/Guide/Functions)
