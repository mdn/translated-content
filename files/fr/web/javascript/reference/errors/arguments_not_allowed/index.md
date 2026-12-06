---
title: "SyntaxError: arguments is not valid in fields"
slug: Web/JavaScript/Reference/Errors/Arguments_not_allowed
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;SyntaxError: arguments is not valid in fields&nbsp;» se produit lorsque l'identifiant [`arguments`](/fr/docs/Web/JavaScript/Reference/Functions/arguments) est lu dans une initialisation de champ de classe ou dans un bloc d'initialisation statique, en dehors d'une [fonction qui n'est pas fléchée](/fr/docs/Web/JavaScript/Reference/Functions/Arrow_functions).

## Message

```plain
SyntaxError: 'arguments' is not allowed in class field initializer or static initialization block (basé sur le moteur V8)
SyntaxError: arguments is not valid in fields (Firefox)
SyntaxError: Unexpected identifier 'arguments'. Cannot reference 'arguments' in class field initializer. (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

Une expression d'initialisation de champ de classe ou un bloc d'initialisation statique de classe n'a pas `arguments` dans sa portée. Tenter d'y accéder est une erreur de syntaxe.

- C'est vrai même si `arguments` est lié dans une portée parente (par exemple lorsque la classe est imbriquée dans une fonction qui n'est pas fléchée).
- Une fonction qui n'est pas fléchée déclarée dans cette portée lie toujours son propre `arguments` et peut le lire normalement.

## Exemples

```js example-bad
function makeOne() {
  class C {
    args = { ...arguments }; // SyntaxError: arguments is not valid in fields
  }
  return new C();
}
```

```js example-bad
let CArgs;
class C {
  static {
    CArgs = arguments; // SyntaxError: arguments is not valid in fields
  }
}
```

```js example-good
class C {
  args = {};
  constructor() {
    this.args = arguments; // Vous pouvez utiliser arguments dans les constructeurs
  }
  myMethod() {
    this.args = arguments; // Vous pouvez également l'utiliser dans les méthodes
  }
}
```

```js example-good
function makeOne() {
  const _arguments = arguments;
  class C {
    args = { ..._arguments }; // Seul l'identifiant est interdit
  }
  return new C();
}
```

## Voir aussi

- [Les classes](/fr/docs/Web/JavaScript/Reference/Classes)
- [Les champs de classe publics](/fr/docs/Web/JavaScript/Reference/Classes/Public_class_fields)
- [Les blocs d'initialisation statiques](/fr/docs/Web/JavaScript/Reference/Classes/Static_initialization_blocks)
