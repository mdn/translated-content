---
title: "Element: método attachShadow()"
short-title: attachShadow()
slug: Web/API/Element/attachShadow
l10n:
  sourceCommit: afcdfa050626bb7eb05ee693df8997020db9ff2e
---

{{APIRef("Shadow DOM")}}

El método **`attachShadow()`** de la interfaz {{domxref("Element")}} adjunta un árbol shadow DOM al elemento especificado y devuelve una referencia a su {{domxref("ShadowRoot")}}.

## Sintaxis

```js-nolint
attachShadow(options)
```

### Parámetros

- `options`
  - : Un objeto que contiene los siguientes campos:
    - `mode`
      - : Una cadena que especifica el _modo de encapsulación_ del árbol shadow DOM.
        Puede ser uno de los siguientes valores:
        - `open`
          - : Los elementos dentro del shadow root son accesibles desde JavaScript mediante la propiedad {{domxref("Element.shadowRoot","shadowRoot")}} del elemento.
        - `closed`
          - : No se puede acceder desde JavaScript a los elementos dentro del shadow root mediante la propiedad {{domxref("Element.shadowRoot","shadowRoot")}} del elemento, la cual tiene el valor `null`.

    - `clonable` {{Optional_Inline}}
      - : Un booleano que especifica si el shadow root es clonable: cuando se establece en `true`, las copias del shadow host creadas con {{domxref("Node.cloneNode()")}} o {{domxref("Document.importNode()")}} incluyen el shadow root. Su valor predeterminado es `false`.

    - `customElementRegistry` {{Optional_Inline}}
      - : Un {{DOMxRef('CustomElementRegistry')}} que se usará como [registro de elementos personalizados con ámbito](/es/docs/Web/API/Web_components/Using_custom_elements#registros_de_elementos_personalizados_con_ámbito) del shadow root adjunto.
        Si es `null` o `undefined`, el shadow root usará el registro global al que hace referencia {{domxref("Window.customElements")}}.

    - `delegatesFocus` {{Optional_Inline}}
      - : Un booleano que, cuando se establece en `true`, especifica un comportamiento que mitiga los problemas de los elementos personalizados relacionados con la capacidad de recibir el foco.
        Cuando se hace clic en una parte del shadow DOM que no puede recibir el foco, este pasa a la primera parte que sí puede, y el shadow host recibe los estilos `:focus` disponibles. Su valor predeterminado es `false`.

    - `referenceTarget` {{Optional_Inline}} {{Experimental_Inline}}
      - : Un valor de cadena que indica el destino efectivo de cualquier referencia a elementos que apunte al shadow host desde fuera de este. El valor debe ser el ID de un elemento que esté dentro del shadow DOM. Si se establece, las referencias al elemento host desde fuera del shadow DOM harán que el elemento de destino referenciado pase a ser el destino efectivo de la referencia al elemento host.

    - `serializable` {{Optional_Inline}}
      - : Un booleano que, cuando se establece en `true`, indica que el shadow root es serializable.
        En ese caso, el shadow root se puede serializar llamando a los métodos {{DOMxRef('Element.getHTML()')}} o {{DOMxRef('ShadowRoot.getHTML()')}} con el parámetro `options.serializableShadowRoots` establecido en `true`.
        Su valor predeterminado es `false`.

    - `slotAssignment` {{Optional_inline}}
      - : Una cadena que especifica el _modo de asignación a slots_ del árbol shadow DOM. Puede ser uno de los siguientes:
        - `named`
          - : Los elementos se asignan automáticamente a elementos {{HTMLElement("slot")}} dentro de este shadow root.
            Cualquier hijo directo del shadow host con un atributo `slot` que coincida con el atributo `name` de un `<slot>` de este shadow root se asignará a ese slot.
            Cualquier hijo directo del shadow host sin atributo `slot` se asignará al primer `<slot>` sin atributo `name` (el "slot predeterminado"), si existe.
            Este es el valor predeterminado.
        - `manual`
          - : Los elementos se asignan manualmente a determinados elementos slot mediante {{domxref("HTMLSlotElement.assign()")}}.
            No se realiza ninguna asignación automática.

### Valor de retorno

Devuelve un objeto {{domxref("ShadowRoot")}}.

### Excepciones

- `NotSupportedError` {{domxref("DOMException")}}
  - : Este error puede producirse cuando intentas adjuntar un shadow root a un elemento:
    - que está fuera del espacio de nombres HTML o al que no se le puede adjuntar un shadow DOM.
    - en cuya definición se ha dado el valor `"shadow"` a la propiedad estática `disabledFeatures`.
    - que ya tiene un shadow root que no se creó de forma declarativa.
    - que tiene un [shadow root declarativo](/es/docs/Web/HTML/Reference/Elements/template#shadow_dom_declarativo), pero el `mode` especificado no coincide con el modo existente.
    - al pasar un valor de `customElementRegistry` que no sea `null` ni un registro con ámbito local (que hayas creado con `new CustomElementRegistry()`).
      El error se produciría si pasaras el registro global.

## Descripción

El método **`Element.attachShadow()`** adjunta un árbol shadow DOM al elemento especificado y devuelve una referencia a su {{domxref("ShadowRoot")}}.

Este es el mecanismo para crear mediante programación un `ShadowRoot`, que es el nodo raíz de un [Shadow DOM](/es/docs/Web/API/Web_components/Using_shadow_DOM) adjunto a un elemento host (también es posible crear un `ShadowRoot` de forma declarativa mediante el atributo [`shadowrootmode`](/es/docs/Web/HTML/Reference/Elements/template#shadowrootmode) del elemento {{htmlelement("template")}}).
Se usa para crear [elementos personalizados](/es/docs/Web/API/Web_components/Using_custom_elements).

### Elementos a los que puedes adjuntar un shadow DOM

Ten en cuenta que no puedes adjuntar un shadow root a cualquier tipo de elemento.
Algunos no pueden tener un shadow DOM por motivos de seguridad (por ejemplo, {{htmlelement("a")}}).

A continuación se listan los elementos a los que _puedes_ adjuntar un shadow root:

- Cualquier elemento personalizado autónomo con un [nombre válido](https://html.spec.whatwg.org/multipage/custom-elements.html#valid-custom-element-name)
- {{htmlelement("article")}}
- {{htmlelement("aside")}}
- {{htmlelement("blockquote")}}
- {{htmlelement("body")}}
- {{htmlelement("div")}}
- {{htmlelement("footer")}}
- {{htmlelement("Heading_Elements", "h1")}}
- {{htmlelement("Heading_Elements", "h2")}}
- {{htmlelement("Heading_Elements", "h3")}}
- {{htmlelement("Heading_Elements", "h4")}}
- {{htmlelement("Heading_Elements", "h5")}}
- {{htmlelement("Heading_Elements", "h6")}}
- {{htmlelement("header")}}
- {{htmlelement("main")}}
- {{htmlelement("nav")}}
- {{htmlelement("p")}}
- {{htmlelement("section")}}
- {{htmlelement("span")}}

### Llamar a este método en un elemento que ya es host de un shadow DOM

Se puede llamar al método en un elemento que ya tenga un [shadow root declarativo](/es/docs/Web/HTML/Reference/Elements/template#shadow_dom_declarativo), siempre que el modo `mode` especificado coincida con el modo existente.
En este caso, el {{domxref("ShadowRoot")}} que ya estaba presente se vaciará y se devolverá.
Esto cubre casos en los que, por ejemplo, el renderizado en el servidor ya creó un shadow root de forma declarativa y después el código del cliente intenta adjuntarlo de nuevo.

En cualquier otro caso, llamar a `attachShadow()` en un elemento que ya tenga un shadow root lanzará una excepción.

### Shadow roots abiertos y cerrados

Un shadow root se puede adjuntar con un [modo](#mode) de encapsulación, que se especifica como `open` o `closed`.

Si se pasa el argumento `{mode: "open"}`, después se puede usar la propiedad {{domxref("Element.shadowRoot","shadowRoot")}} del shadow host para obtener el shadow root adjunto.
Esto permite acceder a los elementos del Shadow DOM:

```js
element.attachShadow({ mode: "open" });
element.shadowRoot; // Devuelve un objeto ShadowRoot
```

Si se pasa `{mode: "closed"}`, la propiedad {{domxref("Element.shadowRoot","shadowRoot")}} de Element se establece en `null`.
Ten en cuenta que, aun así, es posible acceder a un shadow root cerrado desde JavaScript si se almacena el valor devuelto por la función.

```js
element.attachShadow({ mode: "closed" });
element.shadowRoot; // Devuelve null
```

## Ejemplos

### Elemento personalizado para contar palabras

El siguiente ejemplo proviene de nuestra demo [word-count-web-component](https://github.com/mdn/web-components-examples/tree/main/word-count-web-component) ([también puedes verla en vivo](https://mdn.github.io/web-components-examples/word-count-web-component/)).
Como puedes ver, usamos `attachShadow()` a mitad del código para crear un shadow root, al que luego adjuntamos el contenido de nuestro elemento personalizado.

```js
// Crea una clase para el elemento
class WordCount extends HTMLParagraphElement {
  constructor() {
    // Siempre llama primero a super en el constructor
    super();

    // cuenta las palabras del elemento padre
    const wcParent = this.parentNode;

    function countWords(node) {
      const text = node.innerText || node.textContent;
      return text
        .trim()
        .split(/\s+/g)
        .filter((a) => a.trim().length > 0).length;
    }

    const count = `Palabras: ${countWords(wcParent)}`;

    // Crea un shadow root
    const shadow = this.attachShadow({ mode: "open" });

    // Crea un nodo de texto y le añade el contador de palabras
    const text = document.createElement("span");
    text.textContent = count;

    // Lo añade al shadow root
    shadow.appendChild(text);

    // Actualiza el contador cuando cambia el contenido del elemento
    this.parentNode.addEventListener("input", () => {
      text.textContent = `Palabras: ${countWords(wcParent)}`;
    });
  }
}

// Define el nuevo elemento
customElements.define("word-count", WordCount, { extends: "p" });
```

### Desactivar el shadow DOM

Si el elemento tiene una propiedad estática llamada `disabledFeatures`, que es un array que contiene la cadena `"shadow"`, la llamada a `attachShadow()` lanzará una excepción.

Por ejemplo:

```js
class MyCustomElement extends HTMLElement {
  // Desactiva el shadow DOM para este elemento.
  static disabledFeatures = ["shadow"];

  constructor() {
    super();
  }

  connectedCallback() {
    // Crea un shadow root.
    // Esto lanzará una excepción.
    const shadow = this.attachShadow({ mode: "open" });
  }
}

// Define el nuevo elemento
customElements.define("my-custom-element", MyCustomElement);
```

### Asignación a slots con nombre

Este ejemplo muestra la asignación a slots con nombre.

#### Crear el componente web

Este código crea un componente web con tres slots con nombre para el título, los metadatos y el cuerpo de un artículo.

El `ShadowRoot` se adjunta en el constructor del elemento personalizado.
No necesitamos establecer explícitamente la opción `slotAssignment: "named"` porque es el valor predeterminado.

```js
class MyArticle extends HTMLElement {
  constructor() {
    super();
    // Adjunta el shadow root
    this.attachShadow({ mode: "open" /* , slotAssignment: "named" */ });
  }

  connectedCallback() {
    this.render();
  }

  render() {
    // Define la estructura interna y los estilos
    this.shadowRoot.innerHTML = `
      <style>
        .header {
          background-color: plum;
        }
        .meta {
          background-color: green;
        }
        .body {
          background-color: lightblue;
        }
      </style>

      <h2 class="header">
        <slot name="title"></slot>
      </h2>

      <div class="meta">
        <slot name="meta"></slot>
      </div>

      <div class="body">
        <slot></slot>
      </div>
    `;
  }
}

// Registra el componente
customElements.define("my-article", MyArticle);
```

#### Usar el componente web

El siguiente HTML usa el componente web `<my-article>` que acabamos de crear.
Los elementos anidados se renderizan en los slots del componente según la coincidencia de nombres.
Los elementos sin nombre se renderizan en el slot sin nombre del componente (el cuerpo).

```html
<my-article>
  <span slot="title">Texto para el slot del título</span>
  <span slot="meta">Texto para el slot de los metadatos</span>

  <p>
    Texto 1 sin atributo slot. Va al slot predeterminado (sin nombre) dentro del
    div "body".
  </p>
  <p>
    Texto 2 sin atributo slot. También va al slot predeterminado (sin nombre)
    dentro del div "body".
  </p>
</my-article>
```

#### Resultados

El siguiente ejemplo debería mostrar el contenido de los slots en las secciones correspondientes.

{{EmbedLiveSample('Asignación a slots con nombre','100', '220px')}}

### Asignación de slots sin nombre

Este ejemplo muestra la [asignación manual a slots](/es/docs/Web/API/HTMLSlotElement/assign).
Con este enfoque, cada elemento se debe asignar manualmente a un slot concreto mediante {{domxref("HTMLSlotElement.assign()")}}.
No hay asignación predeterminada, así que cualquier slot sin asignar quedará vacío.

#### HTML

Primero, incluimos una advertencia de compatibilidad oculta, que se muestra mediante JavaScript si el navegador no admite `slotAssignment: "manual"`.

```html
<p id="support-warning" hidden>
  ⛔ Tu navegador no admite la asignación manual a slots (se usa la asignación
  con nombre).
</p>
```

A continuación, definimos nuestro elemento personalizado `<my-article>` con elementos hijos para el título, los metadatos y el contenido principal.
Cada hijo se identifica mediante `id`; a diferencia de la asignación a slots con nombre, no hace falta el atributo `slot`.

```html
<my-article>
  <span id="text_title">Texto para el slot del título</span>
  <span id="text_meta">Texto para el slot de los metadatos</span>
  <p id="text_body_1">Texto 1 para el slot del cuerpo.</p>
  <p id="text_body_2">Texto 2 para el slot del cuerpo.</p>
</my-article>
```

#### JavaScript

El elemento personalizado adjunta un shadow root con `slotAssignment: "manual"`.
El shadow DOM contiene slots sin nombre identificados mediante `id`.
El método `assignSlots()` asigna manualmente los elementos del light DOM a los slots.
Ten en cuenta que se pueden asignar varios nodos a un mismo slot: el orden en que se especifican determina el orden de renderizado.

```js
class MyArticle extends HTMLElement {
  constructor() {
    super();
    this.attachShadow({ mode: "open", slotAssignment: "manual" });
  }

  connectedCallback() {
    this.render();
    this.assignSlots();
  }

  render() {
    this.shadowRoot.innerHTML = `
      <style>
        .header {
          background-color: plum;
        }
        .meta {
          background-color: green;
        }
        .body {
          background-color: lightblue;
        }
      </style>

      <h2 class="header">
        <slot id="titleSlot"></slot>
      </h2>

      <div class="meta">
        <slot id="metaSlot"></slot>
      </div>

      <div class="body">
        <slot id="bodySlot"></slot>
      </div>
    `;
  }

  assignSlots() {
    // 1. Selecciona los slots
    const titleSlot = this.shadowRoot.querySelector("#titleSlot");
    const metaSlot = this.shadowRoot.querySelector("#metaSlot");
    const bodySlot = this.shadowRoot.querySelector("#bodySlot");

    // 2. Selecciona los elementos del light DOM
    const titleText = this.querySelector("#text_title");
    const metaText = this.querySelector("#text_meta");
    const body1Text = this.querySelector("#text_body_1");
    const body2Text = this.querySelector("#text_body_2");

    // 3. Asígnalos manualmente
    titleSlot.assign(titleText);
    metaSlot.assign(metaText);
    bodySlot.assign(body2Text, body1Text);
  }
}

customElements.define("my-article", MyArticle);
```

Este código comprueba si la propiedad {{domxref("ShadowRoot.slotAssignment")}} está definida y, si no lo está, muestra la advertencia.

```js
const isSlotAssignmentSupported = Object.hasOwn(
  ShadowRoot.prototype,
  "slotAssignment",
);

document
  .querySelector("p[hidden]")
  .toggleAttribute("hidden", isSlotAssignmentSupported);
```

#### Resultados

El siguiente ejemplo debería mostrar el contenido de los slots en las secciones correspondientes.

{{EmbedLiveSample('Asignación de slots sin nombre','100', '220px')}}

> [!NOTE]
> Si no se admite la asignación manual a slots, se muestra una advertencia y el navegador usará la asignación `named`.
> Sin embargo, como ninguno de los elementos del light DOM tiene un atributo `slot`, todos se insertarán en el primer slot sin nombre (el slot del título).

## Especificaciones

{{Specifications}}

## Compatibilidad con navegadores

{{Compat}}

## Véase también

- {{domxref("ShadowRoot.mode")}}
- {{domxref("ShadowRoot.delegatesFocus")}}
- {{domxref("ShadowRoot.slotAssignment")}}
- Adjuntar un shadow root de forma declarativa con el atributo [`shadowrootmode`](/es/docs/Web/HTML/Reference/Elements/template#shadowrootmode) del [elemento `<template>`](/es/docs/Web/HTML/Reference/Elements/template)
- [Shadow DOM declarativo](https://web.dev/articles/declarative-shadow-dom?hl=es-419) en web.dev (2023)
