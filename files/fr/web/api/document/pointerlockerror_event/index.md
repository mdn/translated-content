---
title: "Document : évènement pointerlockerror"
short-title: pointerlockerror
slug: Web/API/Document/pointerlockerror_event
l10n:
  sourceCommit: 1c322acc575d927494ecff49c04159ba34aec781
---

{{APIRef("Pointer Lock API")}}

L'évènement **`pointerlockerror`** de l'interface {{DOMxRef("Document")}} est déclenché lorsque le verrouillage du pointeur a échoué (pour des raisons techniques ou parce que la permission a été refusée).

Cet évènement n'est pas annulable et ne se propage pas.

## Syntaxe

Utiliser le nom de l'évènement dans {{DOMxRef("EventTarget/addEventListener", "addEventListener()")}}&nbsp;:

```js-nolint
addEventListener("pointerlockerror", (event) => { })
```

De manière alternative, en l'assignant à la [propriété de gestionnaire d'évènement](/fr/docs/Web/API/Document_Object_Model/Events#utiliser_les_propriétés_onevent) de l'interface&nbsp;:

```js-nolint
onpointerlockerror = (event) => { }
```

## Type d'évènement

Un objet {{DOMxRef("Event")}} générique.

## Exemples

Utilisation de `addEventListener()`&nbsp;:

```js
const para = document.querySelector("p");

document.addEventListener("pointerlockerror", (event) => {
  console.log("Erreur lors du verrouillage du pointeur");
});
```

Utilisation de la propriété de gestionnaire d'évènement `onpointerlockerror` (mais notez que cela remplace les autres écouteurs d'évènements ajoutés en utilisant `onpointerlockerror`, le cas échéant)&nbsp;:

```js
document.onpointerlockerror = (event) => {
  console.log("Erreur lors du verrouillage du pointeur");
};
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [L'API Pointer Lock](/fr/docs/Web/API/Pointer_Lock_API)
