---
title: "SyntaxError: super() is only valid in derived class constructors"
slug: Web/JavaScript/Reference/Errors/Bad_super_call
l10n:
  sourceCommit: 6ae859198e8fd29bfbcd1cb5f87e8b8d15946dee
---

L'exception JavaScript «&nbsp;super() is only valid in derived class constructors&nbsp;» se produit lorsque l'appel {{JSxRef("Operators/super", "super()")}} est utilisé quelque part qui n'est pas le corps d'un [constructeur](/fr/docs/Web/JavaScript/Reference/Classes/constructor) dans une classe avec le mot-clé [`extends`](/fr/docs/Web/JavaScript/Reference/Classes/extends).

## Message

```plain
SyntaxError: 'super' keyword unexpected here (basé sur le moteur V8)
SyntaxError: super() is only valid in derived class constructors (Firefox)
SyntaxError: super is not valid in this context. (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

L'appel `super()` est utilisé pour invoquer le constructeur de la classe de base d'une classe dérivée, afin que la classe de base puisse initialiser l'objet {{JSxRef("this")}}. L'utiliser ailleurs n'a pas de sens.

`super()` peut également être défini dans une fonction fléchée imbriquée dans le constructeur. Cependant, il ne peut pas être défini dans tout autre type de fonction.

## Exemples

### Cas invalides

Vous ne pouvez pas appeler `super()` si la classe n'a pas de `extends`, car il n'y a pas de classe de base à appeler&nbsp;:

```js example-bad
class Base {
  constructor() {
    super();
  }
}
```

Vous ne pouvez pas appeler `super()` dans une méthode de classe, même si cette méthode est appelée depuis le constructeur&nbsp;:

```js example-bad
class Base {}

class Derive extends Base {
  constructor() {
    this.init();
  }

  init() {
    super();
  }
}
```

Vous ne pouvez pas appeler `super()` dans une fonction, même si la fonction est utilisée comme constructeur&nbsp;:

```js example-bad
function Base(x) {
  this.x = x;
}

function Derive() {
  super(1);
}

Object.setPrototypeOf(Derive.prototype, Base.prototype);
Object.setPrototypeOf(Derive, Base);
```

### Cas valides

Vous pouvez appeler `super()` avant d'appeler toute autre méthode dans le constructeur&nbsp;:

```js example-good
class Base {}

class Derive extends Base {
  constructor() {
    super();
    this.init();
  }

  init() {
    // …
  }
}
```

Vous pouvez appeler `super()` dans une fonction fléchée imbriquée dans le constructeur&nbsp;:

```js example-good
class Base {}

class Derive extends Base {
  constructor() {
    const init = () => {
      super();
    };

    init();
  }
}
```

## Voir aussi

- [Les classes](/fr/docs/Web/JavaScript/Reference/Classes)
- L'opérateur {{JSxRef("super")}}
