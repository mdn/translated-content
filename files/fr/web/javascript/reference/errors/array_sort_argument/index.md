---
title: "TypeError: invalid Array.prototype.sort argument"
slug: Web/JavaScript/Reference/Errors/Array_sort_argument
l10n:
  sourceCommit: 15921c8289953d6c035c5ddbe6c26d431bcb489c
---

L'exception JavaScript «&nbsp;invalid Array.prototype.sort argument&nbsp;» se produit lorsque l'argument de {{JSxRef("Array.prototype.sort()")}} (et de ses méthodes associées&nbsp;: {{JSxRef("Array.prototype.toSorted()")}}, {{JSxRef("TypedArray.prototype.sort()")}}, {{JSxRef("TypedArray.prototype.toSorted()")}}) n'est ni {{JSxRef("undefined")}} ni une fonction comparant ses opérandes.

## Message

```plain
TypeError: The comparison function must be either a function or undefined (basé sur le moteur V8)

TypeError: invalid Array.prototype.sort argument (Firefox)
TypeError: non-function passed to Array.prototype.toSorted (Firefox)
TypeError: invalid %TypedArray%.prototype.sort argument (Firefox)

TypeError: Array.prototype.sort requires the comparator argument to be a function or undefined (Safari)
TypeError: Array.prototype.toSorted requires the comparator argument to be a function or undefined (Safari)
TypeError: TypedArray.prototype.sort requires the comparator argument to be a function or undefined (Safari)
TypeError: TypedArray.prototype.toSorted requires the comparator argument to be a function or undefined (Safari)
```

## Type d'erreur

{{JSxRef("TypeError")}}.

## Quel est le problème ?

L'argument de {{JSxRef("Array.prototype.sort()")}} (et de ses méthodes associées&nbsp;: {{JSxRef("Array.prototype.toSorted()")}}, {{JSxRef("TypedArray.prototype.sort()")}}, {{JSxRef("TypedArray.prototype.toSorted()")}}) doit être soit {{JSxRef("undefined")}} soit une fonction comparant ses opérandes.

## Exemples

### Cas invalides

```js example-bad
[1, 3, 2].sort(5); // TypeError
etudiants.toSorted("name"); // TypeError
```

### Cas valides

```js example-good
[1, 3, 2].sort(); // [1, 2, 3]
[1, 3, 2].sort((a, b) => a - b); // [1, 2, 3]
etudiants.toSorted((a, b) => a.name.localeCompare(b.name));
```

## Voir aussi

- La méthode {{JSxRef("Array.prototype.sort()")}}
- La méthode {{JSxRef("Array.prototype.toSorted()")}}
- La méthode {{JSxRef("TypedArray.prototype.sort()")}}
- La méthode {{JSxRef("TypedArray.prototype.toSorted()")}}
