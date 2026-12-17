---
title: 'TypeError: can''t redefine non-configurable property "x"'
slug: Web/JavaScript/Reference/Errors/Cant_redefine_property
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;can't redefine non-configurable property&nbsp;» se produit lorsqu'on tente de redéfinir une propriété, mais que cette propriété [n'est pas configurable](/fr/docs/Web/JavaScript/Guide/Data_structures#propriétés).

## Message

```plain
TypeError: Cannot redefine property: "x" (basé sur le moteur V8)
TypeError: can't redefine non-configurable property "x" (Firefox)
TypeError: Attempting to change value of a readonly property. (Safari)
```

## Type d'erreur

{{JSxRef("TypeError")}}.

## Quel est le problème ?

Une tentative de redéfinition d'une propriété est effectuée, mais cette propriété est [non-configurable](/fr/docs/Web/JavaScript/Guide/Data_structures#propriétés). L'attribut `configurable` permet de contrôler si la propriété peut être supprimée de l'objet et si ses attributs (autres que `writable`) peuvent être modifiés. Généralement, les propriétés d'un objet créées avec une [initialisation d'objet](/fr/docs/Web/JavaScript/Reference/Operators/Object_initializer) sont configurables. Cependant, par exemple, lorsqu'on utilise {{JSxRef("Object.defineProperty()")}}, la propriété n'est pas configurable par défaut.

## Exemples

### Propriétés qui ne sont pas configurables créées avec `Object.defineProperty()`

La méthode {{JSxRef("Object.defineProperty()")}} crée des propriétés qui ne sont pas configurables si on n'indique pas le contraire.

```js example-bad
const obj = Object.create({});
Object.defineProperty(obj, "toto", { value: "truc" });

Object.defineProperty(obj, "toto", { value: "machin" });
// TypeError: can't redefine non-configurable property "toto"
```

Vous devez définir la propriété «&nbsp;toto&nbsp;» comme configurable si vous avez l'intention de la redéfinir plus tard dans le code.

```js example-good
const obj = Object.create({});
Object.defineProperty(obj, "toto", { value: "truc", configurable: true });
Object.defineProperty(obj, "toto", { value: "machin", configurable: true });
```

## Voir aussi

- [\[\[Configurable\]\]](/fr/docs/Web/JavaScript/Guide/Data_structures#propriétés)
- La méthode statique {{JSxRef("Object.defineProperty()")}}
