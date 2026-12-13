---
title: Usar elementos personalizados
slug: Web/API/Web_components/Using_custom_elements
l10n:
  sourceCommit: ce12c10364f35c64184dec44be85537b7e10d91f
---

{{DefaultAPISidebar("Web Components")}}

Una de las características clave de los componentes web es la capacidad de crear _elementos personalizados_: es decir, elementos HTML con un comportamiento definido por el desarrollador web, que amplían el conjunto de elementos disponibles en el navegador.

Este artículo presenta los elementos personalizados y repasa algunos ejemplos.

## Tipos de elementos personalizados

Hay dos tipos de elementos personalizados:

- Los **elementos personalizados autónomos** heredan de la clase base de elementos HTML {{domxref("HTMLElement")}}. Tendrás que implementar su comportamiento desde cero.

- Los **elementos integrados personalizados** heredan de elementos HTML estándar, como {{domxref("HTMLImageElement")}} o {{domxref("HTMLParagraphElement")}}. Su implementación amplía el comportamiento de ciertas instancias del elemento estándar.

  > [!NOTE]
  > Safari no tiene previsto admitir los elementos integrados personalizados. Consulta el [atributo `is`](/es/docs/Web/HTML/Reference/Global_attributes/is) para obtener más información.

Para ambos tipos de elementos personalizados, los pasos básicos para crearlos y usarlos son los mismos:

- Primero, [implementa su comportamiento](#implementar_un_elemento_personalizado) definiendo una clase de JavaScript.
- Después, [registra el elemento personalizado](#registrar_un_elemento_personalizado) en la página actual. También puedes crear [registros con ámbito](#registros_de_elementos_personalizados_con_ámbito) para limitar las definiciones a un subárbol específico del DOM.
- Por último, puedes [usar el elemento personalizado](#usar_un_elemento_personalizado) en tu código HTML o JavaScript.

## Implementar un elemento personalizado

Un elemento personalizado se implementa como una [clase](/es/docs/Web/JavaScript/Reference/Classes) que extiende {{domxref("HTMLElement")}} (en el caso de los elementos autónomos) o la interfaz que quieras personalizar (en el caso de los elementos integrados personalizados). Tú no llamas a esta clase, lo hace el navegador. Justo después de definir la clase, debes [registrar](#registrar_un_elemento_personalizado) el elemento personalizado para poder crear instancias de él con las prácticas estándar del DOM, como escribir el elemento en el marcado HTML, llamar a {{domxref("document.createElement()")}}, etc.

Esta es la implementación de un elemento personalizado mínimo que personaliza el elemento {{HTMLElement("p")}}:

```js
class WordCount extends HTMLParagraphElement {
  constructor() {
    super();
  }
  // La funcionalidad del elemento se escribe aquí
}
```

Esta es la implementación de un elemento personalizado autónomo mínimo:

```js
class PopupInfo extends HTMLElement {
  constructor() {
    super();
  }
  // La funcionalidad del elemento se escribe aquí
}
```

En el [constructor](/es/docs/Web/JavaScript/Reference/Classes/constructor) de la clase puedes establecer el estado inicial y los valores predeterminados, registrar detectores de eventos y, quizá, crear un shadow root. En este punto, no debes inspeccionar los atributos ni los hijos del elemento, ni añadir atributos o hijos nuevos. Consulta [Requisitos de los constructores y las reacciones de los elementos personalizados](https://html.spec.whatwg.org/multipage/custom-elements.html#custom-element-conformance) para ver el conjunto completo de requisitos.

### Callbacks del ciclo de vida del elemento personalizado

Una vez registrado tu elemento personalizado, el navegador llamará a determinados métodos de tu clase cuando el código de la página interactúe con él de ciertas maneras. Si proporcionas una implementación de estos métodos, que la especificación llama _callbacks del ciclo de vida_, puedes ejecutar código en respuesta a esos eventos.

Los callbacks del ciclo de vida de un elemento personalizado incluyen:

- `connectedCallback()`: se llama cada vez que el elemento se añade al documento. La especificación recomienda que, siempre que sea posible, la configuración del elemento personalizado se implemente en este callback en lugar de en el constructor.
- `disconnectedCallback()`: se llama cada vez que el elemento se elimina del documento.
- `connectedMoveCallback()`: si está definido, se llama _en lugar de_ `connectedCallback()` y `disconnectedCallback()` cada vez que el elemento se mueve a otro lugar del DOM mediante {{domxref("Element.moveBefore()")}}. Úsalo para evitar que se ejecute el código de inicialización o limpieza de los callbacks `connectedCallback()` y `disconnectedCallback()` cuando en realidad no se está añadiendo el elemento al DOM ni eliminándolo de él. Consulta [Callbacks del ciclo de vida y movimientos que preservan el estado](#callbacks_del_ciclo_de_vida_y_movimientos_que_preservan_el_estado) para obtener más detalles.
- `adoptedCallback()`: se llama cada vez que el elemento se mueve a un documento nuevo.
- `attributeChangedCallback()`: se llama cuando los atributos se modifican, añaden, eliminan o reemplazan. Consulta [Responder a los cambios en los atributos](#responder_a_los_cambios_en_los_atributos) para obtener más detalles sobre este callback.

Este es un elemento personalizado mínimo que muestra en la consola estos eventos del ciclo de vida:

```js
// Crear una clase para el elemento
class MyCustomElement extends HTMLElement {
  static observedAttributes = ["color", "size"];

  constructor() {
    // Llamar siempre a super primero en el constructor
    super();
  }

  connectedCallback() {
    console.log("Elemento personalizado añadido a la página.");
  }

  disconnectedCallback() {
    console.log("Elemento personalizado eliminado de la página.");
  }

  connectedMoveCallback() {
    console.log("Elemento personalizado movido con moveBefore()");
  }

  adoptedCallback() {
    console.log("Elemento personalizado movido a una nueva página.");
  }

  attributeChangedCallback(name, oldValue, newValue) {
    console.log(`El atributo ${name} ha cambiado.`);
  }
}

customElements.define("my-custom-element", MyCustomElement);
```

#### Callbacks del ciclo de vida y movimientos que preservan el estado

La posición de un elemento personalizado en el DOM se puede manipular igual que la de cualquier elemento HTML estándar, pero hay efectos secundarios en el ciclo de vida que conviene tener en cuenta.

Cada vez que se mueve un elemento personalizado (mediante métodos como {{domxref("Element.moveBefore()")}} o {{domxref("Node.insertBefore()")}}), se disparan los callbacks del ciclo de vida `disconnectedCallback()` y `connectedCallback()`, porque el elemento se desconecta del DOM y se vuelve a conectar a él.

Puede que este sea el comportamiento que buscas. Sin embargo, como estos callbacks suelen usarse para implementar el código de inicialización o limpieza que debe ejecutarse al principio o al final del ciclo de vida del elemento, ejecutarlos cuando el elemento se mueve (en lugar de eliminarse o insertarse) puede causar problemas con su estado. Por ejemplo, podrías eliminar datos almacenados que el elemento aún necesita.

Si quieres preservar el estado del elemento, define un callback del ciclo de vida `connectedMoveCallback()` dentro de la clase del elemento y usa después el método {{domxref("Element.moveBefore()")}} para moverlo (en lugar de métodos similares como {{domxref("Node.insertBefore()")}}). Así se ejecuta `connectedMoveCallback()` en lugar de `connectedCallback()` y `disconnectedCallback()`.

Puedes añadir un `connectedMoveCallback()` vacío para evitar que se ejecuten los otros dos callbacks, o incluir lógica personalizada para gestionar el movimiento:

```js
class MyComponent {
  // ...
  connectedMoveCallback() {
    console.log(
      "Aquí va la lógica personalizada para gestionar el movimiento.",
    );
  }
  // ...
}
```

## Registrar un elemento personalizado

Para que un elemento personalizado esté disponible en una página, llama al método {{domxref("CustomElementRegistry.define()", "define()")}} de {{domxref("Window.customElements")}}.

El método `define()` recibe los siguientes argumentos:

- `name`
  - : El nombre del elemento. Debe empezar por una letra minúscula, contener un guion y cumplir algunas otras reglas que se enumeran en la [definición de nombre válido](https://html.spec.whatwg.org/multipage/custom-elements.html#valid-custom-element-name) de la especificación.
- `constructor`
  - : La función constructora del elemento personalizado.
- `options`
  - : Solo se incluye para los elementos integrados personalizados. Es un objeto que contiene una única propiedad, `extends`, que es una cadena que indica el nombre del elemento integrado que se va a extender.

Por ejemplo, este código registra el elemento integrado personalizado `WordCount`:

```js
customElements.define("word-count", WordCount, { extends: "p" });
```

Este código registra el elemento personalizado autónomo `PopupInfo`:

```js
customElements.define("popup-info", PopupInfo);
```

## Usar un elemento personalizado

Una vez que has definido y registrado un elemento personalizado, puedes usarlo en tu código.

Para usar un elemento integrado personalizado, emplea el elemento integrado, pero con el nombre personalizado como valor del atributo [`is`](/es/docs/Web/HTML/Reference/Global_attributes/is):

```html
<p is="word-count"></p>
```

Para usar un elemento personalizado autónomo, escribe su nombre personalizado igual que harías con cualquier elemento HTML integrado:

```html
<popup-info>
  <!-- contenido del elemento -->
</popup-info>
```

## Registros de elementos personalizados con ámbito

Los ejemplos anteriores registran los elementos personalizados en el {{domxref("CustomElementRegistry")}} global, al que se accede mediante {{domxref("Window.customElements")}}. Esto significa que cada nombre de elemento personalizado que registres debe ser único a nivel global en toda la página. A medida que las aplicaciones crecen y empiezan a combinar componentes de varias bibliotecas, las colisiones de nombres globales pueden convertirse en un problema: si dos bibliotecas intentan definir `<my-button>`, una de ellas fallará.

Los **registros de elementos personalizados con ámbito** resuelven este problema al permitirte crear un registro independiente cuyas definiciones solo se aplican a un subárbol específico del DOM, como un {{domxref("ShadowRoot")}}. Cada shadow tree puede usar su propio registro con sus propias definiciones, aunque haya nombres de elementos que coincidan.

### Crear un registro con ámbito

Crea un registro con ámbito mediante el constructor {{domxref("CustomElementRegistry.CustomElementRegistry()", "CustomElementRegistry()")}} y registra elementos en él con {{domxref("CustomElementRegistry.define()", "define()")}}, igual que en el registro global:

```js
const myRegistry = new CustomElementRegistry();

myRegistry.define(
  "my-element",
  class extends HTMLElement {
    connectedCallback() {
      this.textContent = "¡Hola desde el registro con ámbito!";
    }
  },
);
```

> [!NOTE]
> Los registros con ámbito no admiten la opción `extends` en `define()` (para crear [elementos integrados personalizados](#tipos_de_elementos_personalizados)). Si intentas usar `extends` con un registro con ámbito, se lanza una {{domxref("DOMException")}} de tipo `NotSupportedError`.

### Asociar un registro con ámbito a un shadow root

Una forma de usar un registro con ámbito es pasárselo a {{domxref("Element.attachShadow()")}} mediante la opción `customElementRegistry`. Los elementos analizados o creados dentro de ese shadow tree usarán entonces las definiciones del registro con ámbito en lugar de las globales:

```js
const host = document.createElement("div");
document.body.appendChild(host);

const shadow = host.attachShadow({
  mode: "open",
  customElementRegistry: myRegistry,
});

// <my-element> se actualiza con la definición de myRegistry
shadow.innerHTML = "<my-element></my-element>";
```

También puedes asociar un registro con ámbito después de crear el shadow root llamando a {{domxref("CustomElementRegistry.initialize()", "initialize()")}}. Esto resulta útil cuando necesitas configurar primero la estructura del DOM y asociar el registro más tarde:

```js
const shadow = host.attachShadow({
  mode: "open",
  customElementRegistry: null, // aún no hay registro
});
shadow.innerHTML = "<my-element></my-element>";

// Más adelante, asocia el registro con ámbito y actualiza los elementos
myRegistry.initialize(shadow);
```

### Shadow DOM declarativo con un registro con ámbito

Para el [shadow DOM declarativo](/es/docs/Web/API/Web_components/Using_shadow_DOM#de_forma_declarativa_con_html), puedes usar el atributo `shadowrootcustomelementregistry` en un elemento {{HTMLElement("template")}}. Esto le indica al analizador de HTML que deje el {{domxref("ShadowRoot.customElementRegistry", "customElementRegistry")}} del shadow root como `null`, de modo que se pueda asociar más tarde un registro con ámbito con `initialize()`:

```html
<my-host>
  <template shadowrootmode="open" shadowrootcustomelementregistry>
    <my-element></my-element>
  </template>
</my-host>
```

## Responder a los cambios en los atributos

Al igual que los elementos integrados, los elementos personalizados pueden usar atributos HTML para configurar el comportamiento del elemento. Para usar los atributos de forma eficaz, un elemento tiene que poder responder a los cambios en el valor de un atributo. Para ello, un elemento personalizado debe añadir los siguientes miembros a la clase que lo implementa:

- Una propiedad estática llamada `observedAttributes`. Debe ser un array con los nombres de todos los atributos de los que el elemento necesita recibir notificaciones de cambio.
- Una implementación del callback del ciclo de vida `attributeChangedCallback()`.

Entonces, se llama al callback `attributeChangedCallback()` siempre que se añade, modifica, elimina o reemplaza un atributo cuyo nombre figura en la propiedad `observedAttributes` del elemento.

El callback recibe tres argumentos:

- El nombre del atributo que ha cambiado.
- El valor anterior del atributo.
- El valor nuevo del atributo.

Por ejemplo, este elemento autónomo observará un atributo `size` y mostrará en la consola los valores anterior y nuevo cuando cambien:

```js
// Crear una clase para el elemento
class MyCustomElement extends HTMLElement {
  static observedAttributes = ["size"];

  constructor() {
    super();
  }

  attributeChangedCallback(name, oldValue, newValue) {
    console.log(
      `El atributo ${name} ha cambiado de ${oldValue} a ${newValue}.`,
    );
  }
}

customElements.define("my-custom-element", MyCustomElement);
```

Ten en cuenta que, si la declaración HTML del elemento incluye un atributo observado, se llamará a `attributeChangedCallback()` después de inicializar el atributo, cuando se analice por primera vez la declaración del elemento. Por eso, en el siguiente ejemplo se llamará a `attributeChangedCallback()` cuando se analice el DOM, aunque el atributo no vuelva a cambiar:

```html
<my-custom-element size="100"></my-custom-element>
```

Para ver un ejemplo completo del uso de `attributeChangedCallback()`, consulta [Callbacks del ciclo de vida](#callbacks_del_ciclo_de_vida) en esta página.

### Estados personalizados y selectores CSS de la pseudoclase de estado personalizado

Los elementos HTML integrados pueden tener distintos _estados_, como "hover", "disabled" y "read only".
Algunos de estos estados se pueden establecer como atributos mediante HTML o JavaScript, mientras que otros son internos y no se pueden establecer de ese modo.
Ya sean externos o internos, lo habitual es que estos estados tengan [pseudoclases](/es/docs/Web/CSS/Reference/Selectors/Pseudo-classes) de CSS correspondientes que se pueden usar para seleccionar el elemento y darle estilo cuando se encuentra en un estado concreto.

Los elementos personalizados autónomos (pero no los elementos basados en elementos integrados) también te permiten definir estados y seleccionarlos mediante la función de pseudoclase {{cssxref(":state()")}}.
El código de abajo muestra cómo funciona esto con el ejemplo de un elemento personalizado autónomo que tiene un estado interno `"collapsed"`.

El estado `collapsed` se representa como una propiedad booleana (con métodos setter y getter) que no es visible fuera del elemento.
Para que este estado se pueda seleccionar en CSS, el elemento personalizado llama primero a {{domxref("HTMLElement.attachInternals()")}} en su constructor para adjuntar un objeto {{domxref("ElementInternals")}}, que a su vez da acceso a un {{domxref("CustomStateSet")}} mediante la propiedad {{domxref("ElementInternals.states")}}.
El setter del estado collapsed (interno) añade el _identificador_ `hidden` al `CustomStateSet` cuando el estado es `true` y lo elimina cuando es `false`.
El identificador es simplemente una cadena: en este caso lo llamamos `hidden`, pero con la misma facilidad podríamos haberlo llamado `collapsed`.

```js
class MyCustomElement extends HTMLElement {
  constructor() {
    super();
    this._internals = this.attachInternals();
  }

  get collapsed() {
    return this._internals.states.has("hidden");
  }

  set collapsed(flag) {
    if (flag) {
      // La presencia del identificador equivale a "true"
      this._internals.states.add("hidden");
    } else {
      // La ausencia del identificador equivale a "false"
      this._internals.states.delete("hidden");
    }
  }
}

// Registramos el elemento personalizado
customElements.define("my-custom-element", MyCustomElement);
```

Podemos usar el identificador añadido al `CustomStateSet` del elemento personalizado (`this._internals.states`) para seleccionar el estado personalizado del elemento.
Esto se logra pasando el identificador a la pseudoclase {{cssxref(":state()")}}.
Por ejemplo, a continuación seleccionamos el estado `hidden` cuando es verdadero (y, por tanto, el estado `collapsed` del elemento) mediante el selector `:hidden`, y eliminamos el borde.

```css
my-custom-element {
  border: dashed red;
}
my-custom-element:state(hidden) {
  border: none;
}
```

La pseudoclase `:state()` también se puede usar dentro de la función de pseudoclase {{cssxref(":host()")}} para seleccionar un estado personalizado [dentro del shadow DOM de un elemento personalizado](/es/docs/Web/CSS/Reference/Selectors/:state#matching_a_custom_state_in_a_custom_elements_shadow_dom). Además, la pseudoclase `:state()` se puede usar después del pseudoelemento {{cssxref("::part()")}} para seleccionar las [shadow parts](/es/docs/Web/CSS/Guides/Shadow_parts) de un elemento personalizado que se encuentra en un estado concreto.

En {{domxref("CustomStateSet")}} hay varios ejemplos en vivo que muestran cómo funciona esto.

## Ejemplos

En el resto de esta guía veremos algunos ejemplos de elementos personalizados. Puedes encontrar el código fuente de todos estos ejemplos, y muchos más, en el repositorio [web-components-examples](https://github.com/mdn/web-components-examples), y verlos todos en vivo en <https://mdn.github.io/web-components-examples/>.

### Un elemento personalizado autónomo

Primero, veremos un elemento personalizado autónomo. El elemento personalizado `<popup-info>` recibe como atributos un icono de imagen y una cadena de texto, e incrusta el icono en la página. Cuando el icono recibe el foco, muestra el texto en un cuadro de información emergente para dar más información contextual.

- [Ver el ejemplo funcionando en vivo](https://mdn.github.io/web-components-examples/popup-info-box-web-component/)
- [Ver el código fuente](https://github.com/mdn/web-components-examples/tree/main/popup-info-box-web-component)

Para empezar, el archivo de JavaScript define una clase llamada `PopupInfo` que extiende la clase {{domxref("HTMLElement")}}.

```js
// Crear una clase para el elemento
class PopupInfo extends HTMLElement {
  constructor() {
    // Llamar siempre a super primero en el constructor
    super();
  }

  connectedCallback() {
    // Crear un shadow root
    const shadow = this.attachShadow({ mode: "open" });

    // Crear los spans
    const wrapper = document.createElement("span");
    wrapper.setAttribute("class", "wrapper");

    const icon = document.createElement("span");
    icon.setAttribute("class", "icon");
    icon.setAttribute("tabindex", 0);

    const info = document.createElement("span");
    info.setAttribute("class", "info");

    // Tomamos el contenido del atributo y lo ponemos dentro del span info
    const text = this.getAttribute("data-text");
    info.textContent = text;

    // Insertar el icono
    let imgUrl;
    if (this.hasAttribute("img")) {
      imgUrl = this.getAttribute("img");
    } else {
      imgUrl = "img/default.png";
    }

    const img = document.createElement("img");
    img.src = imgUrl;
    icon.appendChild(img);

    // Crear algo de CSS para aplicar al shadow DOM
    const style = document.createElement("style");
    console.log(style.isConnected);

    style.textContent = `
      .wrapper {
        position: relative;
      }

      .info {
        font-size: 0.8rem;
        width: 200px;
        display: inline-block;
        border: 1px solid black;
        padding: 10px;
        background: white;
        border-radius: 10px;
        opacity: 0;
        transition: 0.6s all;
        position: absolute;
        bottom: 20px;
        left: 10px;
        z-index: 3;
      }

      img {
        width: 1.2rem;
      }

      .icon:hover + .info, .icon:focus + .info {
        opacity: 1;
      }
    `;

    // Adjuntar los elementos creados al shadow DOM
    shadow.appendChild(style);
    console.log(style.isConnected);
    shadow.appendChild(wrapper);
    wrapper.appendChild(icon);
    wrapper.appendChild(info);
  }
}
```

La definición de la clase contiene el [`constructor()`](/es/docs/Web/JavaScript/Reference/Classes/constructor) de la clase, que siempre empieza llamando a [`super()`](/es/docs/Web/JavaScript/Reference/Operators/super) para que se establezca la cadena de prototipos correcta.

Dentro del método `connectedCallback()` definimos toda la funcionalidad que tendrá el elemento cuando se conecte al DOM. En este caso adjuntamos un shadow root al elemento personalizado, usamos algo de manipulación del DOM para crear la estructura interna del shadow DOM del elemento —que a su vez se adjunta al shadow root— y, por último, adjuntamos algo de CSS al shadow root para darle estilo. No hacemos este trabajo en el constructor porque los atributos de un elemento no están disponibles hasta que este se conecta al DOM.

Por último, registramos nuestro elemento personalizado en el `CustomElementRegistry` con el método `define()` que mencionamos antes. En los parámetros especificamos el nombre del elemento y, después, el nombre de la clase que define su funcionalidad:

```js
customElements.define("popup-info", PopupInfo);
```

Ahora está disponible para usarlo en nuestra página. En nuestro HTML, lo usamos así:

```html
<popup-info
  img="img/alt.png"
  data-text="El código de validación de tu tarjeta (CVC)
  es una característica de seguridad adicional: son los últimos 3 o 4 números
  del reverso de tu tarjeta."></popup-info>
```

### Hacer referencia a estilos externos

En el ejemplo anterior aplicamos estilos al shadow DOM con un elemento {{htmlelement("style")}}, pero puedes hacer referencia a una hoja de estilos externa desde un elemento {{htmlelement("link")}} en su lugar. En este ejemplo modificaremos el elemento personalizado `<popup-info>` para que use una hoja de estilos externa.

- [Ver el ejemplo funcionando en vivo](https://mdn.github.io/web-components-examples/popup-info-box-external-stylesheet/)
- [Ver el código fuente](https://github.com/mdn/web-components-examples/tree/main/popup-info-box-external-stylesheet)

Esta es la definición de la clase:

```js
// Crear una clase para el elemento
class PopupInfo extends HTMLElement {
  constructor() {
    // Llamar siempre a super primero en el constructor
    super();
  }

  connectedCallback() {
    // Crear un shadow root
    const shadow = this.attachShadow({ mode: "open" });

    // Crear los spans
    const wrapper = document.createElement("span");
    wrapper.setAttribute("class", "wrapper");

    const icon = document.createElement("span");
    icon.setAttribute("class", "icon");
    icon.setAttribute("tabindex", 0);

    const info = document.createElement("span");
    info.setAttribute("class", "info");

    // Tomamos el contenido del atributo y lo ponemos dentro del span info
    const text = this.getAttribute("data-text");
    info.textContent = text;

    // Insertar el icono
    let imgUrl;
    if (this.hasAttribute("img")) {
      imgUrl = this.getAttribute("img");
    } else {
      imgUrl = "img/default.png";
    }

    const img = document.createElement("img");
    img.src = imgUrl;
    icon.appendChild(img);

    // Aplicar estilos externos al shadow DOM
    const linkElem = document.createElement("link");
    linkElem.setAttribute("rel", "stylesheet");
    linkElem.setAttribute("href", "style.css");

    // Adjuntar los elementos creados al shadow DOM
    shadow.appendChild(linkElem);
    shadow.appendChild(wrapper);
    wrapper.appendChild(icon);
    wrapper.appendChild(info);
  }
}
```

Es igual que el ejemplo original de `<popup-info>`, salvo que enlazamos una hoja de estilos externa mediante un elemento {{HTMLElement("link")}}, que añadimos al shadow DOM.

Ten en cuenta que los elementos {{htmlelement("link")}} no bloquean el pintado del shadow root, por lo que puede producirse un destello de contenido sin estilos (FOUC, por sus siglas en inglés) mientras se carga la hoja de estilos.

Muchos navegadores modernos implementan una optimización para las etiquetas {{htmlelement("style")}} clonadas de un nodo común o que tienen texto idéntico, que les permite compartir una única hoja de estilos subyacente. Gracias a esta optimización, el rendimiento de los estilos externos e internos debería ser similar.

### Elementos integrados personalizados

Veamos ahora un ejemplo de un elemento integrado personalizado. Este ejemplo extiende el elemento integrado {{HTMLElement("ul")}} para que se puedan expandir y contraer los elementos de la lista.

- [Ver el ejemplo funcionando en vivo](https://mdn.github.io/web-components-examples/expanding-list-web-component/)
- [Ver el código fuente](https://github.com/mdn/web-components-examples/tree/main/expanding-list-web-component)

> [!NOTE]
> Consulta la referencia del atributo [`is`](/es/docs/Web/HTML/Reference/Global_attributes/is) para conocer las salvedades sobre la implementación real de los elementos integrados personalizados.

En primer lugar, definimos la clase de nuestro elemento:

```js
// Crear una clase para el elemento
class ExpandingList extends HTMLUListElement {
  connectedCallback() {
    // Obtener los elementos ul y li que son hijos de este elemento ul personalizado
    // los elementos li pueden ser contenedores si tienen ul dentro
    const uls = this.querySelectorAll("ul");
    const lis = this.querySelectorAll("li");

    // Ocultar todos los ul hijos
    // Estas listas se mostrarán cuando se haga clic en un contenedor de nivel superior
    for (const ul of uls) {
      ul.style.display = "none";
    }

    // Recorrer cada elemento li del ul
    for (const li of lis) {
      // Si este li tiene un ul como hijo, añadirle estilo y un manejador de clic
      if (li.querySelectorAll("ul").length > 0) {
        // Añadir un atributo que puede usar el estilo
        // para mostrar un icono de abierto o cerrado
        li.setAttribute("class", "closed");

        // Envolver el texto del elemento li en un nuevo elemento span
        // para poder asignar estilo y manejadores de eventos al span
        const childText = li.childNodes[0];
        const newSpan = document.createElement("span");

        // Copiar el texto del li al span y establecer el estilo del cursor
        newSpan.textContent = childText.textContent;
        newSpan.style.cursor = "pointer";

        // Añadir el manejador de clic a este span
        const onClick = (e) => {
          // el siguiente hermano del span debería ser el ul
          const nextUl = e.target.nextElementSibling;

          // Alternar el estado visible y actualizar el atributo class del ul
          if (nextUl.style.display === "block") {
            nextUl.style.display = "none";
            nextUl.parentNode.setAttribute("class", "closed");
          } else {
            nextUl.style.display = "block";
            nextUl.parentNode.setAttribute("class", "open");
          }
        };

        newSpan.addEventListener("click", onClick);

        // Añadir el span y eliminar el nodo de texto suelto del li
        childText.parentNode?.insertBefore(newSpan, childText);
        childText.parentNode?.removeChild(childText);
      }
    }
  }
}
```

Ten en cuenta que, en esta ocasión, extendemos {{domxref("HTMLUListElement")}} en lugar de {{domxref("HTMLElement")}}. Esto significa que obtenemos el comportamiento predeterminado de una lista y solo tenemos que implementar nuestras propias personalizaciones.

Como antes, la mayor parte del código está en el callback del ciclo de vida `connectedCallback()`.

A continuación, registramos el elemento con el método `define()` como antes, salvo que esta vez incluimos también un objeto de opciones que indica de qué elemento hereda nuestro elemento personalizado:

```js
customElements.define("expanding-list", ExpandingList, { extends: "ul" });
```

También cambia un poco cómo se usa el elemento integrado en un documento web:

```html
<ul is="expanding-list">
  …
</ul>
```

Usas un elemento `<ul>` como siempre, pero indicas el nombre del elemento personalizado en el atributo `is`.

Ten en cuenta que, en este caso, debemos asegurarnos de que el script que define nuestro elemento personalizado se ejecute después de que el DOM se haya analizado por completo, porque se llama a `connectedCallback()` en cuanto la lista expandible se añade al DOM y, en ese momento, aún no se han añadido sus hijos, por lo que las llamadas a `querySelectorAll()` no encontrarán ningún elemento. Una forma de lograrlo es añadir el atributo [defer](/es/docs/Web/HTML/Reference/Elements/script#defer) a la línea que incluye el script:

```html
<script src="main.js" defer></script>
```

### Callbacks del ciclo de vida

Hasta ahora solo hemos visto un callback del ciclo de vida en acción: `connectedCallback()`. En el último ejemplo, `<custom-square>`, veremos algunos de los demás. El elemento personalizado autónomo `<custom-square>` dibuja un cuadrado cuyo tamaño y color vienen determinados por dos atributos, llamados `"size"` y `"color"`.

- [Ver el ejemplo funcionando en vivo](https://mdn.github.io/web-components-examples/life-cycle-callbacks/)
- [Ver el código fuente](https://github.com/mdn/web-components-examples/tree/main/life-cycle-callbacks)

En el constructor de la clase adjuntamos un shadow DOM al elemento y, a continuación, adjuntamos al shadow root los elementos vacíos {{htmlelement("div")}} y {{htmlelement("style")}}:

```js
class Square extends HTMLElement {
  // …
  constructor() {
    // Llamar siempre a super primero en el constructor
    super();

    const shadow = this.attachShadow({ mode: "open" });

    const div = document.createElement("div");
    const style = document.createElement("style");
    shadow.appendChild(style);
    shadow.appendChild(div);
  }
  // …
}
```

La función clave de este ejemplo es `updateStyle()`: recibe un elemento, obtiene su shadow root, busca su elemento `<style>` y añade al estilo {{cssxref("width")}}, {{cssxref("height")}} y {{cssxref("background-color")}}.

```js
function updateStyle(elem) {
  const shadow = elem.shadowRoot;
  shadow.querySelector("style").textContent = `
    div {
      width: ${elem.getAttribute("size")}px;
      height: ${elem.getAttribute("size")}px;
      background-color: ${elem.getAttribute("color")};
    }
  `;
}
```

Los callbacks del ciclo de vida se encargan de todas las actualizaciones propiamente dichas. `connectedCallback()` se ejecuta cada vez que el elemento se añade al DOM. Aquí ejecutamos la función `updateStyle()` para asegurarnos de que el cuadrado tenga el estilo definido en sus atributos:

```js
class Square extends HTMLElement {
  // …
  connectedCallback() {
    console.log("Elemento cuadrado personalizado añadido a la página.");
    updateStyle(this);
  }
  // …
}
```

Los callbacks `disconnectedCallback()` y `adoptedCallback()` muestran mensajes en la consola para informarnos de cuándo se elimina el elemento del DOM o se mueve a una página distinta:

```js
class Square extends HTMLElement {
  // …
  disconnectedCallback() {
    console.log("Elemento cuadrado personalizado eliminado de la página.");
  }

  adoptedCallback() {
    console.log("Elemento cuadrado personalizado movido a una página nueva.");
  }
  // …
}
```

El callback `attributeChangedCallback()` se ejecuta siempre que alguno de los atributos del elemento cambia de alguna manera. Como puedes ver por sus parámetros, es posible actuar sobre cada atributo de forma individual, teniendo en cuenta su nombre y sus valores anterior y nuevo. En este caso, sin embargo, simplemente volvemos a ejecutar la función `updateStyle()` para asegurarnos de que el estilo del cuadrado se actualice según los nuevos valores:

```js
class Square extends HTMLElement {
  // …
  attributeChangedCallback(name, oldValue, newValue) {
    console.log(
      "Han cambiado los atributos del elemento cuadrado personalizado.",
    );
    updateStyle(this);
  }
  // …
}
```

Ten en cuenta que, para que el callback `attributeChangedCallback()` se dispare cuando cambia un atributo, tienes que observar los atributos. Esto se hace especificando un método `static get observedAttributes()` dentro de la clase del elemento personalizado, que debe devolver un array con los nombres de los atributos que quieres observar:

```js
class Square extends HTMLElement {
  // …
  static get observedAttributes() {
    return ["color", "size"];
  }
  // …
}
```
