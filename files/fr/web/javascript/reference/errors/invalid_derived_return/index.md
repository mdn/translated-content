---
title: "TypeError: derived class constructor returned invalid value x"
slug: Web/JavaScript/Reference/Errors/Invalid_derived_return
l10n:
  sourceCommit: 1ddd95504b4507beeda0f08bd772eb167922b86a
---

L'exception JavaScript «&nbsp;derived class constructor returned invalid value x&nbsp;» se produit lorsqu'un constructeur de classe dérivée retourne une valeur qui n'est ni un objet ni `undefined`.

## Message

```plain
TypeError: Derived constructors may only return object or undefined (basé sur le moteur V8)
TypeError: derived class constructor returned invalid value 1 (Firefox)
TypeError: Cannot return a non-object type in the constructor of a derived class. (Safari)
```

## Type d'erreur

{{JSxRef("TypeError")}}.

## Quel est le problème ?

En général, un constructeur n'a pas besoin de retourner quoi que ce soit&nbsp;: la valeur de `this` est automatiquement retournée lorsque la classe est construite. Un constructeur peut également retourner un objet, et cet objet remplace `this` en tant que nouvelle instance construite. Cependant, retourner quelque chose qui n'est ni un objet ni `undefined` est généralement une erreur, car cette valeur est ignorée. Dans les classes de base et les constructeurs de fonctions (utilisant la syntaxe `function`), retourner une telle valeur est silencieusement ignoré, tandis que dans les classes dérivées, cela déclenche une erreur.

## Exemples

### Cas invalides

```js example-bad
class Base {
  constructor() {}
}

class Derive extends Base {
  constructor() {
    return 2;
  }
}

new Derive(); // TypeError: derived class constructor returned invalid value 2
```

### Cas valides

```js example-good
class Base {
  constructor() {}
}

class Derive extends Base {
  constructor() {
    return { x: 1 };
  }
}

new Derive(); // { x: 1 }
```

## Voir aussi

- [Les classes](/fr/docs/Web/JavaScript/Reference/Classes)
- Le mot-clé {{JSxRef("Classes/extends", "extends")}}
- L'opérateur {{JSxRef("new")}}
