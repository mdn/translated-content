---
title: División de código
slug: Glossary/Code_splitting
l10n:
  sourceCommit: 2547f622337d6cbf8c3794776b17ed377d6aad57
---

La **división de código** (en inglés, code splitting) es la práctica de separar el código del que depende una aplicación web —incluidos el propio y cualquier dependencia de terceros— en distintos paquetes que pueden cargarse de forma independiente.
Esto permite que una aplicación cargue solo el código que realmente necesita en un momento dado y obtenga otros paquetes bajo demanda.
Este enfoque se usa para mejorar el rendimiento de la aplicación, sobre todo en la carga inicial.

La división de código es una funcionalidad que ofrecen empaquetadores como [webpack](https://webpack.js.org/) y [Browserify](https://browserify.org/), capaces de crear varios paquetes que pueden cargarse dinámicamente en tiempo de ejecución.

## Véase también

- [Carga diferida](/es/docs/Web/Performance/Guides/Lazy_loading)
- Términos relacionados del glosario:
  - {{Glossary("HTTP 2", "HTTP/2")}}
  - {{Glossary("Tree shaking")}}
