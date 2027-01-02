---
title: Usar shadow DOM
slug: Web/API/Web_components/Using_shadow_DOM
l10n:
  sourceCommit: 8ed465762d06fa17f7cc6adb3e2be9b57df03e9b
---

{{DefaultAPISidebar("Web Components")}}

Un aspecto importante de los elementos personalizados es la encapsulación, ya que un elemento personalizado, por definición, es una pieza de funcionalidad reutilizable: puede integrarse en cualquier página web y se espera que funcione correctamente. Por eso es importante que el código que se ejecuta en la página no pueda romper por accidente un elemento personalizado al modificar su implementación interna. Shadow DOM permite adjuntar un árbol DOM a un elemento y mantener el interior de ese árbol oculto para el JavaScript y el CSS que se ejecutan en la página.

Este artículo presenta los conceptos básicos para usar shadow DOM.

## Visión general

Este artículo asume que ya conoces el concepto de [DOM (Document Object Model)](/es/docs/Web/API/Document_Object_Model), una estructura en forma de árbol de nodos conectados que representa los distintos elementos y cadenas de texto presentes en un documento de marcado (normalmente, un documento HTML en el caso de los documentos web). Como ejemplo, considera el siguiente fragmento de HTML:

```html
<html lang="es">
  <head>
    <meta charset="utf-8" />
    <title>Ejemplo de DOM</title>
  </head>
  <body>
    <section>
      <img src="dinosaur.png" alt="Un Tyrannosaurus Rex rojo." />
      <p>
        Aquí añadiremos un enlace a la
        <a href="https://www.mozilla.org/">página de inicio de Mozilla</a>
      </p>
    </section>
  </body>
</html>
```

Este fragmento genera la siguiente estructura DOM (sin contar los nodos de texto que solo contienen espacios en blanco):

```plain
- HTML
    - HEAD
        - META charset="utf-8"
        - TITLE
            - #text: Ejemplo de DOM
    - BODY
        - SECTION
            - IMG src="dinosaur.png" alt="Un Tyrannosaurus Rex rojo."
            - P
                - #text: Aquí añadiremos un enlace a la
                - A href="https://www.mozilla.org/"
                    - #text: página de inicio de Mozilla
```

_Shadow_ DOM permite adjuntar árboles DOM ocultos a los elementos del árbol DOM normal; este árbol de shadow DOM empieza en una shadow root, debajo de la cual puedes adjuntar cualquier elemento, igual que en el DOM normal.

![Versión SVG del diagrama que muestra la interacción entre el documento, la shadow root y el shadow host.](shadowdom.svg)

Conviene conocer algunos términos de shadow DOM:

- **Shadow host**: el nodo del DOM normal al que se adjunta el shadow DOM.
- **Shadow tree**: el árbol DOM que hay dentro del shadow DOM.
- **Shadow boundary**: el lugar donde termina el shadow DOM y empieza el DOM normal.
- **Shadow root**: el nodo raíz del shadow tree.

Puedes modificar los nodos del shadow DOM exactamente igual que los nodos que no pertenecen a un shadow DOM; por ejemplo, añadir hijos o establecer atributos, dar estilo a nodos individuales con element.style.foo o a todo el árbol del shadow DOM dentro de un elemento {{htmlelement("style")}}. La diferencia es que ningún código dentro de un shadow DOM puede afectar a nada que esté fuera de él, lo que permite una encapsulación muy práctica.

Antes de que el shadow DOM estuviera disponible para los desarrolladores web, los navegadores ya lo empleaban para encapsular la estructura interna de un elemento. Piensa, por ejemplo, en un elemento {{htmlelement("video")}} con los controles predeterminados del navegador visibles. En el DOM solo ves el elemento `<video>`, pero este contiene una serie de botones y otros controles dentro de su shadow DOM. La especificación de shadow DOM te permite manipular el shadow DOM de tus propios elementos personalizados.

### Herencia de atributos

El idioma y la direccionalidad del texto, que se establecen mediante [`lang`](/es/docs/Web/HTML/Reference/Global_attributes/lang) y [`dir`](/es/docs/Web/HTML/Reference/Global_attributes/dir), suelen heredarse del nodo padre de un elemento. Cuando ese nodo padre es una shadow root, se heredan del shadow host.

Asignar un elemento a un {{HTMLElement("slot")}} no cambia su nodo padre, de modo que el elemento asignado hereda de su padre, que está fuera del shadow tree, y no del slot. El slot y su contenido alternativo heredan dentro del shadow tree, como cualquier otro elemento que haya allí:

```html
<div dir="rtl" lang="ar">
  <!-- shadow tree de my-element:
    <div dir="ltr" lang="en"><slot></slot></div> -->
  <my-element><span>Contenido asignado</span></my-element>
</div>
```

El `<span>` coincide con `:dir(rtl)` y `:lang(ar)`, heredados del `<div>` que contiene a `<my-element>`. El `<slot>` coincide con `:dir(ltr)` y `:lang(en)`, heredados de su padre en el shadow tree.

> [!NOTE]
> CSS hereda la propiedad {{cssxref("direction")}} a través del árbol aplanado, así que un elemento asignado que no tiene atributo `dir` propio se _renderiza_ con la dirección vigente en el slot, aunque {{cssxref(":dir")}} indica la dirección heredada de su nodo padre.

## Crear un shadow DOM

### De forma imperativa con JavaScript

La siguiente página contiene dos elementos: un elemento {{htmlelement("div")}} cuyo [`id`](/es/docs/Web/HTML/Reference/Global_attributes/id) es `"host"` y un elemento {{htmlelement("span")}} que contiene algo de texto:

```html
<div id="host"></div>
<span>No estoy en el shadow DOM</span>
```

Vamos a usar el elemento `"host"` como shadow host. Llamamos a {{domxref("Element.attachShadow()", "attachShadow()")}} en el host para crear el shadow DOM y, a partir de ahí, podemos añadir nodos al shadow DOM tal como lo haríamos en el DOM normal. En este ejemplo añadimos un único elemento `<span>`:

```js
const host = document.querySelector("#host");
const shadow = host.attachShadow({ mode: "open" });
const span = document.createElement("span");
span.textContent = "Estoy en el shadow DOM";
shadow.appendChild(span);
```

El resultado es el siguiente:

{{EmbedLiveSample("De forma imperativa con JavaScript")}}

### De forma declarativa con HTML

Crear un shadow DOM mediante la API de JavaScript puede ser una buena opción para las aplicaciones que se renderizan en el lado del cliente. En otras aplicaciones, una interfaz de usuario que se renderiza en el servidor puede ofrecer mejor rendimiento y, por tanto, una mejor experiencia de usuario. En esos casos, puedes usar el elemento {{htmlelement("template")}} para definir el shadow DOM de forma declarativa. La clave de este comportamiento es el atributo {{glossary("enumerated", "enumerado")}} `shadowrootmode`, que puede tener el valor `open` o `closed`, los mismos valores que la opción `mode` del método {{domxref("Element.attachShadow()", "attachShadow()")}}.

```html
<div id="host">
  <template shadowrootmode="open">
    <span>Estoy en el shadow DOM</span>
  </template>
</div>
```

{{EmbedGHLiveSample("dom-examples/shadow-dom/shadowrootmode/simple.html", "", "")}}

> [!NOTE]
> De forma predeterminada, el contenido de `<template>` no se muestra. En este caso, como se ha incluido `shadowrootmode="open"`, se renderiza la shadow root. En los navegadores compatibles, se muestra el contenido visible dentro de esa shadow root.

Después de que el navegador analiza el HTML, reemplaza el elemento {{htmlelement("template")}} por su contenido envuelto en una [shadow root](/es/docs/Glossary/Shadow_tree) que se adjunta al elemento padre, el `<div id="host">` de nuestro ejemplo. El árbol DOM resultante tiene este aspecto (no hay ningún elemento `<template>` en el árbol DOM):

```plain
- DIV id="host"
  - #shadow-root
    - SPAN
      - #text: Estoy en el shadow DOM
```

Ten en cuenta que, además de `shadowrootmode`, puedes usar atributos de `<template>` como `shadowrootclonable` y `shadowrootdelegatesfocus` para especificar otras propiedades de la shadow root generada.

## Encapsulación desde JavaScript

Hasta ahora puede que no parezca gran cosa. Pero veamos qué ocurre si el código que se ejecuta en la página intenta acceder a elementos del shadow DOM.

Esta página es igual que la anterior, salvo que hemos añadido dos elementos {{htmlelement("button")}}.

```html
<div id="host"></div>
<span>No estoy en el shadow DOM</span>
<br />

<button id="upper" type="button">Elementos span en mayúsculas</button>
<button id="reload" type="button">Recargar</button>
```

Al hacer clic en el botón "Elementos span en mayúsculas" se buscan todos los elementos `<span>` de la página y se cambia su texto a mayúsculas.
Al hacer clic en el botón "Recargar" simplemente se recarga la página, para que puedas volver a probar.

```js
const host = document.querySelector("#host");
const shadow = host.attachShadow({ mode: "open" });
const span = document.createElement("span");
span.textContent = "Estoy en el shadow DOM";
shadow.appendChild(span);

const upper = document.querySelector("button#upper");
upper.addEventListener("click", () => {
  const spans = Array.from(document.querySelectorAll("span"));
  for (const span of spans) {
    span.textContent = span.textContent.toUpperCase();
  }
});

const reload = document.querySelector("#reload");
reload.addEventListener("click", () => document.location.reload());
```

Si haces clic en "Elementos span en mayúsculas", verás que {{domxref("Document.querySelectorAll()")}} no encuentra los elementos en nuestro shadow DOM: en la práctica están ocultos para el JavaScript de la página:

{{EmbedLiveSample("Encapsulación desde JavaScript")}}

## Element.shadowRoot y la opción "mode"

En el ejemplo anterior pasamos el argumento `{ mode: "open" }` a `attachShadow()`. Con `mode` establecido en `"open"`, el JavaScript de la página puede acceder al interior de tu shadow DOM a través de la propiedad {{domxref("Element.shadowRoot", "shadowRoot")}} del shadow host.

En este ejemplo, como antes, el HTML contiene el shadow host, un elemento `<span>` en el árbol DOM normal y dos botones:

```html
<div id="host"></div>
<span>No estoy en el shadow DOM</span>
<br />

<button id="upper" type="button">
  Elementos span del shadow DOM en mayúsculas
</button>
<button id="reload" type="button">Recargar</button>
```

Esta vez, el botón "Mayúsculas" usa `shadowRoot` para encontrar los elementos `<span>` del DOM:

```js
const host = document.querySelector("#host");
const shadow = host.attachShadow({ mode: "open" });
const span = document.createElement("span");
span.textContent = "Estoy en el shadow DOM";
shadow.appendChild(span);

const upper = document.querySelector("button#upper");
upper.addEventListener("click", () => {
  const spans = Array.from(host.shadowRoot.querySelectorAll("span"));
  for (const span of spans) {
    span.textContent = span.textContent.toUpperCase();
  }
});

const reload = document.querySelector("#reload");
reload.addEventListener("click", () => document.location.reload());
```

Esta vez, el JavaScript que se ejecuta en la página puede acceder al interior del shadow DOM:

{{EmbedLiveSample("Element.shadowRoot y la opción \"mode\"")}}

El argumento `{mode: "open"}` ofrece a la página una forma de romper la encapsulación de tu shadow DOM. Si no quieres darle a la página esa posibilidad, pasa `{mode: "closed"}` en su lugar y entonces `shadowRoot` devuelve `null`.

Sin embargo, no debes considerarlo un mecanismo de seguridad robusto, porque existen formas de eludirlo, por ejemplo mediante extensiones del navegador que se ejecutan en la página. Es más bien una señal de que la página no debería acceder al interior del árbol de tu shadow DOM.

## Encapsulación desde CSS

En esta versión de la página, el HTML es el mismo que en la original:

```html
<div id="host"></div>
<span>No estoy en el shadow DOM</span>
```

En el JavaScript creamos el shadow DOM:

```js
const host = document.querySelector("#host");
const shadow = host.attachShadow({ mode: "open" });
const span = document.createElement("span");
span.textContent = "Estoy en el shadow DOM";
shadow.appendChild(span);
```

Esta vez, tendremos algo de CSS dirigido a los elementos `<span>` en la página:

```css
span {
  color: blue;
  border: 1px solid black;
}
```

El CSS de la página no afecta a los nodos dentro del shadow DOM:

{{EmbedLiveSample("Encapsulación desde CSS")}}

## Aplicar estilos dentro del shadow DOM

En esta sección, veremos dos formas distintas de aplicar estilos dentro de un árbol del shadow DOM:

- [_Programática_](#hojas_de_estilo_construibles), construyendo un objeto {{domxref("CSSStyleSheet")}} y adjuntándolo a la shadow root.
- [_Declarativa_](#añadir_elementos_style_en_declaraciones_de_template), añadiendo un elemento {{htmlelement("style")}} en la declaración de un elemento {{htmlelement("template")}}.

En ambos casos, los estilos definidos en el árbol del shadow DOM quedan limitados a ese árbol, así que, igual que los estilos de la página no afectan a los elementos del shadow DOM, los estilos del shadow DOM no afectan a los elementos del resto de la página.

### Hojas de estilo construibles

Para dar estilo a los elementos de la página en el shadow DOM con hojas de estilo construibles, podemos:

1. Crear un objeto {{domxref("CSSStyleSheet")}} vacío
2. Establecer su contenido con {{domxref("CSSStyleSheet.replace()")}} o {{domxref("CSSStyleSheet.replaceSync()")}}
3. Añadirlo a la shadow root asignándolo a {{domxref("ShadowRoot.adoptedStyleSheets")}}

Las reglas definidas en la `CSSStyleSheet` se limitarán al árbol del shadow DOM, así como a cualquier otro árbol DOM al que la hayamos asignado.

Aquí está de nuevo el HTML que contiene nuestro host y un `<span>`:

```html
<div id="host"></div>
<span>No estoy en el shadow DOM</span>
```

Esta vez crearemos el shadow DOM y le asignaremos un objeto `CSSStyleSheet`:

```js
const sheet = new CSSStyleSheet();
sheet.replaceSync("span { color: red; border: 2px dotted black;}");

const host = document.querySelector("#host");

const shadow = host.attachShadow({ mode: "open" });
shadow.adoptedStyleSheets = [sheet];

const span = document.createElement("span");
span.textContent = "Estoy en el shadow DOM";
shadow.appendChild(span);
```

Los estilos definidos en el árbol del shadow DOM no se aplican en el resto de la página:

{{EmbedLiveSample("Hojas de estilo construibles")}}

### Añadir elementos `<style>` en declaraciones de `<template>`

Una alternativa a construir objetos `CSSStyleSheet` es incluir un elemento {{htmlelement("style")}} dentro del elemento {{htmlelement("template")}} que se usa para definir un componente web.

En este caso, el HTML incluye la declaración de `<template>`:

```html
<template id="my-element">
  <style>
    span {
      color: red;
      border: 2px dotted black;
    }
  </style>
  <span>Estoy en el shadow DOM</span>
</template>

<div id="host"></div>
<span>No estoy en el shadow DOM</span>
```

En el JavaScript crearemos el shadow DOM y le añadiremos el contenido de `<template>`:

```js
const host = document.querySelector("#host");
const shadow = host.attachShadow({ mode: "open" });
const template = document.getElementById("my-element");

shadow.appendChild(template.content);
```

De nuevo, los estilos definidos en `<template>` se aplican solo dentro del árbol del shadow DOM y no en el resto de la página:

{{EmbedLiveSample("añadir_elementos_style_en_declaraciones_de_template")}}

### Elegir entre las opciones programática y declarativa

Cuál de estas opciones usar depende de tu aplicación y de tu preferencia personal.

Crear una `CSSStyleSheet` y asignarla a la shadow root mediante `adoptedStyleSheets` te permite crear una única hoja de estilo y compartirla entre varios árboles DOM. Por ejemplo, una biblioteca de componentes podría crear una sola hoja de estilo y compartirla entre todos los elementos personalizados que pertenecen a esa biblioteca. El navegador analizará esa hoja de estilo una sola vez. Además, puedes hacer cambios dinámicos en la hoja de estilo y hacer que se propaguen a todos los componentes que la usan.

El enfoque de adjuntar un elemento `<style>` es muy adecuado si quieres trabajar de forma declarativa, tienes pocos estilos y no necesitas compartir estilos entre distintos componentes.

## Shadow DOM y elementos personalizados

Sin la encapsulación que proporciona shadow DOM, los [elementos personalizados](/es/docs/Web/API/Web_components/Using_custom_elements) serían extremadamente frágiles. Sería demasiado fácil que una página rompiera por accidente el comportamiento o el diseño de un elemento personalizado al ejecutar algo de JavaScript o CSS de la página. Si desarrollaras un elemento personalizado, nunca sabrías si los selectores aplicables dentro de él entraban en conflicto con los que se aplicaban en una página que decidiera usarlo.

Los elementos personalizados se implementan como una clase que extiende el {{domxref("HTMLElement")}} base o un elemento HTML integrado, como {{domxref("HTMLParagraphElement")}}. Normalmente, el propio elemento personalizado es un shadow host y crea varios elementos bajo esa shadow root para proporcionar la implementación interna del elemento.

El siguiente ejemplo crea un elemento personalizado `<filled-circle>` que simplemente renderiza un círculo relleno de un color sólido.

```js
class FilledCircle extends HTMLElement {
  constructor() {
    super();
  }
  connectedCallback() {
    // Crear una shadow root
    // El propio elemento personalizado es el shadow host
    const shadow = this.attachShadow({ mode: "open" });

    // Crear la implementación interna
    const svg = document.createElementNS("http://www.w3.org/2000/svg", "svg");
    const circle = document.createElementNS(
      "http://www.w3.org/2000/svg",
      "circle",
    );
    circle.setAttribute("cx", "50");
    circle.setAttribute("cy", "50");
    circle.setAttribute("r", "50");
    circle.setAttribute("fill", this.getAttribute("color"));
    svg.appendChild(circle);

    shadow.appendChild(svg);
  }
}

customElements.define("filled-circle", FilledCircle);
```

```html
<filled-circle color="blue"></filled-circle>
```

{{EmbedLiveSample("Shadow DOM y elementos personalizados", 100, 160)}}

Para ver más ejemplos que ilustran distintos aspectos de la implementación de elementos personalizados, consulta nuestra [guía sobre elementos personalizados](/es/docs/Web/API/Web_components/Using_custom_elements).

## Véase también

- [Usar elementos personalizados](/es/docs/Web/API/Web_components/Using_custom_elements)
- [Usar plantillas y slots](/es/docs/Web/API/Web_components/Using_templates_and_slots)
- {{domxref("Element.attachShadow()")}}
- {{domxref("ShadowRoot.adoptedStyleSheets")}}
- {{domxref("CSSStyleSheet.replace()")}}
- {{domxref("CSSStyleSheet.replaceSync()")}}
- {{HTMLelement("template")}}
- Módulo [CSS scoping](/es/docs/Web/CSS/Guides/Scoping)
- {{CSSXref(":host")}}
- {{cssxref(":host()")}}
- {{CSSXref(":host-context", ":host-context()")}}
- {{CSSXref("::slotted", "::slotted()")}}
- Módulo [CSS shadow parts](/es/docs/Web/CSS/Guides/Shadow_parts)
- {{CSSXref("::part")}}
