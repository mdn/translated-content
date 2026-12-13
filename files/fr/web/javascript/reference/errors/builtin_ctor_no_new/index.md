---
title: "TypeError: calling a builtin X constructor without new is forbidden"
slug: Web/JavaScript/Reference/Errors/Builtin_ctor_no_new
l10n:
  sourceCommit: 1ddd95504b4507beeda0f08bd772eb167922b86a
---

L'exception JavaScript «&nbsp;calling a builtin X constructor without new is forbidden&nbsp;» se produit lorsque vous essayez d'appeler un constructeur natif sans utiliser le mot-clé {{JSxRef("new")}}. Tous les constructeurs modernes, tels que {{JSxRef("Promise")}} et {{JSxRef("Map")}}, doivent être appelés avec `new`.

## Message

```plain
TypeError: Constructor X requires 'new' (basé sur le moteur V8)
TypeError: Promise constructor cannot be invoked without 'new' (basé sur le moteur V8)
TypeError: calling a builtin X constructor without new is forbidden (Firefox)
TypeError: calling X constructor without new is invalid (Safari)
```

## Type d'erreur

{{JSxRef("TypeError")}}.

## Quel est le problème ?

En JavaScript, _appeler_ une fonction sans `new` et _construire_ une fonction avec `new` sont deux opérations distinctes, et les fonctions peuvent se comporter différemment selon la manière dont elles sont appelées.

À l'exception des constructeurs hérités suivants, tous les constructeurs modernes doivent être appelés avec `new`&nbsp;:

- {{JSxRef("Object/Object", "Object()")}}
- {{JSxRef("Function/Function", "Function()")}} (et ses sous-classes)
- {{JSxRef("Error/Error", "Error()")}} (et ses sous-classes)
- {{JSxRef("RegExp/RegExp", "RegExp()")}}
- {{JSxRef("Array/Array", "Array()")}}

D'autres constructeurs, tels que {{JSxRef("Date/Date", "Date()")}}, et les enveloppes de types primitifs, tels que {{JSxRef("String/String", "String()")}}, {{JSxRef("Number/Number", "Number()")}}, et {{JSxRef("Boolean/Boolean", "Boolean()")}}, peuvent également être appelés avec ou sans `new`, mais les types de retour diffèrent dans les deux cas.

Sur chaque page de constructeur, vous pouvez trouver des informations sur le fait que le constructeur doit être appelé avec `new`.

## Exemples

### Cas invalides

```js example-bad
const m = Map(); // TypeError: calling a builtin Map constructor without new is forbidden
```

### Cas valides

```js example-good
const m = new Map();
```

## Voir aussi

- L'opérateur {{JSxRef("new")}}
