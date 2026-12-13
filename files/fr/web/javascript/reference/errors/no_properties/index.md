---
title: "TypeError: null/undefined has no properties"
slug: Web/JavaScript/Reference/Errors/No_properties
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;null (or undefined) has no properties&nbsp;» se produit lorsque vous tentez d'accéder aux propriétés de {{JSxRef("null")}} et de {{JSxRef("undefined")}}. Ils n'en ont aucune.

## Message

```plain
TypeError: Cannot read properties of undefined (reading 'x') (basé sur le moteur V8)
TypeError: Cannot destructure 'x' as it is undefined. (basé sur le moteur V8)
TypeError: Cannot destructure property 'x' of 'y' as it is undefined. (basé sur le moteur V8)
TypeError: null has no properties (Firefox)
TypeError: undefined has no properties (Firefox)
TypeError: undefined is not an object (evaluating 'undefined.x') (Safari)
TypeError: Right side of assignment cannot be destructured (Safari)
```

## Type d'erreur

{{JSxRef("TypeError")}}.

## Quel est le problème ?

Les valeurs {{JSxRef("null")}} et {{JSxRef("undefined")}} n'ont aucune propriété à laquelle vous pouvez accéder. Par conséquent, vous ne pouvez pas utiliser de [sélecteurs de propriétés](/fr/docs/Web/JavaScript/Reference/Operators/Property_accessors) sur elles, ni les [déstructurer](/fr/docs/Web/JavaScript/Reference/Operators/Destructuring).

## Exemples

### `null` et `undefined` n'ont pas de propriétés

```js example-bad
null.toto;
// TypeError: null has no properties

undefined.truc;
// TypeError: undefined has no properties
```

## Voir aussi

- La valeur {{JSxRef("null")}}
- La valeur {{JSxRef("undefined")}}
