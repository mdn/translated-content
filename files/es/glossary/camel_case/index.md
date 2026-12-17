---
title: Camel case
slug: Glossary/Camel_case
l10n:
  sourceCommit: 2547f622337d6cbf8c3794776b17ed377d6aad57
---

El **camel case** es una forma de escribir frases sin espacios, en la que la primera letra de cada palabra va en mayúscula, salvo la primera letra de toda la palabra compuesta, que puede ir tanto en mayúscula como en minúscula. El nombre procede del parecido de las mayúsculas con las jorobas del lomo de un camello. A menudo se representa como "camelCase" para recordar al lector su aspecto.

El camel case se usa a menudo como convención para nombrar variables. Las siguientes variables están en camel case: {{domxref("console")}}, {{jsxref("encodeURIComponent")}}, {{jsxref("ArrayBuffer")}} y {{domxref("HTMLElement")}}.

<!-- cSpell:ignore XMLHTTP -->

Ten en cuenta que, si la frase contiene siglas (como `URI` y `HTML`), las prácticas del camel case varían. Hay quien prefiere mantenerlas todas en mayúsculas, como en `encodeURIComponent` más arriba. A veces esto puede generar ambigüedad con varias siglas consecutivas, como en `XMLHTTPRequest`. Otras personas prefieren poner en mayúscula solo la primera letra, como en `XmlHttpRequest`. La variable global real, {{domxref("XMLHttpRequest")}}, usa una mezcla de ambas.

Cuando la primera letra de toda la frase está en mayúscula, se denomina _upper camel case_ o _Pascal case_. En caso contrario, se denomina _lower camel case_.

El camel case es la convención más popular en JavaScript, Java y varios otros lenguajes.

## Véase también

- Términos relacionados del glosario:
  - {{Glossary("Snake case")}}
  - {{Glossary("Kebab case")}}
- [Regla `naming-convention` de typescript-eslint](https://typescript-eslint.io/rules/naming-convention/)
