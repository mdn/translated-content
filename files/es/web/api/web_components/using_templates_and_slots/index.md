---
title: Usar plantillas y slots
slug: Web/API/Web_components/Using_templates_and_slots
l10n:
  sourceCommit: f77236a72e479b61c6b1cb6059c9ae1e90f4c7cd
---

{{DefaultAPISidebar("Web Components")}}

Este artículo explica cómo puedes usar los elementos {{htmlelement("template")}} y {{htmlelement("slot")}} para crear una plantilla flexible con la que luego se pueda rellenar el shadow DOM de un componente web.

## La verdad sobre las plantillas

Cuando tienes que reutilizar las mismas estructuras de marcado repetidamente en una página web, lo lógico es usar algún tipo de plantilla en lugar de repetir la misma estructura una y otra vez.
Esto ya era posible antes, pero ahora resulta mucho más sencillo gracias al elemento HTML {{htmlelement("template")}}.
Ni este elemento ni su contenido se renderizan en el DOM, pero aun así se puede hacer referencia a él mediante JavaScript.

Veamos un ejemplo rápido y sencillo:

```html
<template id="custom-paragraph">
  <p>Mi párrafo</p>
</template>
```

Esto no aparecerá en tu página hasta que obtengas una referencia a él con JavaScript y luego lo añadas al DOM con algo parecido a lo siguiente:

```js
let template = document.getElementById("custom-paragraph");
let templateContent = template.content;
document.body.appendChild(templateContent);
```

Aunque es muy sencillo, ya puedes empezar a ver cómo esto podría resultar útil.

## Usar plantillas con componentes web

Las plantillas son útiles por sí solas, pero funcionan aún mejor con los componentes web.
Definamos un componente web que use nuestra plantilla como contenido de su shadow DOM.
Y lo llamaremos `<my-paragraph>`:

```js
customElements.define(
  "my-paragraph",
  class extends HTMLElement {
    constructor() {
      super();
      let template = document.getElementById("custom-paragraph");
      let templateContent = template.content;

      const shadowRoot = this.attachShadow({ mode: "open" });
      shadowRoot.appendChild(document.importNode(templateContent, true));
    }
  },
);
```

Lo importante aquí es que añadimos al shadow root un clon del contenido de la plantilla, creado mediante el método {{domxref("Document.importNode()")}}.

Y como estamos añadiendo su contenido a un shadow DOM, podemos incluir estilos dentro de la plantilla en un elemento {{htmlelement("style")}}, que después queda encapsulado dentro del elemento personalizado.
Esto no funcionaría si simplemente lo añadiéramos al DOM estándar.

Por ejemplo:

```html
<template id="custom-paragraph">
  <style>
    p {
      color: white;
      background-color: #666666;
      padding: 5px;
    }
  </style>
  <p>Mi párrafo</p>
</template>
```

Ahora podemos usarlo con solo añadirlo a nuestro documento HTML:

```html
<my-paragraph></my-paragraph>
```

## Añadir flexibilidad con slots

Hasta aquí todo bien, pero el elemento no es muy flexible.
Solo podemos mostrar un fragmento de texto en su interior, así que, por ahora, ¡es incluso menos útil que un párrafo normal! Con el elemento {{htmlelement("slot")}} podemos mostrar un texto distinto en cada instancia del elemento de una forma declarativa y elegante.

Los slots se identifican por su atributo `name` y te permiten definir marcadores de posición en tu plantilla que se pueden rellenar con el fragmento de marcado que quieras cuando el elemento se usa en el marcado.

Así que, si queremos añadir un slot a nuestro ejemplo sencillo, podríamos actualizar el elemento de párrafo de nuestra plantilla así:

```html
<p><slot name="my-text">Mi texto predeterminado</slot></p>
```

Si no se define el contenido del slot al incluir el elemento en el marcado, o si el navegador no es compatible con slots, `<my-paragraph>` se queda solo con el contenido predeterminado: "Mi texto predeterminado".

Para definir el contenido del slot, incluimos dentro del elemento `<my-paragraph>` una estructura HTML con un atributo [`slot`](/es/docs/Web/HTML/Reference/Global_attributes/slot) cuyo valor coincida con el nombre del slot que queremos que rellene. Como antes, puede ser lo que quieras, por ejemplo:

```html
<my-paragraph>
  <span slot="my-text">¡Pongamos un texto diferente!</span>
</my-paragraph>
```

o

```html
<my-paragraph>
  <ul slot="my-text">
    <li>¡Pongamos un texto diferente!</li>
    <li>¡En una lista!</li>
  </ul>
</my-paragraph>
```

> [!NOTE]
> Los nodos que se pueden insertar en slots se conocen como nodos _Slottable_; cuando un nodo se ha insertado en un slot, se dice que está _slotted_.

Y hasta aquí nuestro ejemplo sencillo.
Si quieres seguir experimentando con él, puedes [encontrarlo en GitHub](https://github.com/mdn/web-components-examples/tree/main/simple-template) (también puedes verlo [en funcionamiento](https://mdn.github.io/web-components-examples/simple-template/)).

El atributo `name` debería ser único en cada shadow root: si tienes dos slots con el mismo nombre, todos los elementos con un atributo `slot` coincidente se asignarán al primer slot que tenga ese nombre. En cambio, el atributo `slot` no tiene por qué ser único: un `<slot>` se puede rellenar con varios elementos que tengan un atributo `slot` coincidente.

El valor predeterminado de los atributos `name` y `slot` es la cadena vacía, así que los elementos sin atributo `slot` se asignan al `<slot>` que no tiene atributo `name` (el slot sin nombre o slot predeterminado). Aquí tienes un ejemplo:

```html
<template id="custom-paragraph">
  <style>
    p {
      color: white;
      background-color: #666666;
      padding: 5px;
    }
  </style>
  <p>
    <slot name="my-text">Mi texto predeterminado</slot>
    <slot></slot>
  </p>
</template>
```

Después puedes usarlo así:

```html
<my-paragraph>
  <span slot="my-text">¡Pongamos un texto diferente!</span>
  <span>Esto irá al slot sin nombre</span>
  <span>Esto también irá al slot sin nombre</span>
</my-paragraph>
```

En este ejemplo:

- El contenido con `slot="my-text"` va al slot con nombre.
- Todo el contenido restante va automáticamente al slot sin nombre.

## Asignación de slots por nombre y manual

El ejemplo anterior usa la _asignación de slots por nombre_: los elementos {{htmlelement("slot")}} con nombre de una plantilla se rellenan con el contenido de aquellos elementos del componente personalizado (o, de forma más general, del elemento host) cuyos atributos [`slot`](/es/docs/Web/HTML/Reference/Global_attributes/slot) coinciden con esos nombres.
Este es el mecanismo original de asignación de slots y el método más adecuado en la mayoría de los casos.

La _asignación manual de slots_ es un enfoque alternativo en el que los elementos se asignan manualmente a los slots con {{domxref("HTMLSlotElement.assign()")}}.

La asignación manual resulta útil cuando quieres seleccionar dinámicamente el contenido que va en los slots, o asignar los slots según algún otro atributo de los elementos, como su `id`, sin tener que añadir atributos `slot` duplicados.
Por ejemplo, un elemento personalizado `<movie-picker>` podría usar un elemento `<select>` para filtrar por género y, cada vez que cambie la selección, asignar a los slots solo los elementos cuyo atributo `data-genre` tenga un valor coincidente.

```html
<movie-picker>
  <label
    >Género:
    <select>
      <option>Comedia</option>
      <option>Drama</option>
      <option>Acción</option>
      <option>Romance</option>
    </select>
  </label>
  <div data-genre="comedia romance"><h2>Resaca en San Valentín</h2></div>
  <div data-genre="drama romance"><h2>Nosotros dos, más tres</h2></div>
  <div data-genre="acción drama">
    <h2>El sicario 2: no se puede morir dos veces</h2>
  </div>
  <div data-genre="acción comedia">
    <h2>Tinkerbell, la última heroína de acción</h2>
  </div>
</movie-picker>
```

La asignación de slots por nombre es el comportamiento predeterminado.
En los agentes de usuario que permiten configurar el método de asignación de slots del shadow root, puedes habilitar esta funcionalidad al adjuntar el shadow root.
Esto se hace mediante programación con el parámetro [`options.slotAssignment`](/es/docs/Web/API/Element/attachShadow#slotassignment) que se pasa a {{domxref("Element.attachShadow()")}}, o de forma declarativa estableciendo el atributo [`shadowrootslotassignment`](/es/docs/Web/HTML/Reference/Elements/template#shadowrootslotassignment) en el elemento {{htmlelement("template")}}.

El siguiente código HTML muestra un ejemplo básico de cómo puedes establecer `shadowrootslotassignment` al crear un shadow root de forma declarativa (con `shadowrootmode`).

```html
<article id="host">
  <template shadowrootmode="open" shadowrootslotassignment="manual">
    <h2 class="header">
      <slot id="titleSlot"></slot>
    </h2>
  </template>

  <span>Texto para el slot del título</span>
</article>
```

El código para asignar manualmente el texto del `<span>` al `<slot>` podría ser así:

```js
const host = document.querySelector("#host");
const shadow = host.shadowRoot;
const slot = shadow.querySelector("slot");
const titleText = host.querySelector("span");

slot.assign(titleText);
```

## Un ejemplo más complejo

Para terminar el artículo, veamos algo un poco menos sencillo.

Los siguientes fragmentos de código muestran cómo usar {{HTMLElement("slot")}} junto con {{HTMLElement("template")}} y algo de JavaScript para:

- crear un elemento **`<element-details>`** con [slots con nombre](/es/docs/Web/HTML/Reference/Elements/slot#name) en su [shadow root](/es/docs/Web/API/ShadowRoot)
- diseñar el elemento **`<element-details>`** de manera que, al usarlo en documentos, se renderice componiendo el contenido del elemento con el contenido de su [shadow root](/es/docs/Web/API/ShadowRoot); es decir, partes del contenido del elemento se usan para rellenar [slots con nombre](/es/docs/Web/HTML/Reference/Elements/slot#name) en su [shadow root](/es/docs/Web/API/ShadowRoot)

Ten en cuenta que, técnicamente, es posible usar el elemento {{HTMLElement("slot")}} sin un elemento {{HTMLElement("template")}} (por ejemplo, dentro de un elemento {{HTMLElement("div")}} normal) y seguir aprovechando las funcionalidades de marcador de posición de {{HTMLElement("slot")}} para el contenido del Shadow DOM. De hecho, así puedes ahorrarte la pequeña molestia de tener que acceder primero a la propiedad `content` del elemento de plantilla (y clonarla).
Sin embargo, por lo general es más práctico añadir los slots dentro de un elemento {{HTMLElement("template")}}, ya que es poco probable que necesites definir un patrón a partir de un elemento ya renderizado.

Además, aunque todavía no esté renderizado, el propósito del contenedor como plantilla debería quedar más claro semánticamente al usar el elemento {{HTMLElement("template")}}. El elemento {{HTMLElement("template")}} también admite directamente elementos como {{HTMLElement("td")}}, que desaparecerían si se añadieran a un {{HTMLElement("div")}}.

> [!NOTE]
> Puedes encontrar este ejemplo completo en [element-details](https://github.com/mdn/web-components-examples/tree/main/element-details) (también puedes verlo [en funcionamiento](https://mdn.github.io/web-components-examples/element-details/)).

### Crear una plantilla con algunos slots

En primer lugar, usamos el elemento {{HTMLElement("slot")}} dentro de un elemento {{HTMLElement("template")}} para crear un nuevo [fragmento de documento](/es/docs/Web/API/DocumentFragment) "element-details-template" que contiene algunos [slots con nombre](/es/docs/Web/HTML/Reference/Elements/slot#name):

```html
<template id="element-details-template">
  <style>
    details {
      font-family: "Open Sans Light", "Helvetica", "Arial";
    }
    .name {
      font-weight: bold;
      color: #217ac0;
      font-size: 120%;
    }
    h4 {
      margin: 10px 0 -8px 0;
    }
    h4 span {
      background: #217ac0;
      padding: 2px 6px;
    }
    h4 span {
      border: 1px solid #cee9f9;
      border-radius: 4px;
    }
    h4 span {
      color: white;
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
      <span>
        <code class="name"
          >&lt;<slot name="element-name">FALTA EL NOMBRE</slot>&gt;</code
        >
        <span class="desc"
          ><slot name="description">FALTA LA DESCRIPCIÓN</slot></span
        >
      </span>
    </summary>
    <div class="attributes">
      <h4><span>Atributos</span></h4>
      <slot name="attributes"><p>Ninguno</p></slot>
    </div>
  </details>
  <hr />
</template>
```

Ese elemento {{HTMLElement("template")}} tiene varias características:

- El elemento {{HTMLElement("template")}} tiene un elemento {{HTMLElement("style")}} con un conjunto de estilos CSS cuyo ámbito se limita al fragmento de documento que crea el elemento {{HTMLElement("template")}}. Estos estilos se limitan así porque ese fragmento se insertará en un elemento shadow root.
- El elemento {{HTMLElement("template")}} usa {{HTMLElement("slot")}} y su atributo [`name`](/es/docs/Web/HTML/Reference/Elements/slot#name) para crear tres [slots con nombre](/es/docs/Web/HTML/Reference/Elements/slot#name):
  - `<slot name="element-name">`
  - `<slot name="description">`
  - `<slot name="attributes">`

- El elemento {{HTMLElement("template")}} envuelve los [slots con nombre](/es/docs/Web/HTML/Reference/Elements/slot#name) en un elemento {{HTMLElement("details")}}.

### Crear un nuevo elemento \<element-details> a partir del \<template>

A continuación, creemos un nuevo elemento personalizado llamado **`<element-details>`** y usemos {{DOMXref("Element.attachShadow")}} para adjuntarle, como su [shadow root](/es/docs/Web/API/ShadowRoot), el fragmento de documento que creamos arriba con nuestro elemento {{HTMLElement("template")}}.
Se usa exactamente el mismo patrón que vimos antes en nuestro ejemplo sencillo.

```js
customElements.define(
  "element-details",
  class extends HTMLElement {
    constructor() {
      super();
      const template = document.getElementById(
        "element-details-template",
      ).content;
      const shadowRoot = this.attachShadow({ mode: "open" });
      shadowRoot.appendChild(document.importNode(template, true));
    }
  },
);
```

### Usar slots con nombre en el elemento personalizado \<element-details>

Ahora tomemos ese elemento **`<element-details>`** y usémoslo de verdad en nuestro documento:

```html
<element-details>
  <span slot="element-name">slot</span>
  <span slot="description"
    >Un marcador de posición dentro de un componente web que los usuarios pueden
    rellenar con su propio marcado, con lo que se componen entre sí distintos
    árboles DOM.</span
  >
  <dl slot="attributes">
    <dt>name</dt>
    <dd>El nombre del slot.</dd>
  </dl>
</element-details>

<element-details>
  <span slot="element-name">template</span>
  <span slot="description"
    >Un mecanismo para almacenar contenido del lado del cliente que no se
    renderiza al cargar la página, pero que se puede instanciar después, en
    tiempo de ejecución, con JavaScript.</span
  >
</element-details>
```

En cuanto a ese fragmento de código, fíjate en los siguientes puntos:

- El fragmento tiene dos instancias del elemento **`<element-details>`**, y ambas usan el atributo [`slot`](/es/docs/Web/HTML/Reference/Global_attributes/slot) para hacer referencia a los [slots con nombre](/es/docs/Web/HTML/Reference/Elements/slot#name) `"element-name"` y `"description"` que hemos incluido en el [shadow root](/es/docs/Web/API/ShadowRoot) de `<element-details>`.
- Solo el primero de esos dos elementos **`<element-details>`** hace referencia al [slot con nombre](/es/docs/Web/HTML/Reference/Elements/slot#name) `"attributes"`. El segundo elemento `<element-details>` no incluye ninguna referencia al [slot con nombre](/es/docs/Web/HTML/Reference/Elements/slot#name) `"attributes"`.
- El primer elemento `<element-details>` hace referencia al [slot con nombre](/es/docs/Web/HTML/Reference/Elements/slot#name) `"attributes"` con un elemento {{HTMLElement("dl")}} que tiene elementos hijos {{HTMLElement("dt")}} y {{HTMLElement("dd")}}.

### Añadir un último toque de estilo

Como toque final, añadiremos un poquito más de CSS para los elementos {{HTMLElement("dl")}}, {{HTMLElement("dt")}} y {{HTMLElement("dd")}} de nuestro documento:

```css
dl {
  margin-left: 6px;
}
dt {
  color: #217ac0;
  font-family: "Consolas", "Liberation Mono", "Courier New";
  font-size: 110%;
  font-weight: bold;
}
dd {
  margin-left: 16px;
}
```

```css hidden
body {
  margin-top: 47px;
}
```

### Resultado

Por último, juntemos todos los fragmentos y veamos qué aspecto tiene el resultado renderizado.

{{EmbedLiveSample('Un_ejemplo_más_complejo', '300','400')}}

Fíjate en los siguientes aspectos de este resultado renderizado:

- Aunque las instancias del elemento **`<element-details>`** del documento no usan directamente el elemento {{HTMLElement("details")}}, se renderizan con {{HTMLElement("details")}} porque el [shadow root](/es/docs/Web/API/ShadowRoot) hace que se rellenen con él.
- En la salida renderizada de {{HTMLElement("details")}}, el contenido de los elementos **`<element-details>`** rellena los [slots con nombre](/es/docs/Web/HTML/Reference/Elements/slot#name) del [shadow root](/es/docs/Web/API/ShadowRoot). En otras palabras, el árbol DOM de los elementos **`<element-details>`** se _compone_ junto con el contenido del [shadow root](/es/docs/Web/API/ShadowRoot).
- En ambos elementos **`<element-details>`**, el [shadow root](/es/docs/Web/API/ShadowRoot) añade automáticamente un encabezado **Atributos** antes de la posición del [slot con nombre](/es/docs/Web/HTML/Reference/Elements/slot#name) `"attributes"`.
- Como el primer **`<element-details>`** tiene un elemento {{HTMLElement("dl")}} que hace referencia explícita al [slot con nombre](/es/docs/Web/HTML/Reference/Elements/slot#name) `"attributes"` de su [shadow root](/es/docs/Web/API/ShadowRoot), el contenido de ese {{HTMLElement("dl")}} sustituye al [slot con nombre](/es/docs/Web/HTML/Reference/Elements/slot#name) `"attributes"` del [shadow root](/es/docs/Web/API/ShadowRoot).
- Como el segundo **`<element-details>`** no hace referencia explícita al [slot con nombre](/es/docs/Web/HTML/Reference/Elements/slot#name) `"attributes"` de su [shadow root](/es/docs/Web/API/ShadowRoot), su contenido para ese [slot con nombre](/es/docs/Web/HTML/Reference/Elements/slot#name) se rellena con el contenido predeterminado que tiene en el [shadow root](/es/docs/Web/API/ShadowRoot).
