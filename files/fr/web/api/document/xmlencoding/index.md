---
title: "Document : propriété xmlEncoding"
short-title: xmlEncoding
slug: Web/API/Document/xmlEncoding
l10n:
  sourceCommit: ae380dd2b211ab497e064d4074ff81e71cb91a00
---

{{APIRef("DOM")}}

La propriété en lecture seule **`xmlEncoding`** de l'interface {{DOMxRef("Document")}} retourne le codage déterminé par la déclaration XML. Doit être `null` si non définie ou inconnue.

> [!WARNING]
> N'utilisez pas cet attribut&nbsp;; il a été supprimé de la spécification DOM Niveau 4 et n'est plus pris en charge dans Firefox 10.0.

Considérez la déclaration XML suivante&nbsp;:

```xml
<?xml version="1.0" encoding="UTF-16"?>
```

Alors, le résultat est «&nbsp;UTF-16&nbsp;».

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}
