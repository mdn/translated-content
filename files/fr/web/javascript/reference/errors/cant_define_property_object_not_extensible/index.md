---
title: 'TypeError: can''t define property "x": "obj" is not extensible'
slug: Web/JavaScript/Reference/Errors/Cant_define_property_object_not_extensible
l10n:
  sourceCommit: 5879188d5faa75de461c22298db2400f0965e5a1
---

L'exception JavaScript «&nbsp;can't define property "x": "obj" is not extensible&nbsp;» se produit lorsqu'un objet est marqué comme ne pouvant pas être étendu, de sorte qu'il ne peut jamais avoir de propriétés au-delà de celles qu'il possède au moment où il a été marqué comme ne pouvant pas être étendu. Les objets peuvent être rendus comme ne pouvant pas être étendus en appelant {{JSxRef("Object.preventExtensions()")}}, {{JSxRef("Object.seal()")}} ou {{JSxRef("Object.freeze()")}}.

## Message

```plain
TypeError: Cannot add property x, object is not extensible (basé sur le moteur V8)
TypeError: Cannot define property x, object is not extensible (basé sur le moteur V8)
TypeError: can't define property "x": Object is not extensible (Firefox)
TypeError: Attempting to define property on object that is not extensible. (Safari)
```

## Type d'erreur

{{JSxRef("TypeError")}}.

## Quel est le problème ?

Habituellement, un objet est extensible et de nouvelles propriétés peuvent lui être ajoutées. Cependant, dans ce cas, l'objet n'est pas extensible, de sorte qu'il ne peut jamais avoir de propriétés au-delà de celles qu'il possède au moment où il a été marqué comme ne pouvant pas être étendu. Vous avez pu marquer l'objet comme ne pouvant pas être étendu en appelant {{JSxRef("Object.preventExtensions()")}}, {{JSxRef("Object.seal()")}} ou {{JSxRef("Object.freeze()")}}, ou une bibliothèque que vous utilisez a pu le faire pour vous.

## Exemples

### Ajouter de nouvelles propriétés à des objets qui ne peuvent pas être étendus

En [mode strict](/fr/docs/Web/JavaScript/Reference/Strict_mode), tenter d'ajouter de nouvelles propriétés à un objet non extensible par une affectation déclenche une `TypeError`. En mode non strict, l'ajout de la propriété «&nbsp;x&nbsp;» est ignoré silencieusement.

```js example-bad
"use strict";

const obj = {};
Object.preventExtensions(obj);

obj.x = "toto";
// TypeError: can't define property "x": Object is not extensible
```

Dans les deux [modes strict](/fr/docs/Web/JavaScript/Reference/Strict_mode) et relâché, un appel à {{JSxRef("Object.defineProperty()")}} déclenche une exception lorsqu'on ajoute une nouvelle propriété à un objet ne pouvant pas être étendu.

```js example-bad
const obj = {};
Object.preventExtensions(obj);

Object.defineProperty(obj, "x", { value: "toto" });
// TypeError: can't define property "x": Object is not extensible
```

### Objets créés par d'autres moyens qui ne peuvent pas être étendus

Les méthodes `Object.seal()` et `Object.freeze()` créent également des objets qui ne peuvent pas être étendus — elles ont simplement aussi des restrictions supplémentaires sur la modification des propriétés existantes.

```js example-bad
"use strict";

const obj = { y: "truc" };
Object.seal(obj);
obj.x = "toto";
// TypeError: can't define property "x": Object is not extensible
```

### Corriger l'erreur

Il existe trois façons de corriger cette erreur&nbsp;: vous pouvez supprimer entièrement l'ajout de la propriété si vous n'en avez pas besoin, vous pouvez copier les propriétés existantes dans un nouvel objet extensible, ou vous pouvez ajouter la propriété avant de marquer l'objet comme ne pouvant pas être étendu.

```js example-good
"use strict";

const obj = {};
obj.x = "toto"; // ajouter d'abord la propriété et empêcher seulement ensuite les extensions

Object.preventExtensions(obj);
```

## Voir aussi

- La méthode statique {{JSxRef("Object.preventExtensions()")}}
- La méthode statique {{JSxRef("Object.seal()")}}
- La méthode statique {{JSxRef("Object.freeze()")}}
