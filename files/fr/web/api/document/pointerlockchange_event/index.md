---
title: "Document : évènement pointerlockchange"
short-title: pointerlockchange
slug: Web/API/Document/pointerlockchange_event
l10n:
  sourceCommit: 1c322acc575d927494ecff49c04159ba34aec781
---

{{APIRef("Pointer Lock API")}}

L'évènement **`pointerlockchange`** de l'interface {{DOMxRef("Document")}} est déclenché lorsque le pointeur est verrouillé ou déverrouillé.

Le gestionnaire d'évènements peut utiliser {{DOMxRef("Document.pointerLockElement")}} pour déterminer si le pointeur est verrouillé, et si oui, sur quel élément il l'est.

Cet évènement n'est pas annulable et ne se propage pas.

## Syntaxe

Utiliser le nom de l'évènement dans {{DOMxRef("EventTarget/addEventListener", "addEventListener()")}}&nbsp;:

```js-nolint
addEventListener("pointerlockchange", (event) => { })
```

De manière alternative, en l'assignant à la [propriété de gestionnaire d'évènement](/fr/docs/Web/API/Document_Object_Model/Events#utiliser_les_propriétés_onevent) de l'interface&nbsp;:

```js-nolint
onpointerlockchange = (event) => { }
```

## Type d'évènement

Un objet {{DOMxRef("Event")}} générique.

## Exemples

Utilisation de `addEventListener()`&nbsp;:

```js
document.addEventListener("pointerlockchange", (event) => {
  if (document.pointerLockElement)
    console.log(
      "Le pointeur est verrouillé sur :",
      document.pointerLockElement,
    );
  else {
    console.log("Le pointeur n'est pas verrouillé");
  }
});
```

Utilisation de la propriété de gestionnaire d'évènement `onpointerlockchange` (mais notez que cela remplace les autres écouteurs d'évènements ajoutés en utilisant `onpointerlockchange`, le cas échéant)&nbsp;:

```js
document.onpointerlockchange = (event) => {
  if (document.pointerLockElement)
    console.log(
      "Le pointeur est verrouillé sur :",
      document.pointerLockElement,
    );
  else {
    console.log("Le pointeur n'est pas verrouillé");
  }
};
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [Utiliser l'API Pointer Lock](/fr/docs/Web/API/Pointer_Lock_API)
