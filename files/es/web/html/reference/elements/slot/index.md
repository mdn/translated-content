---
title: "`<slot>`: elemento HTML de slot para componentes web"
short-title: <slot>
slug: Web/HTML/Reference/Elements/slot
l10n:
  sourceCommit: 8dd50fa9cb734907685508144376dbdd28f98be6
---

El elemento [HTML](/es/docs/Web/HTML) **`<slot>`** es un marcador de posición dentro de un [componente web](/es/docs/Web/API/Web_components), y puedes rellenarlo con tu propio marcado al usar el componente.
Así puedes crear árboles DOM independientes y presentarlos juntos.

Los slots pueden contener texto sin formato, otros elementos HTML u otros componentes web.
Un slot también puede tener contenido predeterminado, que se muestra si no se le asigna otro contenido al usar el componente web.

## Atributos

Este elemento incluye los [atributos globales](/es/docs/Web/HTML/Reference/Global_attributes).

- `name`
  - : El nombre del slot.
    Un _slot con nombre_ es un elemento `<slot>` con un atributo `name`, mientras que un _slot sin nombre_ no tiene ese atributo y, de forma predeterminada, su nombre es la cadena vacía.

    Cuando un shadow root usa la [asignación de slots por nombre](/es/docs/Web/HTML/Reference/Elements/template#named), los elementos hijos de nivel superior de su host se renderizan en los slots cuyo nombre coincide con el indicado en el [atributo `slot`](/es/docs/Web/API/Element/slot) de esos elementos.
    Los nombres de los slots deberían ser únicos dentro de cada shadow root: si tienes dos slots con el mismo nombre, todos los elementos con un atributo `slot` que coincida se renderizan en el _primer_ slot.
    Todos los elementos hijos de nivel superior que no tienen un atributo `slot` se renderizan en el primer elemento `<slot>` sin nombre, conocido como _slot predeterminado_.
    El atributo `name` no tiene ningún efecto si el shadow root usa la [asignación manual de slots](/es/docs/Web/HTML/Reference/Elements/template#manual).

    Para más información, consulta [`shadowrootslotassignment`](/es/docs/Web/HTML/Reference/Elements/template#shadowrootslotassignment) en el elemento `<template>` y [`Element.attachShadow()`](/es/docs/Web/API/Element/attachShadow#slotassignment).

## Ejemplos

### Uso básico

Este HTML muestra cómo podrían declararse varios slots con nombre dentro de un elemento {{htmlelement("template")}}.
Ten en cuenta que estos slots solo funcionan como tales cuando la plantilla se usa dentro de un shadow root.

```html
<template id="element-details-template">
  <style>
    details {
      font-family: "Open Sans Light", "Helvetica", "Arial", sans-serif;
    }
    .name {
      font-weight: bold;
      color: #217ac0;
      font-size: 120%;
    }
    h4 {
      margin: 10px 0 -8px 0;
      background: #217ac0;
      color: white;
      padding: 2px 6px;
      border: 1px solid #cee9f9;
      border-radius: 4px;
    }
    .attributes {
      margin-left: 22px;
      font-size: 90%;
    }
    .attributes p {
      margin-left: 16px;
      font-style: italic;
    }
  </style>
  <details>
    <summary>
      <code class="name">
        &lt;<slot name="element-name">FALTA EL NOMBRE</slot>&gt;
      </code>
      <span class="desc"
        ><slot name="description">FALTA LA DESCRIPCIÓN</slot></span
      >
    </summary>
    <div class="attributes">
      <h4>Atributos</h4>
      <slot name="attributes"><p>Ninguno</p></slot>
    </div>
  </details>
  <hr />
</template>
```

> [!NOTE]
> Puedes ver este ejemplo completo en acción en [element-details](https://github.com/mdn/web-components-examples/tree/main/element-details) (míralo [funcionando en vivo](https://mdn.github.io/web-components-examples/element-details/)). Además, encontrarás una explicación en [Usar plantillas y slots](/es/docs/Web/API/Web_components/Using_templates_and_slots).

## Resumen técnico

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">
        <a href="/es/docs/Web/HTML/Guides/Content_categories">Categorías de contenido</a>
      </th>
      <td>
        <a href="/es/docs/Web/HTML/Guides/Content_categories#contenido_de_flujo">Contenido de flujo</a>,
        <a href="/es/docs/Web/HTML/Guides/Content_categories#contenido_de_frase">contenido de frase</a>
      </td>
    </tr>
    <tr>
      <th scope="row">Contenido permitido</th>
      <td>
        <a href="/es/docs/Web/HTML/Guides/Content_categories#modelo_de_contenido_transparente">Transparente</a>
      </td>
    </tr>
    <tr>
      <th scope="row">Eventos</th>
      <td>{{domxref("HTMLSlotElement/slotchange_event", "slotchange")}}</td>
    </tr>
    <tr>
      <th scope="row">Omisión de etiquetas</th>
      <td>Ninguna; tanto la etiqueta de apertura como la de cierre son obligatorias.</td>
    </tr>
    <tr>
      <th scope="row">Elementos padre permitidos</th>
      <td>
        Cualquier elemento que acepte <a href="/es/docs/Web/HTML/Guides/Content_categories#contenido_de_frase">contenido de frase</a>
      </td>
    </tr>
    <tr>
      <th scope="row">Rol ARIA implícito</th>
      <td>
        <a href="https://w3c.github.io/html-aria/#dfn-no-corresponding-role">Sin rol correspondiente</a>
      </td>
    </tr>
    <tr>
      <th scope="row">Roles ARIA permitidos</th>
      <td>No se permite ningún <code>role</code></td>
    </tr>
    <tr>
      <th scope="row">Interfaz DOM</th>
      <td>{{domxref("HTMLSlotElement")}}</td>
    </tr>
  </tbody>
</table>

## Especificaciones

{{Specifications}}

## Compatibilidad con navegadores

{{Compat}}

## Véase también

- Elemento HTML {{HTMLElement("template")}}
- Atributo HTML [`slot`](/es/docs/Web/HTML/Reference/Global_attributes/slot)
- Pseudoelemento CSS {{CSSXref("::slotted")}}
- Pseudoclase CSS {{cssxref(":has-slotted")}}
- Módulo de [alcance en CSS](/es/docs/Web/CSS/Guides/Scoping)
- [Usar plantillas y slots](/es/docs/Web/API/Web_components/Using_templates_and_slots)
