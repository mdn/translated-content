---
title: Doctype
slug: Glossary/Doctype
l10n:
  sourceCommit: 2547f622337d6cbf8c3794776b17ed377d6aad57
---

En {{Glossary("HTML")}}, el **doctype** es el preámbulo obligatorio `<!doctype html>` que aparece al principio de todos los documentos. Su único propósito es evitar que un {{Glossary("browser", "navegador")}} cambie al llamado ["modo quirks"](/es/docs/Web/HTML/Guides/Quirks_mode_and_standards_mode) al renderizar un documento; es decir, el doctype `<!doctype html>` garantiza que el navegador haga todo lo posible por seguir las especificaciones pertinentes, en lugar de usar un modo de renderizado diferente que es incompatible con algunas especificaciones.

El doctype no distingue entre mayúsculas y minúsculas. La convención en los ejemplos de código de MDN es usar minúsculas, pero también es habitual escribirlo como `<!DOCTYPE html>`.

## Véase también

- [Definición del DOCTYPE en la especificación de HTML](https://html.spec.whatwg.org/multipage/syntax.html#the-doctype)
- [Modo quirks y modo estándar](/es/docs/Web/HTML/Guides/Quirks_mode_and_standards_mode)
- [Document.doctype](/es/docs/Web/API/Document/doctype), un método de JavaScript que devuelve el doctype
