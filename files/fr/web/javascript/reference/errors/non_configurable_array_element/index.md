---
title: "TypeError: can't delete non-configurable array element"
slug: Web/JavaScript/Reference/Errors/Non_configurable_array_element
l10n:
  sourceCommit: 52efe757952fde32b197b8ae9395f8f2a3bc7a9f
---

L'exception JavaScript «&nbsp;can't delete non-configurable array element&nbsp;» se produit lorsqu'on tente de [raccourcir la longueur](/fr/docs/Web/JavaScript/Reference/Global_Objects/Array/length#tronquer_un_tableau) d'un tableau, mais qu'un des éléments de ce tableau est [n'est pas configurable](/fr/docs/Web/JavaScript/Guide/Data_structures#propriétés).

## Message

```plain
TypeError: Cannot delete property '1' of [object Array] (basé sur le moteur V8)
TypeError: can't delete non-configurable array element (Firefox)
TypeError: Unable to delete property. (Safari)
```

## Type d'erreur

{{JSxRef("TypeError")}}.

## Quel est le problème ?

Il essaie de [raccourcir la longueur](/fr/docs/Web/JavaScript/Reference/Global_Objects/Array/length#tronquer_un_tableau) d'un tableau, mais l'un des éléments de ce tableau [n'est pas configurable](/fr/docs/Web/JavaScript/Guide/Data_structures#propriétés).
Lorsqu'on tronque un tableau, les éléments situés au-delà de la nouvelle longueur sont supprimés. Dans ce cas, c'est cette suppression qui n'a pas pu être effectuée.

L'attribut `configurable` contrôle si la propriété peut être supprimée de l'objet et si ses attributs (autres que `writable`) peuvent être modifiés.

En général, les propriétés d'un objet créé par une [initialisation de tableau](/fr/docs/Web/JavaScript/Reference/Operators/Array_initializer) sont configurables. Cependant, par exemple, lorsqu'on utilise {{JSxRef("Object.defineProperty()")}}, la propriété n'est pas configurable par défaut.

## Exemples

### Propriétés ne pouvant pas être configurées créées par `Object.defineProperty()`

La méthode {{JSxRef("Object.defineProperty()")}} crée par défaut des propriétés qui ne peuvent pas être configurées si vous ne les avez pas définies comme configurables.

```js example-bad
"use strict";
const tableau = [];
Object.defineProperty(tableau, 0, { value: 0 });
Object.defineProperty(tableau, 1, { value: "1" });

tableau.length = 1;
// TypeError: can't delete non-configurable array element
```

Vous devez définir les éléments comme configurables si vous avez l'intention de raccourcir le tableau.

```js example-good
"use strict";
const tableau = [];
Object.defineProperty(tableau, 0, { value: 0, configurable: true });
Object.defineProperty(tableau, 1, { value: "1", configurable: true });

tableau.length = 1;
```

### Tableaux scellés

La fonction {{JSxRef("Object.seal()")}} marque tous les éléments existants comme ne pouvant pas être configurés.

```js example-bad
"use strict";
const tableau = [1, 2, 3];
Object.seal(tableau);

tableau.length = 1;
// TypeError: can't delete non-configurable array element
```

Vous devez soit supprimer l'appel à {{JSxRef("Object.seal()")}}, soit en faire une copie.
Dans le cas d'une copie, raccourcir la copie du tableau ne modifie pas la longueur du tableau original.

```js example-good
"use strict";
const tableau = [1, 2, 3];
Object.seal(tableau);

// Copie le tableau initial pour raccourcir la copie
const copie = Array.from(tableau);
copie.length = 1;
// tableau.length === 3
```

## Voir aussi

- La propriété [\[\[Configurable\]\]](/fr/docs/Web/JavaScript/Guide/Data_structures#propriétés)
- La propriété {{JSxRef("Array/length", "length")}}
- La méthode statique {{JSxRef("Object.defineProperty()")}}
- La méthode statique {{JSxRef("Object.seal()")}}
