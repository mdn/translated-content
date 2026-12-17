---
title: 'TypeError: property "x" is non-configurable and can''t be deleted'
slug: Web/JavaScript/Reference/Errors/Cant_delete
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;property is non-configurable and can't be deleted&nbsp;» se produit lorsqu'on tente de supprimer une propriété, mais que cette propriété [n'est pas configurable](/fr/docs/Web/JavaScript/Guide/Data_structures#propriétés).

## Message

```plain
TypeError: Cannot delete property 'x' of #<Object> (basé sur le moteur V8)
TypeError: property "x" is non-configurable and can't be deleted (Firefox)
TypeError: Unable to delete property. (Safari)
```

## Type d'erreur

{{JSxRef("TypeError")}} en mode strict uniquement.

## Quel est le problème ?

Une tentative de suppression d'une propriété est effectuée, mais cette propriété [n'est pas configurable](/fr/docs/Web/JavaScript/Guide/Data_structures#propriétés). L'attribut `configurable` permet de contrôler si la propriété peut être supprimée de l'objet auquel elle est rattachée et si ses attributs (autres que `writable`) peuvent être modifiés.

Cette erreur ne se produit qu'en [mode strict](/fr/docs/Web/JavaScript/Reference/Strict_mode). En mode non strict, l'opération retourne `false`.

## Exemples

### Essayer de supprimer des propriétés qui ne sont pas configurables

Les propriétés qui ne sont pas configurables ne sont pas très fréquentes, mais elles peuvent être créées grâce à {{JSxRef("Object.defineProperty()")}} ou {{JSxRef("Object.freeze()")}}.

```js example-bad
"use strict";
const obj = Object.freeze({ name: "Elsa", score: 157 });
delete obj.score; // TypeError
```

```js example-bad
"use strict";
const obj = {};
Object.defineProperty(obj, "toto", { value: 2, configurable: false });
delete obj.toto; // TypeError
```

```js example-bad
"use strict";
const tableauGele = Object.freeze([0, 1, 2]);
tableauGele.pop(); // TypeError
```

Il existe également quelques propriétés non configurables intégrées à JavaScript. Peut-être avez-vous essayé de supprimer une constante mathématique.

```js example-bad
"use strict";
delete Math.PI; // TypeError
```

## Voir aussi

- L'opérateur {{JSxRef("delete")}}
- La méthode statique {{JSxRef("Object.defineProperty()")}}
- La méthode statique {{JSxRef("Object.freeze()")}}
