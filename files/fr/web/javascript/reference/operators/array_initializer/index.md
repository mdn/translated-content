---
title: Initialisation de tableau (Littéral de tableau)
slug: Web/JavaScript/Reference/Operators/Array_initializer
l10n:
  sourceCommit: 52efe757952fde32b197b8ae9395f8f2a3bc7a9f
---

Une **initialisation de tableau**, parfois également appelée **littéral de tableau**, est une liste délimitée par des virgules de zéro ou plusieurs expressions qui évaluent aux éléments du tableau, entourée de crochets (`[]`). Les tableaux peuvent également être initialisés en utilisant le constructeur {{JSxRef("Array/Array", "Array()")}}.

{{InteractiveExample("Démonstration JavaScript&nbsp;: Initialisation de tableau")}}

```js interactive-example
const array1 = ["toto", 42];
console.log(array1[1]);
// Résultat attendu : 42

const array2 = [...array1, "quelque chose d'autre"];
console.log(array2[2]);
// Résultat attendu : "quelque chose d'autre"
```

## Syntaxe

```js-nolint
[
  "toto",
  42,
  {},
  [],
  () => {},
  /*  emplacement vide */,
  ...spreadElement,
]
```

## Description

Une initialisation de tableau est une expression qui décrit l'initialisation d'un {{JSxRef("Array")}}. Les tableaux JavaScript peuvent contenir des éléments de types arbitraires et mixtes.

Les [virgules finales](/fr/docs/Web/JavaScript/Reference/Trailing_commas) sont autorisées. Cependant, à l'exception de la virgule finale, les autres virgules qui ne sont pas entourées de deux expressions créent des emplacements vides et font que le tableau devient [creux](/fr/docs/Web/JavaScript/Guide/Indexed_collections#tableaux_creux).

## Exemples

### Créer des tableaux

Un tableau vide sans éléments peut être créé de cette manière&nbsp;:

```js
const tableau = [];
```

Ajoutez-y des éléments, délimités par des virgules. Vous pouvez également imbriquer d'autres objets, tableaux ou autres expressions&nbsp;:

```js
const tableau = [
  365 * 24 * 60,
  "minutes",
  365 * 24 * 60 - 600,
  { moments: "si précieux" },
];
```

### Éléments de propagation

Les littéraux de tableau prennent en charge la [syntaxe de propagation](/fr/docs/Web/JavaScript/Reference/Operators/Spread_syntax), qui itère sur une expression et ajoute chaque élément produit au nouveau tableau sans copier l'élément lui-même. Cela peut être utilisé pour créer une {{Glossary("Shallow_copy", "copie superficielle")}} d'une autre collection, ou pour créer des tableaux à partir d'itérables qui ne sont pas des tableaux comme {{JSxRef("Map")}} ou {{JSxRef("Set")}}.

```js
const tableau1 = [3, 1, 4];
const tableau2 = [1, 5, 9];

const tableauClone1 = [...tableau1];
// [3, 1, 4]

const tableauFusionne = [...tableau1, ...tableau2];
// [3, 1, 4, 1, 5, 9]

const unique = [...new Set(tableauFusionne)];
// [3, 1, 4, 5, 9]
```

### Tableaux creux

> [!WARNING]
> Les tableaux creux ont des performances dégradées et un [comportement incohérent](/fr/docs/Web/JavaScript/Reference/Global_Objects/Array#méthodes_de_tableau_et_emplacements_vides). Ils sont presque toujours involontaires. Si vous devez créer des tableaux avec des emplacements vides, ajoutez des commentaires.

```js-nolint
const creux1 = [/* vide */, 1];
const creux2 = [0, /* vide */, 2];
const creux3 = [0, 1, /* vide */, ];

console.log(creux1.length, creux2.length, creux3.length); // 2 3 3
console.log(0 in creux1); // false
console.log(1 in creux2); // false
console.log(2 in creux3); // false
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [Les collections indexées](/fr/docs/Web/JavaScript/Guide/Indexed_collections)
- L'objet natif {{JSxRef("Array")}}
- [La grammaire lexicale](/fr/docs/Web/JavaScript/Reference/Lexical_grammar)
