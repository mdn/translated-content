---
title: Web Components
slug: Web/API/Web_components
l10n:
  sourceCommit: f81527232ae480626f8cec10a7d2775a698be30a
---

{{DefaultAPISidebar("Web Components")}}

Web Components es un conjunto de diferentes tecnologías que te permiten crear elementos personalizados reutilizables —con su funcionalidad encapsulada y aislada del resto de tu código— y utilizarlos en tus aplicaciones web.

## Conceptos y uso

Como desarrolladores, todos sabemos que reutilizar código tanto como sea posible es una buena idea. Tradicionalmente, esto no ha resultado tan sencillo con las estructuras de marcado personalizadas: piensa en el HTML complejo (y en los estilos y scripts asociados) que a veces has tenido que escribir para renderizar controles de interfaz de usuario personalizados, y en cómo usarlos varias veces puede convertir tu página en un caos si no tienes cuidado.

Web Components busca resolver este tipo de problemas. Consta de tres tecnologías principales que se pueden usar juntas para crear elementos personalizados versátiles con funcionalidad encapsulada, que pueden reutilizarse con menos riesgo de conflictos de nombres y de estilos:

- **Elementos personalizados**
  - : Un conjunto de API de JavaScript que te permiten definir elementos personalizados y su comportamiento, y que luego puedes usar como desees en tu interfaz de usuario.
- **Shadow DOM**
  - : Un mecanismo para adjuntar a un elemento un árbol DOM "shadow" encapsulado, ya sea de forma imperativa mediante las API de JavaScript o de forma declarativa en HTML.
    Esto te permite mantener privadas las características de un elemento, de modo que sus estilos y sus ID no entren en conflicto con otras partes del documento.
- **Plantillas HTML**
  - : Los elementos {{HTMLElement("template")}} y {{HTMLElement("slot")}} te permiten escribir plantillas de marcado que no se muestran en la página renderizada. Estas plantillas se pueden reutilizar luego varias veces como base de la estructura de un elemento personalizado.

El enfoque básico para implementar un componente web suele ser el siguiente:

1. Crea una clase en la que especifiques la funcionalidad de tu componente web, usando la sintaxis de [clases](/es/docs/Web/JavaScript/Reference/Classes).
2. Registra tu nuevo elemento personalizado con el método {{domxref("CustomElementRegistry.define()")}}, al que le pasas el nombre del elemento que se va a definir, la clase o función en la que se especifica su funcionalidad y, opcionalmente, el elemento del que hereda. Puedes registrarlo en el registro global, a través de {{domxref("Window.customElements")}}, o crear un [registro con ámbito](/es/docs/Web/API/Web_components/Using_custom_elements#registros_de_elementos_personalizados_con_ámbito) con el constructor {{domxref("CustomElementRegistry.CustomElementRegistry()", "CustomElementRegistry()")}} para evitar conflictos de nombres entre componentes.
3. Si es necesario, adjunta un shadow DOM al elemento personalizado mediante el método {{domxref("Element.attachShadow()")}}. Añade al shadow DOM elementos hijos, detectores de eventos, etc., con los métodos habituales del DOM.
4. Si es necesario, define una plantilla HTML usando {{htmlelement("template")}} y {{htmlelement("slot")}}. De nuevo, usa los métodos habituales del DOM para clonar la plantilla y adjuntarla a tu shadow DOM.
5. Usa tu elemento personalizado donde quieras en tu página, igual que cualquier otro elemento HTML.

## Referencia

### Elementos personalizados

- {{domxref("CustomElementRegistry")}}
  - : Contiene funcionalidad relacionada con elementos personalizados, sobre todo el método {{domxref("CustomElementRegistry.define()")}}, que se usa para registrar elementos personalizados nuevos y poder emplearlos después en tu documento. El constructor {{domxref("CustomElementRegistry.CustomElementRegistry()", "CustomElementRegistry()")}} permite crear registros con ámbito, y el método {{domxref("CustomElementRegistry.initialize()")}} asocia un registro con ámbito a un subárbol del DOM.
- {{domxref("Window.customElements")}}
  - : Devuelve una referencia al objeto global `CustomElementRegistry`.
- {{domxref("Document.customElementRegistry")}}
  - : El {{domxref("CustomElementRegistry")}} asociado al documento.
- {{domxref("Element.customElementRegistry")}}
  - : El {{domxref("CustomElementRegistry")}} asociado al elemento.
- [Callbacks del ciclo de vida](/es/docs/Web/API/Web_components/Using_custom_elements#callbacks_del_ciclo_de_vida_del_elemento_personalizado)
  - : Funciones callback especiales definidas dentro de la definición de clase del elemento personalizado, que afectan a su comportamiento:
    - `connectedCallback()`
      - : Se invoca cuando el elemento personalizado se conecta por primera vez al DOM del documento.
    - `disconnectedCallback()`
      - : Se invoca cuando el elemento personalizado se desconecta del DOM del documento.
    - `adoptedCallback()`
      - : Se invoca cuando el elemento personalizado se mueve a un documento nuevo.
    - `attributeChangedCallback()`
      - : Se invoca cuando uno de los atributos del elemento personalizado se añade, se elimina o se modifica.

- Extensiones para crear elementos integrados personalizados
  - : Se definen las siguientes extensiones:
    - El atributo HTML global [`is`](/es/docs/Web/HTML/Reference/Global_attributes/is)
      - : Permite especificar que un elemento HTML estándar debe comportarse como un elemento integrado personalizado registrado.
    - La opción "is" del método {{domxref("Document.createElement()")}}
      - : Permite crear una instancia de un elemento HTML estándar que se comporta como un elemento integrado personalizado registrado concreto.

- Pseudoclases CSS
  - : Pseudoclases relacionadas específicamente con los elementos personalizados:
    - {{cssxref(":defined")}}
      - : Coincide con cualquier elemento que esté definido, tanto los elementos integrados como los elementos personalizados definidos con `CustomElementRegistry.define()`.
    - {{cssxref(":host")}}
      - : Selecciona el shadow host del [shadow DOM](/es/docs/Web/API/Web_components/Using_shadow_DOM) que contiene el CSS en el que se usa.
    - {{cssxref(":host", ":host()")}}
      - : Selecciona el shadow host del [shadow DOM](/es/docs/Web/API/Web_components/Using_shadow_DOM) que contiene el CSS en el que se usa (para poder seleccionar un elemento personalizado desde dentro de su shadow DOM), pero solo si el selector que se pasa como parámetro de la función coincide con el shadow host.
    - {{cssxref(":host-context", ":host-context()")}}
      - : Selecciona el shadow host del [shadow DOM](/es/docs/Web/API/Web_components/Using_shadow_DOM) que contiene el CSS en el que se usa (para poder seleccionar un elemento personalizado desde dentro de su shadow DOM), pero solo si el selector que se pasa como parámetro de la función coincide con algún ancestro del shadow host en el lugar que este ocupa dentro de la jerarquía del DOM.
    - {{CSSxRef(":state",":state()")}}
      - : Coincide con los elementos personalizados que se encuentran en un estado personalizado especificado.
        Más concretamente, coincide con los elementos personalizados anónimos en los que el estado especificado está presente en el {{domxref("CustomStateSet")}} del elemento.

- Pseudoelementos CSS
  - : Pseudoelementos relacionados específicamente con los elementos personalizados:
    - {{cssxref("::part")}}
      - : Representa cualquier elemento dentro de un [shadow tree](/es/docs/Web/API/Web_components/Using_shadow_DOM) que tenga un atributo [`part`](/es/docs/Web/HTML/Reference/Global_attributes/part) coincidente.

### Shadow DOM

- {{domxref("ShadowRoot")}}
  - : Representa el nodo raíz de un subárbol del shadow DOM.
- {{domxref("ShadowRoot.customElementRegistry")}}
  - : El {{domxref("CustomElementRegistry")}} asociado al shadow root. Se puede establecer mediante la opción `customElementRegistry` de {{domxref("Element.attachShadow()")}} o, más adelante, con {{domxref("CustomElementRegistry.initialize()")}}.
- Extensiones de {{domxref("Element")}}
  - : Extensiones de la interfaz `Element` relacionadas con el shadow DOM:
    - El método {{domxref("Element.attachShadow()")}} adjunta un árbol del shadow DOM al elemento especificado.
    - La propiedad {{domxref("Element.shadowRoot")}} devuelve el shadow root asociado al elemento especificado, o `null` si no hay ningún shadow root asociado.

- Adiciones relevantes a {{domxref("Node")}}
  - : Adiciones a la interfaz `Node` relevantes para el shadow DOM:
    - El método {{domxref("Node.getRootNode()")}} devuelve la raíz del objeto de contexto, que opcionalmente incluye el shadow root si está disponible.
    - La propiedad {{domxref("Node.isConnected")}} devuelve un booleano que indica si el nodo está conectado (directa o indirectamente) al objeto de contexto, por ejemplo, el objeto {{domxref("Document")}} en el caso del DOM normal, o el {{domxref("ShadowRoot")}} en el caso de un shadow DOM.

- Extensiones de {{domxref("Event")}}
  - : Extensiones de la interfaz `Event` relacionadas con el shadow DOM:
    - {{domxref("Event.composed")}}
      - : Devuelve `true` si el evento se propagará a través del límite del shadow DOM hacia el DOM estándar y `false` en caso contrario.
    - {{domxref("Event.composedPath")}}
      - : Devuelve la ruta del evento (los objetos en los que se invocarán los detectores de eventos). No incluye los nodos de los shadow trees si el shadow root se creó con {{domxref("ShadowRoot.mode")}} cerrado.

### Plantillas HTML

- {{htmlelement("template")}}
  - : Contiene un fragmento de HTML que no se renderiza cuando se carga inicialmente el documento que lo contiene, pero que se puede mostrar en tiempo de ejecución con JavaScript; se usa principalmente como base de la estructura de los elementos personalizados. La interfaz DOM asociada es {{domxref("HTMLTemplateElement")}}.
- {{htmlelement("slot")}}
  - : Un marcador de posición dentro de un componente web que puedes rellenar con tu propio marcado, lo que te permite crear árboles DOM separados y presentarlos juntos. La interfaz DOM asociada es {{domxref("HTMLSlotElement")}}.
- El atributo HTML global [`slot`](/es/docs/Web/HTML/Reference/Global_attributes/slot)
  - : Asigna a un elemento un slot de un shadow tree del shadow DOM.
- {{domxref("Element.assignedSlot")}}
  - : Un atributo de solo lectura que devuelve una referencia al {{htmlelement("slot")}} en el que se inserta este elemento.
- {{domxref("Text.assignedSlot")}}
  - : Un atributo de solo lectura que devuelve una referencia al {{htmlelement("slot")}} en el que se inserta este nodo de texto.
- Extensiones de {{domxref("Element")}}
  - : Extensiones de la interfaz `Element` relacionadas con los slots:
    - {{domxref("Element.slot")}}
      - : Devuelve el nombre del slot del shadow DOM asociado al elemento.

- Pseudoelementos CSS
  - : Pseudoelementos relacionados específicamente con los slots:
    - {{cssxref("::slotted")}}
      - : Coincide con cualquier contenido que se inserta en un slot.

- El evento {{domxref("HTMLSlotElement/slotchange_event", "slotchange")}}
  - : Se dispara en una instancia de {{domxref("HTMLSlotElement")}} (un elemento {{htmlelement("slot")}}) cuando cambia el nodo o los nodos contenidos en ese slot.

## Guías

- [Usar elementos personalizados](/es/docs/Web/API/Web_components/Using_custom_elements)
  - : Una guía que muestra cómo usar las funcionalidades de los elementos personalizados para crear componentes web sencillos y que también examina los callbacks del ciclo de vida y otras funcionalidades más avanzadas.
- [Usar shadow DOM](/es/docs/Web/API/Web_components/Using_shadow_DOM)
  - : Una guía que examina los fundamentos del shadow DOM y muestra cómo adjuntar un shadow DOM a un elemento, añadir contenido al árbol del shadow DOM, aplicarle estilos y más.
- [Usar plantillas y slots](/es/docs/Web/API/Web_components/Using_templates_and_slots)
  - : Una guía que muestra cómo definir una estructura HTML reutilizable mediante los elementos {{htmlelement("template")}} y {{htmlelement("slot")}} y cómo usar luego esa estructura dentro de tus componentes web.

## Ejemplos

Estamos creando una serie de ejemplos en nuestro repositorio de GitHub [web-components-examples](https://github.com/mdn/web-components-examples). Con el tiempo se irán añadiendo más.

## Especificaciones

{{Specifications}}

## Compatibilidad con navegadores

{{Compat}}
