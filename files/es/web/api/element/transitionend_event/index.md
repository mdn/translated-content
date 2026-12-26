---
title: "Element: Evento transitionend"
slug: Web/API/Element/transitionend_event
l10n:
  sourceCommit: e1b44d1e4197102da109a563f343cf41ef06ca7c
---

{{APIRef}}

El evento **`transitionend`** se activa cuando una [transición CSS](/es/docs/Web/CSS/Guides/Transitions/Using) se ha completado. En caso de que una transición se elimine antes de completarse, como si se elimina {{cssxref("transition-property")}} o {{cssxref("display")}} se establece en `none`, entonces el evento no se generará.

El evento `transitionend` se activa en ambas direcciones: cuando termina la transición hacia el estado transicionado y cuando vuelve por completo al estado predeterminado o no transicionado. Si no hay retraso ni duración de la transición, si ambos son 0s o ninguno está declarado, no hay transición y no se activa ninguno de los eventos de transición. Si se activa el evento `transitioncancel`, el evento `transitionend` no se activará.

Este evento no es cancelable.

## Sintaxis

Usa el nombre del evento en {{domxref("EventTarget/addEventListener", "addEventListener()")}}:

```js-nolint
addEventListener("transitionend", (event) => { })
```

Alternativamente, asígnalo a la [propiedad de manejador de eventos](/es/docs/Web/API/Document_Object_Model/Events#using_onevent_properties) de la interfaz:

```js-nolint
ontransitionend = (event) => { }
```

## Tipo de evento

Un {{domxref("TransitionEvent")}}. Hereda de {{domxref("Event")}}.

{{InheritanceDiagram("TransitionEvent")}}

## Ejemplos

Este código obtiene un elemento que tiene una transición definida y agrega un escuchador al evento `transitionend`:

```js
const transition = document.querySelector(".transition");

transition.addEventListener("transitionend", () => {
  console.log("Transition ended");
});
```

Lo mismo, pero usando `ontransitionend` (pero ten en cuenta que esto reemplaza otros escuchadores de eventos agregados usando `ontransitionend`, si los hay):

```js
const transition = document.querySelector(".transition");

transition.ontransitionend = () => {
  console.log("Transition ended");
};
```

### Ejemplo en vivo

En el siguiente ejemplo, tenemos un elemento {{htmlelement("div")}} simple, con estilo de una transición que incluye un retraso:

```html
<div class="transition">Hover over me</div>
<div class="message"></div>
```

```css
.transition {
  width: 100px;
  height: 100px;
  background: red;
  transition-property: transform, background;
  transition-duration: 2s;
  transition-delay: 1s;
}

.transition:hover {
  transform: rotate(90deg);
  background: transparent;
}
```

A esto, agregaremos algo de JavaScript para indicar que los eventos [`transitionstart`](/es/docs/Web/API/Element/transitionstart_event), [`transitionrun`](/es/docs/Web/API/Element/transitionrun_event), [`transitioncancel`](/es/docs/Web/API/Element/transitioncancel_event) y `transitionend` se activan. En este ejemplo, para cancelar la transición, deja de pasar el cursor sobre el cuadro en transición antes de que termine la transición. Para que el evento de fin de transición se active, mantén el cursor sobre la transición hasta que termine.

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

El evento `transitionend` se activa en ambas direcciones: cuando el cuadro termina de girar y la opacidad llega a 0 o 1, dependiendo de la dirección.

Si no hay retraso ni duración de la transición, si ambos son 0s o ninguno está declarado, no hay transición y no se activa ninguno de los eventos de transición.

Si se activa el evento `transitioncancel`, el evento `transitionend` no se activará.

## Especificaciones

{{Specifications}}

## Compatibilidad con navegadores

{{Compat}}

## Véase también

- La interfaz {{domxref("TransitionEvent")}}
- Propiedades CSS: {{cssxref("transition")}}, {{cssxref("transition-delay")}}, {{cssxref("transition-duration")}}, {{cssxref("transition-property")}}, {{cssxref("transition-timing-function")}}
- Eventos relacionados: {{domxref("Element/transitionrun_event", "transitionrun")}}, {{domxref("Element/transitionstart_event", "transitionstart")}}, {{domxref("Element/transitioncancel_event", "transitioncancel")}}
