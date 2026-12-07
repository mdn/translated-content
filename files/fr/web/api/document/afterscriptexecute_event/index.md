---
title: "Document : évènement afterscriptexecute"
short-title: afterscriptexecute
slug: Web/API/Document/afterscriptexecute_event
l10n:
  sourceCommit: 1c322acc575d927494ecff49c04159ba34aec781
---

{{APIRef("DOM")}}{{Non-standard_Header}}

L'évènement `afterscriptexecute` de l'interface {{DOMxRef("Document")}} est déclenché lorsqu'un élément HTML {{HTMLElement("script")}} statique termine l'exécution de son script. Il n'est pas déclenché si l'élément est ajouté dynamiquement, par exemple avec la méthode {{DOMxRef("Node.appendChild()", "appendChild()")}}.

## Syntaxe

Utilisez le nom de l'évènement dans {{DOMxRef("EventTarget/addEventListener", "addEventListener()")}}&nbsp;:

```js-nolint
addEventListener("afterscriptexecute", (event) => { })
```

De manière alternative, assignez à la [propriété du gestionnaire d'évènement](/fr/docs/Web/API/Document_Object_Model/Events#utiliser_les_propriétés_onevent) de l'interface&nbsp;:

```js-nolint
onafterscriptexecute = (event) => { }
```

## Type d'évènement

Un objet {{DOMxRef("Event")}} générique.

## Exemple

```js
function finished(e) {
  logMessage(`Script terminé avec l'ID : ${e.target.id}`);
}

document.addEventListener("afterscriptexecute", finished);
// Ou (mais notez que cela remplace les autres gestionnaires d'évènement
// ajoutés avec onafterscriptexecute, le cas échéant)
document.onafterscriptexecute = finished;
```

[Voir l'exemple en direct <sup>(angl.)</sup>](https://mdn.dev/archives/media/samples/html/currentScript.html)

## Spécification

Ne fait partie d'aucune spécification.

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- L'évènement {{DOMxRef("Document.beforescriptexecute_event", "beforescriptexecute")}} de `Document`
- La propriété {{DOMxRef("Document.currentScript")}}
