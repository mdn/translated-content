---
title: Orden canónico
slug: Glossary/Canonical_order
l10n:
  sourceCommit: 85fccefc8066bd49af4ddafc12c77f35265c7e2d
---

En CSS, el **orden canónico** se refiere al orden en el que se deben especificar (o {{Glossary("parse", "analizar")}}) o se van a {{Glossary("serialization", "serializar")}} los distintos valores que componen el valor de una propiedad CSS. Lo define la {{Glossary("syntax", "sintaxis")}} formal de la propiedad y normalmente se refiere al orden en el que se deben especificar los valores de las propiedades individuales como parte de un único valor abreviado.

Por ejemplo, los valores de la propiedad abreviada {{cssxref("background")}} se componen de varias propiedades individuales `background-*`. El orden canónico de estos valores es el siguiente:

1. {{cssxref("background-image")}}
2. {{cssxref("background-position")}}
3. {{cssxref("background-size")}}
4. {{cssxref("background-repeat")}}
5. {{cssxref("background-attachment")}}
6. {{cssxref("background-origin")}}
7. {{cssxref("background-clip")}}
8. {{cssxref("background-color")}}

Además, su sintaxis establece que, si se proporciona un valor para {{cssxref("background-size")}}, este **debe** especificarse **después** del valor de {{cssxref("background-position")}}, separado por una barra. Los demás valores pueden aparecer en cualquier orden.

## Véase también

- [Sintaxis de definición de valores CSS](/es/docs/Web/CSS/Guides/Values_and_units/Value_definition_syntax)
- [¿Qué significa "orden canónico" con respecto a las propiedades CSS?](https://stackoverflow.com/questions/28963536/what-does-canonical-order-mean-with-respect-to-css-properties) en Stack Overflow ofrece un debate adicional útil.
