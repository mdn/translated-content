---
title: "TypeError: Reduce of empty array with no initial value"
slug: Web/JavaScript/Reference/Errors/Reduce_of_empty_array_with_no_initial_value
l10n:
  sourceCommit: f336c5b6795a562c64fe859aa9ee2becf223ad8a
---

L'exception JavaScript «&nbsp;reduce of empty array with no initial value&nbsp;» se produit lorsqu'une fonction de réduction est utilisée.

## Message

```plain
TypeError: Reduce of empty array with no initial value (basé sur le moteur V8 & Firefox & Safari)
```

## Type d'erreur

{{JSxRef("TypeError")}}.

## Quel est le problème ?

En JavaScript, il existe plusieurs fonctions de réduction&nbsp;:

- {{JSxRef("Array.prototype.reduce()")}}, {{JSxRef("Array.prototype.reduceRight()")}} et
- {{JSxRef("TypedArray.prototype.reduce()")}}, {{JSxRef("TypedArray.prototype.reduceRight()")}}.

Ces fonctions prennent éventuellement une `initialValue` (qui est utilisée comme premier argument du premier appel du `callback`). Cependant, si aucune valeur initiale n'est fournie, le premier élément du tableau ({{JSxRef("Array")}}) ou du tableau typé ({{JSxRef("TypedArray")}}) est utilisé comme valeur initiale. Cette erreur se produit lorsqu'un tableau vide est fourni, car aucune valeur initiale ne peut être retournée dans ce cas.

## Exemples

### Cas invalides

Ce problème apparaît fréquemment lorsqu'il est combiné avec un filtre ({{JSxRef("Array.prototype.filter()")}}, {{JSxRef("TypedArray.prototype.filter()")}}) qui supprime tous les éléments de la liste. Il ne reste donc aucun élément à utiliser comme valeur initiale.

```js example-bad
const entiers = [0, -1, -2, -3, -4, -5];
entiers
  .filter((x) => x > 0) // supprime tous les éléments
  .reduce((x, y) => x + y); // pas d'éléments restants à utiliser comme valeur initiale.
```

De même, le même problème peut se produire s'il y a une faute de frappe dans un sélecteur, ou un nombre inattendu d'éléments dans une liste&nbsp;:

```js example-bad
const noms = document.getElementsByClassName("noms");
const listeNoms = Array.prototype.reduce.call(
  noms,
  (acc, nom) => `${acc}, ${nom}`,
);
```

### Cas valides

Ces problèmes peuvent être résolus de deux manières différentes.

Une façon consiste à fournir réellement une `initialValue` comme élément neutre de l'opérateur, par exemple 0 pour l'addition, 1 pour une multiplication, ou une chaîne de caractères vide pour une concaténation.

```js example-good
const entiers = [0, -1, -2, -3, -4, -5];
entiers
  .filter((x) => x > 0) // supprime tous les éléments
  .reduce((x, y) => x + y, 0); // la valeur initiale est l'élément neutre de l'addition
```

Une autre façon consiste à gérer le cas vide, soit avant d'appeler `reduce`, soit dans la fonction de rappel après avoir ajouté une valeur initiale factice inattendue.

```js example-good
const noms = document.getElementsByClassName("noms");

let listeNoms1 = "";
if (noms.length >= 1) {
  listeNoms1 = Array.prototype.reduce.call(
    noms,
    (acc, nom) => `${acc}, ${nom}`,
  );
}
// listeNoms1 === "" lorsque noms est vide.

const listeNoms2 = Array.prototype.reduce.call(
  noms,
  (acc, nom) => {
    if (acc === "")
      // valeur initiale
      return nom;
    return `${acc}, ${nom}`;
  },
  "",
);
// listeNoms2 === "" lorsque noms est vide.
```

## Voir aussi

- La méthode {{JSxRef("Array.prototype.reduce()")}}
- La méthode {{JSxRef("Array.prototype.reduceRight()")}}
- La méthode {{JSxRef("TypedArray.prototype.reduce()")}}
- La méthode {{JSxRef("TypedArray.prototype.reduceRight()")}}
- L'objet natif {{JSxRef("Array")}}
- L'objet natif {{JSxRef("TypedArray")}}
- La méthode {{JSxRef("Array.prototype.filter()")}}
- La méthode {{JSxRef("TypedArray.prototype.filter()")}}
