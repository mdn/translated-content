---
title: Renderizado del lado del cliente (CSR)
slug: Glossary/CSR
l10n:
  sourceCommit: b6de98eb9cd52ce7e37f22a340352f0af4c9d597
---

El **renderizado del lado del cliente** (CSR, por sus siglas en inglés) consiste en generar contenido HTML con JavaScript en el navegador. El CSR se contrapone al {{glossary("SSR", "renderizado del lado del servidor")}}, donde es el servidor quien genera el contenido HTML. Ambas técnicas no son mutuamente excluyentes y pueden usarse juntas en una misma aplicación.

Una aplicación con CSR puro puede devolver el siguiente contenido HTML:

```html
<!doctype html>
<html lang="es">
  <head>
    <title>Mi aplicación</title>
    <script src="bundle.js"></script>
  </head>
  <body>
    <div id="root"></div>
    <noscript>
      <p>Esta aplicación necesita JavaScript para funcionar.</p>
    </noscript>
  </body>
</html>
```

Posteriormente, el JavaScript de `bundle.js` genera el contenido real de la página mediante la [manipulación del DOM](/es/docs/Web/API/Document_Object_Model).

Entre las ventajas del CSR están:

- Interactividad: ninguna actualización de la página, incluidos los cambios de ruta, requiere volver a cargarla por completo. Así, la aplicación da la sensación de ser más rápida y de responder mejor.
- Rendimiento: el servidor solo tiene que enviar el contenido HTML inicial y los recursos de JavaScript. Las actualizaciones posteriores de la página pueden obtenerse de una API, lo que puede ser más rápido que cargar una página HTML completa y supone menos carga para el servidor.

Tanto el SSR como el CSR tienen sus pros y sus contras en cuanto a rendimiento, y es posible mezclarlos para combinar las ventajas de ambas técnicas. Por ejemplo, el servidor puede generar una estructura básica de la página con marcadores de posición vacíos, y el cliente puede obtener datos adicionales y actualizar la página según sea necesario.

Ten en cuenta que las {{glossary("SPA", "aplicaciones de una sola página")}} no requieren que el sitio utilice CSR. Con frameworks modernos como [React](/es/docs/Learn_web_development/Core/Frameworks_libraries/React_getting_started), [Vue](https://vuejs.org/) y [Svelte](https://svelte.dev/) se pueden crear SPA con capacidad de SSR.

## Véase también

- [Introducción a los frameworks del lado del cliente > renderizado del lado del servidor](/es/docs/Learn_web_development/Core/Frameworks_libraries/Introduction)
- [Renderizado del lado del cliente](https://en.wikipedia.org/wiki/Client-side_rendering) en Wikipedia
- {{glossary("SSR", "Renderizado del lado del servidor")}}
- {{glossary("SSG", "Generador de sitios estáticos")}}
- {{glossary("SPA", "Aplicación de una sola página")}}
