---
title: "TypeError: invalid 'instanceof' operand 'x'"
slug: Web/JavaScript/Reference/Errors/invalid_right_hand_side_instanceof_operand
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;invalid 'instanceof' operand&nbsp;» se produit lorsque l'opérande droit de [l'opérateur `instanceof`](/fr/docs/Web/JavaScript/Reference/Operators/instanceof) n'est pas utilisé avec un objet constructeur, c'est-à-dire un objet possédant une propriété `prototype` et qui puisse être appelé.

## Message

```plain
TypeError: Right-hand side of 'instanceof' is not an object (basé sur le moteur V8)
TypeError: invalid 'instanceof' operand "x" (Firefox)
TypeError: Right hand side of instanceof is not an object (Safari)

TypeError: Right-hand side of 'instanceof' is not callable (basé sur le moteur V8)
TypeError: x is not a function (Firefox)
TypeError: x is not a function. (evaluating 'x instanceof y') (Safari)

TypeError: Function has non-object prototype 'undefined' in instanceof check (basé sur le moteur V8)
TypeError: 'prototype' property of x is not an object (Firefox)
TypeError: instanceof called on an object with an invalid prototype property. (Safari)
```

## Type d'erreur

{{JSxRef("TypeError")}}.

## Quel est le problème ?

[L'opérateur `instanceof`](/fr/docs/Web/JavaScript/Reference/Operators/instanceof) exige que l'opérande droit soit un objet constructeur, c'est-à-dire un objet possédant une propriété `prototype` et qui puisse être appelé. Il peut également s'agir d'un objet avec une méthode {{JSxRef("Symbol.hasInstance")}}. Cette erreur peut se produire si&nbsp;:

- L'opérande droit n'est pas un objet.
- L'opérande droit n'est pas appelable et ne possède pas de méthode `Symbol.hasInstance`.
- L'opérande droit est appelable, mais sa propriété [`prototype`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Function/prototype) n'est pas un objet. (Par exemple, les [fonctions fléchées](/fr/docs/Web/JavaScript/Reference/Functions/Arrow_functions) n'ont pas de propriété `prototype`.)

## Exemples

### `instanceof` et `typeof`

```js example-bad
"test" instanceof ""; // TypeError: invalid 'instanceof' operand ""
42 instanceof 0; // TypeError: invalid 'instanceof' operand 0

function Toto() {}
const f = Toto(); // Toto() est appelée et retourne undefined
const x = new Toto();

x instanceof f; // TypeError: invalid 'instanceof' operand f
x instanceof x; // TypeError: x is not a function
```

Pour corriger ces erreurs, il faut soit remplacer [l'opérateur `instanceof`](/fr/docs/Web/JavaScript/Reference/Operators/instanceof) par [l'opérateur `typeof`](/fr/docs/Web/JavaScript/Reference/Operators/typeof), soit s'assurer que l'opérande droit est le nom de la fonction, et non le résultat de son évaluation.

```js example-good
typeof "test" === "string"; // true
typeof 42 === "number"; // true

function Toto() {}
const f = Toto; // N'est pas appelée Toto.
const x = new Toto();

x instanceof f; // true
x instanceof Toto; // true
```

## Voir aussi

- L'opérateur {{JSxRef("instanceof")}}
- L'opérateur {{JSxRef("typeof")}}
