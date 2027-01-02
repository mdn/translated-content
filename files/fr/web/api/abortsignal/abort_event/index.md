---
title: "AbortSignal : évènement abort"
short-title: abort
slug: Web/API/AbortSignal/abort_event
l10n:
  sourceCommit: 1c322acc575d927494ecff49c04159ba34aec781
---

{{APIRef("DOM")}}{{AvailableInWorkers}}

L'évènement **`abort`** de l'interface {{DOMxRef("AbortSignal")}} est déclenché lorsque la requête associée est annulée, c'est-à-dire avec {{DOMxRef("AbortController.abort()")}}.

## Syntaxe

Utilisez le nom de l'évènement dans {{DOMxRef("EventTarget/addEventListener", "addEventListener()")}}&nbsp;:

```js-nolint
addEventListener("abort", (event) => { })
```

De manière alternative, en l'assignant à la [propriété du gestionnaire d'évènement](/fr/docs/Web/API/Document_Object_Model/Events#utiliser_les_propriétés_onevent) de l'interface&nbsp;:

```js-nolint
onabort = (event) => { }
```

## Type d'évènement

Un {{DOMxRef("Event")}} générique sans propriété supplémentaire.

## Exemples

Dans les extraits suivants, nous créons un nouvel objet `AbortController` et récupérons son {{DOMxRef("AbortSignal")}} (disponible avec la propriété `signal`). Plus loin, nous vérifions si le signal a été annulé à l'aide d'une propriété gestionnaire d'évènement.

Vous pouvez détecter l'évènement `abort` avec la méthode [`addEventListener`](/fr/docs/Web/API/EventTarget/addEventListener)&nbsp;:

```js
const controller = new AbortController();
const signal = controller.signal;

signal.addEventListener("abort", () => {
  console.log("Requête annulée");
});
```

Ou utiliser la propriété gestionnaire d'évènement `onabort` (mais notez que cela remplace les autres écouteurs d'évènements ajoutés à l'aide de `onabort`, le cas échéant)&nbsp;:

```js
const controller = new AbortController();
const signal = controller.signal;

signal.onabort = () => {
  console.log("Requête annulée");
};
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}
