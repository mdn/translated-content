---
title: "`<template>`: elemento HTML de plantilla de contenido"
short-title: <template>
slug: Web/HTML/Reference/Elements/template
l10n:
  sourceCommit: 58d3bad21ea0eb40b041258dd92f3b14351594c5
---

El elemento **`<template>`** de [HTML](/es/docs/Web/HTML) sirve como mecanismo para almacenar fragmentos de {{Glossary("HTML")}}, que pueden usarse más adelante mediante JavaScript, generarse de inmediato e insertarse en un shadow DOM o emplearse como parte del {{glossary("Out_of_order_patching", "parcheo fuera de orden")}} con `<template for="...">`.

## Atributos

Este elemento incluye los [atributos globales](/es/docs/Web/HTML/Reference/Global_attributes).

- `for` {{experimental_inline}}
  - : El atributo `for` se usa para el parcheo fuera de orden con `<template for="...">` y se corresponde con un marcador `<?start id="...">` o `<?marker "...">` equivalente. Consulta la [sección sobre el parcheo fuera de orden](#parcheo_fuera_de_orden) y la [sección de ejemplos](#ejemplos).

- `shadowrootmode`
  - : Crea una [shadow root](/es/docs/Glossary/Shadow_tree) para el elemento padre.
    Es una versión declarativa del método {{domxref("Element.attachShadow()")}} y acepta los mismos valores {{glossary("enumerated", "enumerados")}}.
    - `open`
      - : Hace que el DOM interno de la shadow root sea accesible desde JavaScript (recomendado para la mayoría de los casos de uso).

    - `closed`
      - : Oculta a JavaScript el DOM interno de la shadow root.

    > [!NOTE]
    > El analizador de HTML crea un objeto {{domxref("ShadowRoot")}} en el DOM para el primer `<template>` de un nodo que tenga este atributo con un valor permitido.
    > Si el atributo no está definido o no tiene un valor permitido, o si ya se ha creado una `ShadowRoot` de forma declarativa en el mismo elemento padre, entonces se construye un {{domxref("HTMLTemplateElement")}}.
    > Una vez terminado el análisis, un {{domxref("HTMLTemplateElement")}} ya no se puede convertir en una shadow root, por ejemplo, estableciendo {{domxref("HTMLTemplateElement.shadowRootMode")}}.

    > [!NOTE]
    > Es posible que encuentres el atributo no estándar `shadowroot` en tutoriales y ejemplos antiguos; Chrome lo admitía en las versiones 90 a 110. Desde entonces se ha eliminado y se ha sustituido por el atributo estándar `shadowrootmode`.

- `shadowrootclonable`
  - : Establece en `true` el valor de la propiedad [`clonable`](/es/docs/Web/API/ShadowRoot/clonable) de una [`ShadowRoot`](/es/docs/Web/API/ShadowRoot) creada con este elemento.
    Si se define, al crear un clon del shadow host (el elemento padre de este `<template>`) mediante {{domxref("Node.cloneNode()")}} o {{domxref("Document.importNode()")}}, la copia incluirá una shadow root.

- `shadowrootcustomelementregistry`
  - : Establece en `null` la propiedad [`customElementRegistry`](/es/docs/Web/API/ShadowRoot/customElementRegistry) de una [`ShadowRoot`](/es/docs/Web/API/ShadowRoot) creada mediante este elemento, en lugar de usar el [registro de elementos personalizados](/es/docs/Web/API/Document/customElementRegistry) del documento.
    Esto permite asociar más adelante un {{domxref("CustomElementRegistry")}} con ámbito propio mediante {{domxref("CustomElementRegistry.initialize()")}}.

- `shadowrootdelegatesfocus`
  - : Establece en `true` el valor de la propiedad [`delegatesFocus`](/es/docs/Web/API/ShadowRoot/delegatesFocus) de una [`ShadowRoot`](/es/docs/Web/API/ShadowRoot) creada mediante este elemento.
    Si se define y se selecciona un elemento que no admite el foco dentro del shadow tree, el foco se delega en el primer elemento del árbol que sí lo admita.
    El valor predeterminado es `false`.

- `shadowrootreferencetarget` {{Experimental_Inline}} {{non-standard_inline}}
  - : Establece el valor de la propiedad `referenceTarget` de una [`ShadowRoot`](/es/docs/Web/API/ShadowRoot) creada mediante este elemento. El valor debe ser el ID de un elemento que esté dentro del shadow DOM. Si se define, las referencias al elemento host desde fuera del shadow DOM harán que el elemento de destino referenciado se convierta en el destino efectivo de dicha referencia.

- `shadowrootserializable`
  - : Establece en `true` el valor de la propiedad [`serializable`](/es/docs/Web/API/ShadowRoot/serializable) de una [`ShadowRoot`](/es/docs/Web/API/ShadowRoot) creada mediante este elemento.
    Si se define, la shadow root se puede serializar llamando a los métodos {{DOMxRef('Element.getHTML()')}} o {{DOMxRef('ShadowRoot.getHTML()')}} con el parámetro `options.serializableShadowRoots` establecido en `true`.
    El valor predeterminado es `false`.

- `shadowrootslotassignment` {{experimental_inline}}
  - : Establece la propiedad [`slotAssignment`](/es/docs/Web/API/ShadowRoot/slotAssignment) de una [`ShadowRoot`](/es/docs/Web/API/ShadowRoot) creada mediante este elemento.
    Es el equivalente declarativo de la opción [`slotAssignment`](/es/docs/Web/API/Element/attachShadow#slotassignment) del método {{domxref("Element.attachShadow()")}}.
    - `named`
      - : Los elementos se asignan automáticamente a elementos {{HTMLElement("slot")}} dentro de esta shadow root.
        Es el valor predeterminado.

        Los elementos con el [atributo `slot`](/es/docs/Web/API/Element/slot) se asignan al primer {{htmlelement("slot")}} de la plantilla que tenga el atributo `name` correspondiente.
        Si varios elementos especifican el mismo nombre de slot, todos se añaden al primer slot de la plantilla que tenga ese nombre y se renderizan en el orden en que se declaran.
        Todos los elementos sin nombre (los que no especifican un atributo `slot`) se asignan al slot predeterminado en el orden en que se declaran.
        Este es el primer `<slot>` sin nombre de la plantilla.

    - `manual`
      - : Los elementos se asignan manualmente a elementos slot específicos mediante {{domxref("HTMLSlotElement.assign()")}}.
        No se produce ninguna asignación automática.

## Notas de uso

Este elemento no tiene contenido permitido, ya que todo lo que se anida en su interior en el código fuente HTML no llega a convertirse realmente en hijo del elemento `<template>`. La propiedad {{domxref("Node.childNodes")}} del elemento `<template>` siempre está vacía y solo puedes acceder a ese contenido anidado mediante la propiedad especial {{domxref("HTMLTemplateElement.content", "content")}}.

Si llamas a {{domxref("Node.appendChild()")}} o a métodos similares en el elemento `<template>`, estarás insertando hijos en el propio elemento `<template>`, lo que infringe su modelo de contenido y no actualiza el {{domxref("DocumentFragment")}} que devuelve la propiedad `content`. En cambio, si usas los [métodos de la HTML Sanitizer API](/es/docs/Web/API/HTML_Sanitizer_API), estos sí se aplican correctamente a `content`.

Debido a la forma en que se analiza el elemento `<template>`, todas las etiquetas de apertura y cierre `<html>`, `<head>` y `<body>` que haya dentro de la plantilla son errores de sintaxis y el analizador las ignora, por lo que `<template><head><title>Prueba</title></head></template>` equivale a `<template><title>Prueba</title></template>`.

Hay tres formas principales de usar el elemento `<template>`.

### Fragmento de documento de plantilla

De forma predeterminada, el contenido del elemento no se renderiza.
La interfaz {{domxref("HTMLTemplateElement")}} correspondiente incluye una propiedad estándar {{domxref("HTMLTemplateElement.content", "content")}} (sin un atributo de contenido o de marcado equivalente). Esta propiedad `content` es de solo lectura y almacena un {{domxref("DocumentFragment")}} que contiene el subárbol DOM representado por la plantilla.

Los métodos {{domxref("Node.cloneNode()")}} y {{domxref("Document.importNode()")}} crean una copia de un nodo. La diferencia es que `importNode()` clona el nodo en el contexto del documento desde el que se llama, mientras que `cloneNode()` usa el documento del nodo que se está clonando. El contexto del documento determina el {{domxref("CustomElementRegistry")}} con el que se construyen los elementos personalizados. Por eso, usa `document.importNode()` para clonar el fragmento `content`, de modo que los elementos personalizados descendientes se construyan con las definiciones del documento actual, y no con las del documento independiente al que pertenece el contenido de la plantilla. Para obtener más detalles, consulta los ejemplos de la página de {{domxref("Node.cloneNode()")}}.

Ten en cuenta que no se deben asociar datos al propio contenedor `DocumentFragment`. Consulta el ejemplo [Los datos del DocumentFragment no se clonan](#los_datos_del_documentfragment_no_se_clonan) para obtener más detalles.

### Shadow DOM declarativo

Si el elemento `<template>` contiene el atributo [`shadowrootmode`](#shadowrootmode) con el valor `open` o `closed`, el analizador de HTML genera de inmediato un shadow DOM. En el DOM, el elemento se reemplaza por su contenido envuelto en una {{domxref("ShadowRoot")}}, que se adjunta al elemento padre.
Es el equivalente declarativo de llamar a {{domxref("Element.attachShadow()")}} para adjuntar una shadow root a un elemento.

Si el elemento tiene cualquier otro valor para `shadowrootmode`, o no cuenta con el atributo `shadowrootmode`, el analizador genera un {{domxref("HTMLTemplateElement")}}.
Del mismo modo, si hay varias shadow roots declarativas, solo la primera se reemplaza por una {{domxref("ShadowRoot")}}; las siguientes se analizan como objetos {{domxref("HTMLTemplateElement")}}.

Otros atributos con el prefijo `shadowroot` permiten la personalización declarativa de la `ShadowRoot`, como el control de cómo se asignan los slots.

### Parcheo fuera de orden

> [!NOTE]
> Este caso de uso aún es experimental y su compatibilidad con navegadores es limitada.
> Consulta la tabla de [compatibilidad con navegadores](#compatibilidad_con_navegadores) para saber cuáles lo admiten.

Tradicionalmente, el HTML se entrega en orden y se lee, se procesa y se muestra de arriba abajo. Para cambiar ese orden, puedes ocultar o reorganizar elementos con CSS, o bien actualizar después con JavaScript el DOM que genera el HTML. Sin embargo, muchas páginas se componen de varias partes que pueden estar listas para renderizarse en diferentes momentos, o que pueden ser más importantes para entregar al usuario antes.

El elemento `<template>` permite entregar HTML {{glossary("Out_of_order_patching", "fuera de orden")}}, una técnica que consiste en reemplazar marcadores de {{glossary("processing instruction", "instrucciones de procesamiento")}} por el contenido del elemento `<template>` (también llamada **parcheo**).

Por ejemplo, un marcador de instrucción de procesamiento `<?marker name="my-identifier">` se puede parchear con el contenido de un elemento `<template for="my-identifier">` que llegue mucho más adelante en el HTML. Consulta el ejemplo [Usar `<template for>` para parchear](#usar_template_for_para_parchear).

Además del marcador de instrucción de procesamiento `<?marker>`, se puede usar una pareja `<?start>` y `<?end>` para delimitar contenido provisional (por ejemplo, `<?start name="my-identifier">Cargando...<?end>`), que se muestra hasta que se procesa el `<template for="my-identifier">` y se reemplaza toda la sección. Consulta el ejemplo [Usar `<template for>` para parchear rangos](#usar_template_for_para_parchear_rangos).

Cuando se escriben en HTML, las instrucciones de procesamiento pueden incluir o no el `?` final; si falta, el navegador lo añade al analizar el DOM. Así, tanto `<?start?>` como `<?start>` son válidas y se analizan como `<?start?>`. XML es más estricto y exige el `?` final.

Si el atributo `for` no coincide con el `name` de ninguna instrucción de procesamiento que actúe como marcador, el contenido de `<template>` permanecerá oculto en el DOM y no se usará en ningún parche.

Para evitar que los componentes actualicen partes del DOM ajenas a ellos, los elementos `<template for="...">` solo pueden parchear marcadores que estén dentro del árbol DOM del elemento padre del `<template>`. La única excepción son los elementos `<template>` que son hijos directos del elemento `<body>`: estos también pueden parchear elementos `<head>`, lo que permite actualizar `<title>` y otros elementos de `<head>`.

## Ejemplos

### Generar filas de tabla

Empecemos por la parte HTML del ejemplo.

```html
<table id="producttable">
  <thead>
    <tr>
      <th>Código_UPC</th>
      <th>Nombre_del_producto</th>
    </tr>
  </thead>
  <tbody>
    <!-- opcionalmente, aquí se podrían incluir datos existentes -->
  </tbody>
</table>

<template id="productrow">
  <tr>
    <td class="record"></td>
    <td></td>
  </tr>
</template>
```

Primero tenemos una tabla en la que más adelante insertaremos contenido mediante código JavaScript. A continuación viene la plantilla, que describe la estructura de un fragmento HTML que representa una sola fila de la tabla.

Ahora que la tabla está creada y la plantilla definida, usamos JavaScript para insertar filas en la tabla; cada una se construye tomando la plantilla como base.

```js
// Instancia la tabla con el tbody HTML existente
// y la fila con la plantilla
const tbody = document.querySelector("tbody");
const template = document.querySelector("#productrow");

// Clona la nueva fila e insértala en la tabla
const clone = document.importNode(template.content, true);
let td = clone.querySelectorAll("td");
td[0].textContent = "1235646565";
td[1].textContent = "Cosas";

tbody.appendChild(clone);

// Clona la nueva fila e insértala en la tabla
const clone2 = document.importNode(template.content, true);
td = clone2.querySelectorAll("td");
td[0].textContent = "0384928528";
td[1].textContent = "Frijoles rojos Acme 2";

tbody.appendChild(clone2);
```

El resultado es la tabla HTML original, con dos filas nuevas añadidas mediante JavaScript:

```css hidden
table {
  background: black;
}

table th,
table td {
  background: white;
}
```

{{EmbedLiveSample("Generar filas de tabla", 500, 120)}}

### Implementar un shadow DOM declarativo

En este ejemplo, se incluye al principio del marcado una advertencia de compatibilidad oculta. Más adelante, JavaScript hace que se muestre si el navegador no admite el atributo `shadowrootmode`. A continuación hay dos elementos {{HTMLElement("article")}}, cada uno con elementos {{HTMLElement("style")}} anidados que se comportan de forma distinta. El primer elemento `<style>` es global para todo el documento. El segundo está limitado a la shadow root que se genera en lugar del elemento `<template>` debido a la presencia del atributo `shadowrootmode`.

```html
<p hidden>
  ⛔ Tu navegador aún no admite el atributo <code>shadowrootmode</code>.
</p>
<article>
  <style>
    p {
      padding: 8px;
      background-color: wheat;
    }
  </style>
  <p>Estoy en el DOM.</p>
</article>
<article>
  <template shadowrootmode="open">
    <style>
      p {
        padding: 8px;
        background-color: plum;
      }
    </style>
    <p>Estoy en el shadow DOM.</p>
  </template>
</article>
```

```js
const isShadowRootModeSupported = Object.hasOwn(
  HTMLTemplateElement.prototype,
  "shadowRootMode",
);

document
  .querySelector("p[hidden]")
  .toggleAttribute("hidden", isShadowRootModeSupported);
```

{{EmbedGHLiveSample("dom-examples/shadow-dom/shadowrootmode/scoping.html", "", "120")}}

### Shadow DOM declarativo con delegación del foco

Este ejemplo muestra cómo se aplica `shadowrootdelegatesfocus` a una shadow root creada de forma declarativa y qué efecto tiene en el foco.

El código declara primero una shadow root dentro de un elemento `<div>` mediante el elemento `<template>` con el atributo `shadowrootmode`.
Se muestran tanto un `<div>` que no admite el foco y contiene texto como un elemento `<input>` que sí lo admite.
Además, se usa CSS para aplicar el color azul a los elementos con {{cssxref(":focus")}} y para definir los estilos normales del elemento host.

```html
<div>
  <template shadowrootmode="open">
    <style>
      :host {
        display: block;
        border: 1px dotted black;
        padding: 10px;
        margin: 10px;
      }
      :focus {
        outline: 2px solid blue;
      }
    </style>
    <div>Texto del Shadow DOM en el que puedes hacer clic</div>
    <input type="text" placeholder="Campo de entrada dentro del Shadow DOM" />
  </template>
</div>
```

El segundo bloque de código es idéntico, salvo que define el atributo `shadowrootdelegatesfocus`, que delega el foco al primer elemento que pueda recibirlo dentro del árbol si se selecciona un elemento que no admite el foco.

```html
<div>
  <template shadowrootmode="open" shadowrootdelegatesfocus>
    <style>
      :host {
        display: block;
        border: 1px dotted black;
        padding: 10px;
        margin: 10px;
      }
      :focus {
        outline: 2px solid blue;
      }
    </style>
    <div>Texto del Shadow DOM en el que puedes hacer clic</div>
    <input type="text" placeholder="Campo de entrada dentro del Shadow DOM" />
  </template>
</div>
```

Por último, usamos el siguiente CSS para aplicar un borde rojo al elemento `<div>` padre cuando tiene el foco.

```css
div:focus {
  border: 2px solid red;
}
```

Los resultados se muestran a continuación.
Cuando el HTML se renderiza por primera vez, los elementos no tienen estilos, como se ve en la primera imagen.
En la shadow root que no tiene definido `shadowrootdelegatesfocus`, puedes hacer clic en cualquier lugar salvo en el `<input>` y el foco no cambia (si seleccionas el elemento `<input>`, se verá como en la segunda imagen).

![Captura de pantalla del código sin ningún foco establecido](template_with_no_focus.png)

En la shadow root que sí tiene definido `shadowrootdelegatesfocus`, al hacer clic en el texto (que no admite el foco) se selecciona el elemento `<input>`, ya que es el primer elemento que puede recibir el foco dentro del árbol.
Esto también da el foco al elemento padre, como se muestra a continuación.

![Captura de pantalla del código en la que el elemento tiene el foco](template_with_focus.png)

### Shadow DOM declarativo con asignación de slots con nombre

Este ejemplo muestra cómo asignar elementos a los slots de un shadow DOM en función de su [atributo `slot`](/es/docs/Web/API/Element/slot) (que se compara con el atributo `name` del slot).

#### HTML

Primero, definimos un elemento {{HTMLElement("article")}} que presenta el título, los metadatos y el cuerpo de un artículo.

El artículo contiene un elemento `<template>` que se convertirá en una shadow root debido a la presencia del atributo `shadowrootmode`.
No hace falta definir su atributo `shadowrootslotassignment`, porque la asignación de slots con nombre es la predeterminada.

La plantilla define elementos con slots con nombre para la información de "header" y "meta", y un slot sin nombre para la información de "body".
Los elementos tienen estilos diferentes para que sea fácil distinguirlos.

```html
<article id="host">
  <template shadowrootmode="open" shadowrootslotassignment="named">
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
  </template>

  <p>
    Texto 1 sin atributo slot. Se coloca en el slot predeterminado (sin nombre)
    dentro del div "body".
  </p>
  <span slot="title">Texto para el slot del título</span>
  <span slot="meta">Texto para el slot de metadatos</span>
  <p>
    Texto 2 sin atributo slot. También se coloca en el slot predeterminado (sin
    nombre) dentro del div "body".
  </p>
</article>
```

Dentro del mismo host, debajo de la plantilla, tenemos cuatro elementos para rellenar los slots.
Los elementos {{htmlelement("span")}} tienen atributos `slot` que coinciden con los atributos `name` de los slots de la plantilla, por lo que ocuparán los slots correspondientes.
Los dos elementos {{htmlelement("p")}} no tienen nombre, por lo que ambos se insertan en el `<slot>` sin nombre del elemento "body".

#### Resultados

El siguiente ejemplo debería mostrar el contenido de los slots en las secciones correspondientes.

{{EmbedLiveSample('Shadow DOM declarativo con asignación de slots con nombre','100', '220px')}}

### Shadow DOM declarativo con asignación manual de slots

Este ejemplo muestra cómo asignar elementos a los slots de un shadow DOM mediante la asignación manual de slots.

Con este enfoque, cada elemento debe asignarse manualmente a un slot específico.
No hay asignación predeterminada, así que cualquier slot al que no se asigne nada quedará vacío.

#### HTML

Primero tenemos una advertencia de compatibilidad oculta.
Más adelante, JavaScript hace que se muestre si el navegador no admite el atributo `shadowrootslotassignment`.

```html
<p id="support-warning" hidden>
  ⛔ Tu navegador todavía no admite el atributo
  <code>shadowrootslotassignment</code>.
</p>
```

A continuación, definimos un elemento {{HTMLElement("article")}} que presenta información sobre el título, los metadatos y el cuerpo del artículo.
Este contiene un elemento `<template>` que se convertirá en una shadow root debido a la presencia del atributo `shadowrootmode`, y que usará la asignación manual de slots porque tiene definido `shadowrootslotassignment="manual"`.

La plantilla define elementos con slots para la información de "header", "meta" y "body", a los que se puede hacer referencia por separado mediante su atributo `id`.
Cada elemento tiene un estilo distinto para que sea fácil diferenciarlos.

```html
<article id="host">
  <template shadowrootmode="open" shadowrootslotassignment="manual">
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
  </template>

  <span id="text_title">Texto para el slot del título</span>
  <span id="text_meta">Texto para el slot de metadatos</span>
  <p id="text_body_1">Texto 1 para el slot del cuerpo.</p>
  <p id="text_body_2">Texto 2 para el slot del cuerpo.</p>
</article>
```

Dentro del mismo host, debajo de la plantilla, tenemos cuatro elementos para rellenar los slots.
También se identifican mediante su id.

#### JavaScript

A continuación se muestra el código JavaScript para la asignación manual de slots.
El código obtiene primero los slots de la shadow root, después el texto que se va a insertar y, por último, asigna el texto a cada slot.
Ten en cuenta que solo puedes asignar un nodo una vez a un slot determinado y que, si asignas varios nodos a un mismo slot con {{domxref("HTMLSlotElement.assign()")}}, el orden en que los especificas determina el orden en que se añaden.

```js
const host = document.querySelector("#host");
const shadow = host.shadowRoot;

// 1. Localiza tus slots
const titleSlot = shadow.querySelector("#titleSlot");
const metaSlot = shadow.querySelector("#metaSlot");
const bodySlot = shadow.querySelector("#bodySlot");

// 2. Localiza los elementos que irán en los slots
const body1Text = document.querySelector("#text_body_1");
const body2Text = document.querySelector("#text_body_2");
const titleText = document.querySelector("#text_title");
const metaText = document.querySelector("#text_meta");

// 3. Asígnalos manualmente
titleSlot.assign(titleText);
metaSlot.assign(metaText);
bodySlot.assign(body2Text, body1Text);
```

El código muestra la advertencia de compatibilidad oculta si no se admite la asignación de slots.

```js
const isShadowRootSlotAssignmentSupported = Object.hasOwn(
  HTMLTemplateElement.prototype,
  "shadowRootSlotAssignment",
);

document
  .querySelector("p[hidden]")
  .toggleAttribute("hidden", isShadowRootSlotAssignmentSupported);
```

#### Resultados

El siguiente ejemplo debería mostrar el contenido de los slots en las secciones correspondientes.

{{EmbedLiveSample('Shadow DOM declarativo con asignación manual de slots','100', '220px')}}

> [!NOTE]
> Si no se admite el atributo `shadowrootslotassignment`, se muestra una nota de advertencia y el navegador usa la asignación `named`.
> Sin embargo, como ni los slots ni los elementos que se van a insertar tienen nombre, todos los elementos se insertarán en el slot del título (porque es el primer slot sin nombre y, por tanto, el slot "predeterminado").

### Los datos del DocumentFragment no se clonan

Cuando se pasa un valor {{domxref("DocumentFragment")}}, {{domxref("Node.appendChild")}} y otros métodos similares solo mueven los _nodos hijos_ de ese valor al nodo de destino. Por eso suele ser preferible asociar los manejadores de eventos a los hijos de un `DocumentFragment`, en lugar de al propio `DocumentFragment`.

Observa el siguiente código HTML y JavaScript:

#### HTML

```html
<div id="container"></div>

<template id="template">
  <div>Haz clic</div>
</template>
```

#### JavaScript

```js
const container = document.getElementById("container");
const template = document.getElementById("template");

function clickHandler(event) {
  event.target.append(" — Has hecho clic en este div");
}

const firstClone = document.importNode(template.content, true);
firstClone.addEventListener("click", clickHandler);
container.appendChild(firstClone);

const secondClone = document.importNode(template.content, true);
secondClone.children[0].addEventListener("click", clickHandler);
container.appendChild(secondClone);
```

#### Resultado

Dado que `firstClone` es un `DocumentFragment`, solo sus elementos hijos se añaden a `container` cuando se llama a `appendChild`; los manejadores de eventos de `firstClone` no se copian. Por el contrario, dado que se añade un manejador de eventos al primer _nodo hijo_ de `secondClone`, dicho manejador se copia cuando se llama a `appendChild`, y al hacer clic en él funciona como se esperaría.

{{EmbedLiveSample('Los datos del DocumentFragment no se clonan')}}

### Usar `<template for>` para parchear

Este ejemplo usa la instrucción de procesamiento `<?marker name="placeholder">` como marcador de posición y, posteriormente, completa el contenido mediante `<template for="placeholder">`.

```html-nolint
<body>
  <div>
    <?marker name="placeholder">
  </div>
  ...
  <template for="placeholder">Lorem Ipsum...</template>
  ...
</body>
```

Inicialmente, esto hace que se renderice un `<div>` vacío. Una vez que se analiza y procesa el elemento `<template>`, se actualiza de la siguiente manera:

```html-nolint
  <div>
    Lorem Ipsum...
  </div>
```

### Usar `<template for>` para parchear rangos

Este ejemplo usa las instrucciones de procesamiento `<?start>` y `<?end>` para delimitar un contenido provisional, el cual se muestra inicialmente y luego se reemplaza por el contenido de `<template for>`.

```html-nolint
<body>
  <div>
    <?start name="placeholder">
    Cargando...
    <?end>
  </div>
  ...
  <template for="placeholder">Lorem Ipsum...</template>
  ...
</body>
```

Al principio, el `<div>` se renderiza con el contenido provisional `Cargando...`. Una vez que se analiza y procesa el `<template>`, se actualiza de la siguiente manera:

```html-nolint
  <div>
    Lorem Ipsum...
  </div>
```

Este ejemplo también ilustra que las instrucciones de procesamiento no admiten hijos ni anidamiento. Las instrucciones `<?start>` y `<?end>`, aunque están vinculadas por su relación con `<template for>`, son [nodos](/es/docs/Web/API/Node) independientes y no etiquetas de apertura y cierre. Por tanto, no contienen como hijo el contenido `Cargando...` (como lo demuestra la falta de sangría).

### Usar `<template for>` para parchear elementos `<head>`

Este ejemplo muestra que los elementos `<template for>` que son hijos directos del elemento `<body>` pueden parchear marcadores de `<head>`.

```html-nolint
<head>
  ...
  <?start name="title"><title>Cargando...</title><?end>
  <?start name="meta-description"><meta name="description" contents="Cargando..."><?end>
  ...
</head>
<body>
  ...
  <template for="title"><title>El título real de la página</title></template>
  <template for="meta-description"><meta name="description" contents="Esta es una descripción significativa..."></template>
  ...
</body>
```

Una vez analizados los elementos `<template>`, el resultado es el siguiente:

```html-nolint
<head>
  ...
  <title>El título real de la página</title>
  <meta name="description" contents="Esta es una descripción significativa...">
  ...
</head>
<body>
  ...
</body>
```

### Incluir marcadores en `<template for>` para volver a parchear el contenido más adelante

También puedes insertar marcadores dentro de los elementos `<template for>` para crear nuevos marcadores de posición que permitan parchear el mismo contenido varias veces. Puedes reutilizar atributos `name` existentes.

Por ejemplo, si estás creando una {{glossary("SPA", "aplicación de una sola página (SPA)")}} con `<template for>`, quizá quieras que el `<title>` se pueda parchear en cada cambio de ruta, algo que podrías lograr de la siguiente manera:

```html-nolint
<head>
  ...
  <?start name="title">
  <title>Cargando...</title>
  <?end>
  ...
</head>
<body>
  ...
  <template for="title"><?start name="title"><title>El título real de la página</title><?end></template>
  ...
</body>
```

Una vez analizado el elemento `<template>`, el resultado será el siguiente:

```html-nolint
<head>
  ...
  <?start name="title"><title>El título real de la página</title><?end>
  ...
</head>
<body>
  ...
</body>
```

Más adelante, se podría insertar un nuevo `<template for="title">` en el DOM para reemplazar el `<title>` otra vez.

## Resumen técnico

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">
        <a href="/es/docs/Web/HTML/Guides/Content_categories"
          >Categorías de contenido</a
        >
      </th>
      <td>
        <a href="/es/docs/Web/HTML/Guides/Content_categories#contenido_de_metadatos"
          >Contenido de metadatos</a
        >,
        <a href="/es/docs/Web/HTML/Guides/Content_categories#contenido_de_flujo"
          >contenido de flujo</a
        >,
        <a href="/es/docs/Web/HTML/Guides/Content_categories#contenido_de_frase"
          >contenido de frase</a
        >,
        <a
          href="/es/docs/Web/HTML/Guides/Content_categories#elementos_de_soporte_de_scripts"
          >elemento de soporte de scripts</a
        >
      </td>
    </tr>
    <tr>
      <th scope="row">Contenido permitido</th>
      <td>Ninguno (véase <a href="#notas_de_uso">Notas de uso</a>)</td>
    </tr>
    <tr>
      <th scope="row">Omisión de etiquetas</th>
      <td>Ninguna; tanto la etiqueta de apertura como la de cierre son obligatorias.</td>
    </tr>
    <tr>
      <th scope="row">Elementos padre permitidos</th>
      <td>
        Cualquier elemento que admita
        <a href="/es/docs/Web/HTML/Guides/Content_categories#contenido_de_metadatos"
          >contenido de metadatos</a
        >,
        <a href="/es/docs/Web/HTML/Guides/Content_categories#contenido_de_frase"
          >contenido de frase</a
        > o
        <a
          href="/es/docs/Web/HTML/Guides/Content_categories#elementos_de_soporte_de_scripts"
          >elementos de soporte de scripts</a
        >. También se permite como hijo de un elemento {{HTMLElement("colgroup")}}
        que <em>no</em> tenga el atributo
        <a href="/es/docs/Web/HTML/Reference/Elements/colgroup#span"><code>span</code></a>.
      </td>
    </tr>
    <tr>
      <th scope="row">Rol ARIA implícito</th>
      <td>
        <a href="https://w3c.github.io/html-aria/#dfn-no-corresponding-role"
          >Ningún rol correspondiente</a
        >
      </td>
    </tr>
    <tr>
      <th scope="row">Roles ARIA permitidos</th>
      <td>No se permite ningún <code>role</code></td>
    </tr>
    <tr>
      <th scope="row">Interfaz del DOM</th>
      <td>{{domxref("HTMLTemplateElement")}}</td>
    </tr>
  </tbody>
</table>

## Especificaciones

{{Specifications}}

## Compatibilidad con navegadores

{{Compat}}

## Véase también

- Atributos HTML [`part`](/es/docs/Web/HTML/Reference/Global_attributes/part) y [`exportparts`](/es/docs/Web/HTML/Reference/Global_attributes/exportparts)
- Elemento HTML {{HTMLElement("slot")}}
- Pseudoclases CSS {{CSSXref(":has-slotted")}}, {{CSSXref(":host")}}, {{CSSXref(":host_function", ":host()")}} y {{CSSXref(":host-context", ":host-context()")}}
- Pseudoelementos CSS {{CSSXref("::part")}} y {{CSSXref("::slotted")}}
- Interfaz [`ShadowRoot`](/es/docs/Web/API/ShadowRoot)
- [Usar plantillas y slots](/es/docs/Web/API/Web_components/Using_templates_and_slots)
- Módulo [CSS scoping](/es/docs/Web/CSS/Guides/Scoping)
- [Shadow DOM declarativo (con HTML)](/es/docs/Web/API/Web_components/Using_shadow_DOM#de_forma_declarativa_con_html) en _Usar shadow DOM_
- [Shadow DOM declarativo](https://web.dev/articles/declarative-shadow-dom?hl=es-419) en web.dev (2023)
