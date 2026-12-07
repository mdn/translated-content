---
title: "TypeError: can't set prototype of this object"
slug: Web/JavaScript/Reference/Errors/Cant_set_prototype
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;can't set prototype of this object&nbsp;» se produit lorsqu'on tente de définir le prototype d'un objet, mais que le prototype de cet objet est figé, soit parce qu'il s'agit d'un objet prototype intégré immuable, soit parce qu'il [ne peut pas être étendu](/fr/docs/Web/JavaScript/Reference/Global_Objects/Object/isExtensible).

## Message

```plain
TypeError: Immutable prototype object 'Object.prototype' cannot have their prototype set (basé sur le moteur V8)
TypeError: #<Object> is not extensible (basé sur le moteur V8)
TypeError: can't set prototype of this object (Firefox)
TypeError: Cannot set prototype of immutable prototype object (Safari)
TypeError: Attempted to assign to readonly property. (Safari)
```

## Type d'erreur

{{JSxRef("TypeError")}}.

## Quel est le problème ?

Vous utilisez l'une des méthodes qui modifient le prototype — notamment {{JSxRef("Object.setPrototypeOf()")}} — sur un objet dont le prototype est immuable. Certains objets intégrés ont des prototypes immuables, tels que `Object.prototype` et {{DOMxRef("Window")}}, pour des raisons de sécurité. Les objets utilisateur peuvent également empêcher les modifications de prototype en utilisant {{JSxRef("Object.preventExtensions()")}}, {{JSxRef("Object.seal()")}} ou {{JSxRef("Object.freeze()")}}.

## Exemples

### Modifier le prototype d'un objet natif

Quelques objets natifs sélectionnés ont des prototypes immuables. Par exemple, vous ne pouvez pas changer le prototype de `Object.prototype`&nbsp;:

```js example-bad
Object.setPrototypeOf(Object.prototype, {});
```

Cela vous empêche de pouvoir modifier arbitrairement le comportement de tous les objets du système. Le prototype de `Object.prototype` est toujours `null`. Cependant, d'autres objets prototype intégrés, tels que `Function.prototype` et `Array.prototype`, ne sont pas protégés par défaut à cet égard.

### Modifier le prototype d'un objet qui ne peut pas être étendu

Si vous rendez un objet comme ne pouvant pas être étendu, vous ne pouvez pas non plus changer son prototype&nbsp;:

```js example-bad
const obj = {};
Object.preventExtensions(obj);
Object.setPrototypeOf(obj, {});
// TypeError: can't set prototype of this object
```

## Voir aussi

- La méthode statique {{JSxRef("Object.setPrototypeOf()")}}
- La méthode statique {{JSxRef("Object.preventExtensions()")}}
