---
title: "AggregateError: No Promise in Promise.any was resolved"
slug: Web/JavaScript/Reference/Errors/Promise_any_all_rejected
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;No Promise in Promise.any was resolved&nbsp;» se produit lorsque toutes les promesses passées à {{JSxRef("Promise.any()")}} sont rompues. C'est la seule utilisation native de {{JSxRef("AggregateError")}}.

## Message

```plain
AggregateError: All promises were rejected (basé sur le moteur V8)
AggregateError: No Promise in Promise.any was resolved (Firefox)
AggregateError (Safari)
```

## Type d'erreur

{{JSxRef("AggregateError")}}.

## Quel est le problème ?

`Promise.any()` ne rompt que lorsque toutes les promesses passées en argument sont rompues. Vous devez accéder à {{JSxRef("AggregateError/errors", "errors")}} pour obtenir le tableau des raisons de rejet. Consultez [Utiliser les promesses](/fr/docs/Web/JavaScript/Guide/Using_promises#gérer_les_erreurs) pour plus d'informations sur la gestion des promesses rompues de manière asynchrone. Cette erreur est également levée lorsque `Promise.any()` reçoit un itérable vide.

## Exemples

### Itérable vide

```js
Promise.any([]).catch((error) => {
  console.error(error); // AggregateError: No Promise in Promise.any was resolved
});
```

### Gérer toutes les promesses rompues

```js
const promises = [
  fetch("/data-location1"),
  fetch("/data-location1"),
  fetch("/data-location1"),
];

Promise.any(promises)
  .then((value) => console.log(value))
  .catch((error) => {
    // Aucune des requêtes de récupération n'a réussi
    for (const e of error.errors) {
      console.error(e);
    }
  });

// Utilise await
async function fetchFirstSuccessful() {
  try {
    const value = await Promise.any(promises);
    console.log(value);
  } catch (error) {
    for (const e of error.errors) {
      console.error(e);
    }
  }
}
```

## Voir aussi

- L'objet natif {{JSxRef("AggregateError")}}
- La méthode statique {{JSxRef("Promise.any()")}}
