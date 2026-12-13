---
title: "Document : évènement fullscreenerror"
short-title: fullscreenerror
slug: Web/API/Document/fullscreenerror_event
l10n:
  sourceCommit: 1c322acc575d927494ecff49c04159ba34aec781
---

{{APIRef("Fullscreen API")}}

L'évènement **`fullscreenerror`** de l'interface {{DOMxRef("Document")}} est déclenché lorsque le navigateur ne peut pas passer en mode plein écran.

Comme pour l'évènement [`fullscreenchange`](/fr/docs/Web/API/Document/fullscreenchange_event), deux évènements `fullscreenerror` sont déclenchés&nbsp;; le premier est envoyé à l'élément {{DOMxRef("Element")}} qui n'a pas pu changer de mode, et le second est envoyé au {{DOMxRef("Document")}} qui possède cet élément.

Pour certaines raisons pour lesquelles le passage en mode plein écran peut échouer, voir [le guide de l'API Fullscreen](/fr/docs/Web/API/Fullscreen_API/Guide).

Cet évènement n'est pas annulable.

## Syntaxe

Utilisez le nom de l'évènement dans {{domxref("EventTarget/addEventListener", "addEventListener()")}}&nbsp;:

```js-nolint
addEventListener("fullscreenerror", (event) => { })
```

De manière alternative, en l'assignant à la [propriété de gestionnaire d'évènements](/fr/docs/Web/API/Document_Object_Model/Events#utiliser_les_propriétés_onevent) de l'interface&nbsp;:

```js-nolint
onfullscreenerror = (event) => { }
```

## Type d'évènement

Un objet {{DOMxRef("Event")}} générique.

## Exemples

```js
const requeteur = document.querySelector("div");

function gestionnaireErreurs(event) {
  console.error(
    "une erreur s'est produite lors du passage en mode plein écran",
  );
  console.log(event);
}

document.addEventListener("fullscreenerror", gestionnaireErreurs);
// Ou (mais notez que cela remplace les autres gestionnaires d'évènements
// ajoutés en utilisant onfullscreenerror, le cas échéant)
document.onfullscreenerror = gestionnaireErreurs;

requeteur.requestFullscreen();
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- L'évènement {{DOMxRef("Document/fullscreenchange_event", "fullscreenchange")}}
- L'évènement {{DOMxRef("Element/fullscreenerror_event", "fullscreenerror")}} de l'interface {{DOMxRef("Element")}}
- [L'API Fullscreen](/fr/docs/Web/API/Fullscreen_API)
- [Guide de l'API Fullscreen](/fr/docs/Web/API/Fullscreen_API/Guide)
