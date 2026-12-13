---
title: "Document : évènement beforescriptexecute"
short-title: beforescriptexecute
slug: Web/API/Document/beforescriptexecute_event
l10n:
  sourceCommit: 1c322acc575d927494ecff49c04159ba34aec781
---

{{APIRef("DOM")}}{{Non-standard_Header}}

L'évènement `beforescriptexecute` de l'interface {{DOMxRef("Document")}} se déclenche lorsqu'un élément HTML {{HTMLElement("script")}} statique est sur le point de commencer à s'exécuter. Il ne se déclenche pas si l'élément est ajouté dynamiquement, par exemple avec {{DOMxRef("Node.appendChild()", "appendChild()")}}.

## Syntaxe

Utilisez le nom de l'évènement dans {{DOMxRef("EventTarget/addEventListener", "addEventListener()")}}&nbsp;:

```js-nolint
addEventListener("beforescriptexecute", (event) => { })
```

De manière alternative, en l'assignant à la [propriété du gestionnaire d'évènement](/fr/docs/Web/API/Document_Object_Model/Events#utiliser_les_propriétés_onevent) de l'interface&nbsp;:

```js-nolint
onbeforescriptexecute = (event) => { }
```

## Type d'évènement

Un objet {{DOMxRef("Event")}} générique.

## Exemples

```js
function starting(e) {
  logMessage("Démarrage du script avec l'ID : " + e.target.id);
}

document.addEventListener("beforescriptexecute", starting);
// Ou (mais notez que cela remplace les autres écouteurs d'évènements
// ajoutés à l'aide de onbeforescriptexecute, le cas échéant)
document.onbeforescriptexecute = starting;
```

[Voir l'exemple en direct <sup>(angl.)</sup>](https://mdn.dev/archives/media/samples/html/currentScript.html)

## Spécifications

Ne fait partie d'aucune spécification.

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- L'évènement {{DOMxRef("Document.afterscriptexecute_event", "afterscriptexecute")}} de `Document`
- La propriété {{DOMxRef("Document.currentScript")}}
