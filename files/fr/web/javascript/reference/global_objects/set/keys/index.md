---
title: "Set : méthode keys()"
short-title: keys()
slug: Web/JavaScript/Reference/Global_Objects/Set/keys
l10n:
  sourceCommit: 544b843570cb08d1474cfc5ec03ffb9f4edc0166
---

La méthode **`keys()`** des instances de {{JSxRef("Set")}} est un alias de la méthode {{JSxRef("Set/values", "values()")}}.

## Syntaxe

```js-nolint
keys()
```

### Paramètres

Aucun.

### Valeur de retour

Un nouvel [objet itérateur itérable](/fr/docs/Web/JavaScript/Reference/Global_Objects/Iterator).

## Exemples

### Utiliser la méthode `keys()`

La méthode `keys()` est strictement équivalente à la méthode {{JSxRef("Set/values", "values()")}}.

```js
const maCollection = new Set();
maCollection.add("toto");
maCollection.add("truc");
maCollection.add("machin");

const iterateurCollection = maCollection.keys();

console.log(iterateurCollection.next().value); // "toto"
console.log(iterateurCollection.next().value); // "truc"
console.log(iterateurCollection.next().value); // "machin"
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- La méthode {{JSxRef("Set.prototype.entries()")}}
- La méthode {{JSxRef("Set.prototype.values()")}}
