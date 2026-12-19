
---
title: "Element: Evento transitioncancel"
slug: Web/API/Element/transitioncancel_event
l10n:
  sourceCommit: e1b44d1e4197102da109a563f343cf41ef06ca7c
---

{{APIRef}}

El evento **`transitioncancel`** se activa cuando una [transición CSS](/es/docs/Web/CSS/Guides/Transitions/Using) se cancela.

## Sintaxis

Usa el nombre del evento en {{domxref("EventTarget/addEventListener", "addEventListener()")}}:

```js-nolint
addEventListener("transitioncancel", (event) => { })
```

Alternativamente, asígnalo a la [propiedad de manejador de eventos](/es/docs/Web/API/Document_Object_Model/Events#using_onevent_properties) de la interfaz:

```js-nolint
ontransitioncancel = (event) => { }
```

## Tipo de evento

Un {{domxref("TransitionEvent")}}. Hereda de {{domxref("Event")}}.

{{InheritanceDiagram("TransitionEvent")}}

## Ejemplos

Este código obtiene un elemento que tiene una transición definida y agrega un escuchador al evento `transitioncancel`:

```js
const transition = document.querySelector(".transition");

transition.addEventListener("transitioncancel", () => {
  console.log("Transition canceled");
});
```

Lo mismo, pero usando la propiedad `ontransitioncancel` en lugar de `addEventListener()` (pero ten en cuenta que esto reemplaza otros escuchadores de eventos agregados usando `ontransitioncancel`, si los hay):

```js
const transition = document.querySelector(".transition");

transition.ontransitioncancel = () => {
  console.log("Transition canceled");
};
```

### Ejemplo en vivo

En el siguiente ejemplo, tenemos un elemento {{htmlelement("div")}} simple, con estilo de una transición que incluye un retraso:

```html
<div class="transition"></div>
<div class="message"></div>
```

```css
.transition {
  width: 100px;
  height: 100px;
  background: red;
  transition-property: transform, background;
  transition-duration: 2s;
  transition-delay: 2s;
}

.transition:hover {
  transform: rotate(90deg);
  background: transparent;
}
```

A esto, agregaremos algo de JavaScript para indicar que los eventos [`transitionstart`](/es/docs/Web/API/Element/transitionstart_event), [`transitionrun`](/es/docs/Web/API/Element/transitionrun_event), `transitioncancel` y [`transitionend`](/es/docs/Web/API/Element/transitionend_event) se activan. En este ejemplo, para cancelar la transición, deja de pasar el cursor sobre el cuadro en transición antes de que termine la transición. Para que el evento de fin de transición se active, mantén el cursor sobre la transición hasta que termine.

```js
const message = document.querySelector(".message");
const el = document.querySelector(".transition");

el.addEventListener("transitionrun", () => {
  message.textContent = "transitionrun fired";
});

el.addEventListener("transitionstart", () => {
  message.textContent = "transitionstart fired";
});

el.addEventListener("transitioncancel", () => {
  message.textContent = "transitioncancel fired";
});

el.addEventListener("transitionend", () => {
  message.textContent = "transitionend fired";
});
```

{{ EmbedLiveSample('Ejemplo_en_vivo', '100%', '150px') }}

El evento `transitioncancel` se activa si la transición se cancela en cualquier dirección después de que ocurre el evento `transitionrun` y antes de que se active `transitionend`.

Si no hay retraso ni duración de la transición, si ambos son 0s o ninguno está declarado, no hay transición y no se activa ninguno de los eventos de transición.

Si se activa el evento `transitioncancel`, el evento `transitionend` no se activará.

## Especificaciones

{{Specifications}}

## Compatibilidad con navegadores

{{Compat}}

## Véase también

- La interfaz {{domxref("TransitionEvent")}}
- Propiedades CSS: {{cssxref("transition")}}, {{cssxref("transition-delay")}}, {{cssxref("transition-duration")}}, {{cssxref("transition-property")}}, {{cssxref("transition-timing-function")}}
- Eventos relacionados: {{domxref("Element/transitionrun_event", "transitionrun")}}, {{domxref("Element/transitionstart_event", "transitionstart")}}, {{domxref("Element/transitionend_event", "transitionend")}}
