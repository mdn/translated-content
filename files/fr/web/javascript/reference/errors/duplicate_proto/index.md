---
title: "SyntaxError: property name __proto__ appears more than once in object literal"
slug: Web/JavaScript/Reference/Errors/Duplicate_proto
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;property name \_\_proto\_\_ appears more than once in object literal&nbsp;» se produit lorsqu'un [objet littéral](/fr/docs/Web/JavaScript/Reference/Operators/Object_initializer) contient plusieurs occurrences du champ `__proto__`, qui est utilisé pour [définir le prototype de ce nouvel objet](/fr/docs/Web/JavaScript/Reference/Operators/Object_initializer#mutateur_de_prototype).

## Message

```plain
SyntaxError: Duplicate __proto__ fields are not allowed in object literals (basé sur le moteur V8)
SyntaxError: property name __proto__ appears more than once in object literal (Firefox)
SyntaxError: Attempted to redefine __proto__ property. (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

La clé `__proto__`, contrairement aux autres clés de propriété, est une syntaxe spéciale dans un objet littéral. Elle est utilisée pour définir le prototype de l'objet en cours de création et n'est pas autorisée à apparaître plus d'une fois dans un objet littéral. Notez que cette restriction ne s'applique qu'à la syntaxe du mutateur de prototype `__proto__`&nbsp;: si elle a réellement pour effet de créer une propriété appelée `__proto__`, alors elle peut apparaître plusieurs fois. Voir [mutateur de prototype](/fr/docs/Web/JavaScript/Reference/Operators/Object_initializer#mutateur_de_prototype) pour les restrictions de syntaxe exactes.

Il convient de noter que la clé `__proto__` dans les objets littéraux est une syntaxe spéciale et n'est pas obsolète, contrairement à la propriété d'accès [`Object.prototype.__proto__`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Object/proto).

## Exemples

### Cas invalides

```js example-bad
const obj = { __proto__: {}, __proto__: { a: 1 } };
```

### Cas valides

```js example-good
// Définit seulement le prototype une fois
const obj = { __proto__: { a: 1 } };

// Ces syntaxes créent toutes une propriété appelée « __proto__ » et peuvent coexister
// Elles se remplacent mutuellement et la dernière est effectivement utilisée
const __proto__ = null;
const obj2 = {
  ["__proto__"]: {},
  __proto__,
  __proto__() {},
  get __proto__() {
    return 1;
  },
};
```

## Voir aussi

- [L'initialisation d'objet](/fr/docs/Web/JavaScript/Reference/Operators/Object_initializer)
- [L'héritage et la chaîne de prototypes](/fr/docs/Web/JavaScript/Guide/Inheritance_and_the_prototype_chain)
