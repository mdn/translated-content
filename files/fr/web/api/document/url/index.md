---
title: "Document : propriété URL"
short-title: URL
slug: Web/API/Document/URL
l10n:
  sourceCommit: b9569fcd65bb09ea7e032ef0938185eccdc2d9c4
---

{{APIRef("DOM")}}

La propriété en lecture seule **`URL`** de l'interface {{DOMxRef("Document")}} retourne l'emplacement du document sous forme de chaîne de caractères.

## Valeur

Une chaîne de caractères contenant l'URL du document.

## Exemples

### HTML

```html
<p id="urlText">
  URL&nbsp;:<br />
  <span id="url">L'URL va ici</span>
</p>
```

### JavaScript

```js
document.getElementById("url").textContent = document.URL;
```

### Résultat

{{EmbedLiveSample("Exemples", "100%", 100)}}

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- La propriété {{DOMxRef("document.documentURI")}} qui retourne la même valeur.
