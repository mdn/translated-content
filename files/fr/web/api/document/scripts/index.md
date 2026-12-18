---
title: "Document : propriété scripts"
short-title: scripts
slug: Web/API/Document/scripts
l10n:
  sourceCommit: ae380dd2b211ab497e064d4074ff81e71cb91a00
---

{{APIRef("DOM")}}

La propriété en lecture seule **`scripts`** de l'interface {{DOMxRef("Document")}} retourne une liste des éléments {{HTMLElement("script")}} dans le document. L'objet retourné est un {{DOMxRef("HTMLCollection")}}.

## Valeur

Un objet {{DOMxRef("HTMLCollection")}}. Vous pouvez l'utiliser comme un tableau pour accéder à tous les éléments de la liste.

## Exemples

Cet exemple détecte la présence d'éléments {{HTMLElement("script")}} dans le document.

```js
let scripts = document.scripts;

if (scripts.length) {
  alert("Cette page contient des scripts !");
}
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}
