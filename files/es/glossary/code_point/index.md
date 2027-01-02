---
title: Punto de código
slug: Glossary/Code_point
l10n:
  sourceCommit: 2547f622337d6cbf8c3794776b17ed377d6aad57
---

Un **punto de código** es un número asignado para representar un carácter abstracto en un sistema de representación de texto (como Unicode). En Unicode, un punto de código se expresa con el formato "U+1234", donde "1234" es el número asignado. Por ejemplo, al carácter "A" le corresponde el punto de código U+0041.

Las formas de codificación de caracteres, como {{glossary("UTF-8")}} y {{glossary("UTF-16")}}, determinan cómo se debe codificar un punto de código Unicode como una secuencia de bytes. Un mismo punto de código puede dar lugar a secuencias de bytes distintas según la forma de codificación: por ejemplo, el carácter cirílico "Ф", cuyo punto de código es U+0424, se codifica como `0xd0a4` en UTF-8 y como `0x0424` en UTF-16.

## Véase también

- [El estándar Unicode: puntos de código y caracteres](https://www.unicode.org/versions/Unicode14.0.0/ch02.pdf#G25564)
