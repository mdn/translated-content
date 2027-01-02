---
title: "Document : méthode getSelection()"
short-title: getSelection()
slug: Web/API/Document/getSelection
l10n:
  sourceCommit: 3869033353873623537ef2d810c1406a7299b49c
---

{{APIRef("DOM")}}

La méthode **`getSelection()`** de l'interface {{DOMxRef("Document")}} retourne l'objet {{DOMxRef("Selection")}} associé à ce document, représentant la plage de texte sélectionnée par l'utilisateur·ice ou la position actuelle du curseur.

## Syntaxe

```js-nolint
getSelection()
```

### Paramètres

Aucun.

### Valeur de retour

Un objet {{DOMxRef("Selection")}}, ou `null` si le document n'a pas de [contexte de navigation](/fr/docs/Glossary/Browsing_context) (par exemple, s'il s'agit du document d'un cadre intégré ({{HTMLElement("iframe")}}) qui n'est pas attaché à un document).

## Notes d'utilisation

Vous pouvez appeler {{DOMxRef("Window.getSelection()")}}, ce qui est identique à `window.document.getSelection()`.

Actuellement, `getSelection()` ne fonctionne pas sur le contenu des éléments HTML {{HTMLElement("textarea")}} et {{HTMLElement("input")}} dans Firefox.
{{DOMxRef("HTMLInputElement.setSelectionRange()")}} ou les propriétés `selectionStart` et `selectionEnd` peuvent être utilisées pour contourner ce problème.

Notez également la différence entre <i lang="en">selection</i> et <i lang="en">focus</i>. {{DOMxRef("Document.activeElement")}} retourne l'élément qui a la sélection (<i lang="en">focus</i> en anglais).

## Exemples

### Obtenir un objet Selection

```js
const selection = document.getSelection();
const selRange = selection.getRangeAt(0);
// faire quelque chose avec la plage

console.log(selection); // Objet Selection
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [L'API Selection](/fr/docs/Web/API/Selection_API)
- L'interface {{DOMxRef("Selection")}}
- L'interface {{DOMxRef("Range")}}
- La méthode {{DOMxRef("Window.getSelection()")}}
- La méthode {{DOMxRef("HTMLInputElement.setSelectionRange()")}}
