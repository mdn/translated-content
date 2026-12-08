---
title: "TypeError: X.prototype.y called on incompatible type"
slug: Web/JavaScript/Reference/Errors/Called_on_incompatible_type
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;called on incompatible target (or object)&nbsp;» se produit lorsqu'une fonction (d'un objet donné) est appelée avec un `this` qui ne correspond pas au type attendu par la fonction.

## Message

```plain
TypeError: Method Set.prototype.add called on incompatible receiver undefined (basé sur le moteur V8)
TypeError: Bind must be called on a function (basé sur le moteur V8)
TypeError: Illegal invocation (basé sur le moteur V8)
TypeError: Function.prototype.toString requires that 'this' be a Function (basé sur le moteur V8)
TypeError: this is not a Date object. (basé sur le moteur V8)
TypeError: this is not a typed array. (basé sur le moteur V8)
TypeError: Function.prototype.toString called on incompatible object (Firefox)
TypeError: Function.prototype.bind called on incompatible target (Firefox)
TypeError: 'addEventListener' called on an object that does not implement interface EventTarget. (Firefox)
TypeError: Type error (Safari)
TypeError: undefined is not an object (Safari)
```

## Type d'erreur

{{JSxRef("TypeError")}}.

## Quel est le problème ?

Lorsque cette erreur est levée, cela signifie qu'une fonction (d'un objet donné) est appelée avec une valeur `this` qui ne correspond pas au type attendu par la fonction.

Ce problème peut survenir lorsqu'on utilise les méthodes {{JSxRef("Function.prototype.call()")}} ou {{JSxRef("Function.prototype.apply()")}} et qu'on fournit un argument `this` dont le type n'est pas celui attendu.

Ce problème peut également se produire lorsqu'on fournit une fonction (sous la forme d'une propriété d'un objet) comme argument d'une autre fonction. Dans ce cas, l'objet qui stocke la fonction n'est pas capturé comme valeur `this` pour cette fonction lorsqu'elle est appelée par l'autre fonction. Pour contourner ce problème, il faut soit envelopper la fonction de rappel dans une autre fonction, soit utiliser la méthode {{JSxRef("Function.prototype.bind()")}} afin que l'argument `this` soit l'objet attendu.

## Exemples

### Cas invalides

```js example-bad
const maCollection = new Set();
["truc", "machin"].forEach(maCollection.add);
// maCollection.add is a function, but "maCollection" is not captured as this.

function maFonc() {
  console.log(this);
}
["truc", "machin"].forEach(maFonc.bind);
// maFonc.bind is a function, but "maFonc" is not captured as this.
```

### Cas valides

```js example-good
const maCollection = new Set();
["truc", "machin"].forEach(maCollection.add.bind(maCollection));
// Cela fonctionne grâce à la liaison de « maCollection » comme this.

function maFonc() {
  console.log(this);
}
["truc", "machin"].forEach((x) => maFonc.bind(x));
// Cela fonctionne en utilisant la fonction « bind ». Elle crée une nouvelle fonction transmettant l'argument.
```

## Voir aussi

- La méthode {{JSxRef("Function.prototype.call()")}}
- La méthode {{JSxRef("Function.prototype.apply()")}}
- La méthode {{JSxRef("Function.prototype.bind()")}}
