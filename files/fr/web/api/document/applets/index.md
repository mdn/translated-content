---
title: "Document : propriété applets"
short-title: applets
slug: Web/API/Document/applets
l10n:
  sourceCommit: ae380dd2b211ab497e064d4074ff81e71cb91a00
---

{{APIRef("DOM")}}

La propriété en lecture seule **`applets`** de l'interface {{DOMxRef("Document")}} retourne une collection d'éléments ({{DOMxRef("HTMLCollection")}}) vide. Cette propriété est conservée uniquement pour des raisons de compatibilité&nbsp;; dans les anciennes versions des navigateurs, elle retournait une liste des applets présents dans un document.

> [!NOTE]
> Le support de l'élément `<applet>` a été supprimé par tous les navigateurs. Par conséquent, l'appel à `document.applets` retourne toujours une collection vide.

## Valeur

Un objet {{DOMxRef("HTMLCollection")}} vide.

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}
