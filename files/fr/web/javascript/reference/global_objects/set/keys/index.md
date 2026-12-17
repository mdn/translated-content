---
title: "Set : méthode keys()"
short-title: keys()
slug: Web/JavaScript/Reference/Global_Objects/Set/keys
l10n:
  sourceCommit: 544b843570cb08d1474cfc5ec03ffb9f4edc0166
---

La méthode **`keys()`** des instances de {{JSxRef("Set")}} est un alias de la méthode [`values()`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Set/values).

## Syntaxe

```js-nolint
keys()
```

### Paramètres

Aucun.

### Valeur de retour

Un nouvel [objet itérateur itérable](/fr/docs/Web/JavaScript/Reference/Global_Objects/Iterator).

## Exemples

### Utiliser keys()

La méthode `keys()` est strictement équivalente à la méthode {{JSxRef("Set/values", "values()")}}.

```js
const monSet = new Set();
monSet.add("toto");
monSet.add("truc");
monSet.add("machin");

const setIter = monSet.keys();

console.log(setIter.next().value); // "toto"
console.log(setIter.next().value); // "truc"
console.log(setIter.next().value); // "machin"
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- {{JSxRef("Set.prototype.entries()")}}
- {{JSxRef("Set.prototype.values()")}}
