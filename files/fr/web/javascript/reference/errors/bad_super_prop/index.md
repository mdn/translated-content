---
title: "SyntaxError: use of super property/member accesses only valid within methods or eval code within methods"
slug: Web/JavaScript/Reference/Errors/Bad_super_prop
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;use of super property/member accesses only valid within methods or eval code within methods&nbsp;» se produit lorsque la syntaxe {{JSxRef("Operators/super", "super.x")}} ou `super[x]` est utilisée en dehors d'une [méthode](/fr/docs/Web/JavaScript/Reference/Functions/Method_definitions).

## Message

```plain
SyntaxError: 'super' keyword unexpected here (basé sur le moteur V8)
SyntaxError: use of super property accesses only valid within methods or eval code within methods (Firefox)
SyntaxError: super is not valid in this context. (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

Le syntaxe `super.x` est utilisée pour accéder aux propriétés du prototype de l'objet courant. Elle peut être utilisée dans les méthodes des [littéraux d'objet](/fr/docs/Web/JavaScript/Reference/Operators/Object_initializer) et des [classes](/fr/docs/Web/JavaScript/Reference/Classes), les [initialisations de champs](/fr/docs/Web/JavaScript/Reference/Classes/Public_class_fields) et les [blocs d'initialisation statiques](/fr/docs/Web/JavaScript/Reference/Classes/Static_initialization_blocks), mais pas dans d'autres contextes.

## Exemples

### Cas invalides

Vous ne pouvez pas utiliser `super.x` en dehors d'une méthode dans un objet&nbsp;:

```js example-bad
const obj = {
  __proto__: { x: 1 },
  x: super.x, // SyntaxError: use of super property accesses only valid within methods or eval code within methods
};
```

Vous ne pouvez pas utiliser `super.x` dans une fonction, même si cette fonction a l'effet d'être une méthode&nbsp;:

```js example-bad
function getX() {
  return super.x; // SyntaxError: use of super property accesses only valid within methods or eval code within methods
}

const obj = {
  getX,
  getX2: function () {
    return super.x; // SyntaxError: use of super property accesses only valid within methods or eval code within methods
  },
};

class Derive extends Base {
  getX = () => super.x;
}
```

### Cas valides

Vous pouvez utiliser `super.x` dans une méthode&nbsp;:

```js example-good
class Base {
  x = 1;
}

class Derive extends Base {
  getX() {
    return super.x;
  }
}
```

Vous pouvez utiliser `super.x` dans une initialisation de champ&nbsp;:

```js example-good
class Derive extends Base {
  x = super.x;
}
```

Vous pouvez utiliser `super.x` dans les méthodes d'objet aussi&nbsp;:

```js example-good
const obj = {
  __proto__: { x: 1 },
  getX() {
    return super.x;
  },
};
```

## Voir aussi

- [Les classes](/fr/docs/Web/JavaScript/Reference/Classes)
- L'opérateur {{JSxRef("super")}}
