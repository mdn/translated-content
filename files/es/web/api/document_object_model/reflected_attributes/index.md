---
title: Reflejo de atributos
slug: Web/API/Document_Object_Model/Reflected_attributes
l10n:
  sourceCommit: 94e900db86109d76e8a1e120e3b135db0d543c87
---

{{DefaultAPISidebar("DOM")}}

Un {{glossary("attribute", "atributo")}} amplía un {{glossary("element", "elemento")}} {{glossary("HTML")}}, {{glossary("XML")}}, {{glossary("SVG")}} o de otro tipo: cambia su comportamiento o le aporta metadatos.

Muchos atributos se _reflejan_ en la interfaz [DOM](/es/docs/Web/API/Document_Object_Model) correspondiente.
Esto significa que el valor del atributo puede leerse o escribirse directamente en JavaScript mediante una propiedad de la interfaz correspondiente, y viceversa.
Las propiedades reflejadas ofrecen un enfoque de programación más natural que obtener y establecer valores de atributos con los métodos {{domxref("Element.getAttribute()","getAttribute()")}} y {{domxref("Element.setAttribute()","setAttribute()")}} de la interfaz {{domxref("Element")}}.

Esta guía ofrece una visión general de los atributos reflejados y de cómo se usan.

## Getter y setter de atributos

Veamos primero el mecanismo predeterminado para obtener y establecer un atributo, que sirve tanto si el atributo se refleja como si no.
Para obtener el atributo, llama al método {{domxref("Element.getAttribute()","getAttribute()")}} de la interfaz {{domxref("Element")}} indicando el nombre del atributo.
Para establecerlo, el método {{domxref("Element.setAttribute()","setAttribute()")}} recibe el nombre del atributo y el nuevo valor.

Considera el siguiente HTML:

```html
<input placeholder="Marcador de posición original" />
```

Para obtener y establecer el atributo [`placeholder`](/es/docs/Web/HTML/Reference/Attributes/placeholder):

```js
const input = document.querySelector("input");

// Obtener el atributo placeholder
let attr = input.getAttribute("placeholder");

// Establecer el atributo placeholder
input.setAttribute("placeholder", "Marcador de posición modificado");
```

## Atributos reflejados

En un elemento {{htmlelement("input")}}, el atributo `placeholder` se refleja mediante la propiedad {{domxref("HTMLInputElement.placeholder")}}.
Con el mismo HTML de antes:

```html
<input placeholder="Marcador de posición original" />
```

La misma operación se puede hacer de forma más natural con la propiedad `placeholder`:

```js
const input = document.querySelector("input");

// Obtener el atributo placeholder
let attr = input.placeholder;

// Establecer el atributo placeholder
input.placeholder = "Marcador de posición modificado";
```

Fíjate en que el nombre del atributo reflejado y el de la propiedad coinciden: `placeholder`.
Esto no siempre es así: las propiedades suelen nombrarse según la convención {{glossary("Camel case","camelCase")}}.
Ocurre sobre todo con los nombres de atributos de varias palabras que contienen caracteres no permitidos en el nombre de una propiedad, como el guion.
Por ejemplo, el atributo [aria-checked](/es/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-checked) se refleja mediante la propiedad [`ariaChecked`](/es/docs/Web/API/Element/ariaChecked).

### Atributos booleanos reflejados

Los {{Glossary("Boolean/HTML", "atributos booleanos")}} se diferencian un poco de los demás en que no hace falta declararlos con un par nombre-valor.
Por ejemplo, el elemento {{htmlelement("input")}} de abajo, de tipo casilla de verificación, tiene el atributo `checked` y se mostrará marcado:

```html
<input type="checkbox" checked />
```

El método {{domxref("Element.getAttribute()")}} devuelve `""` si la casilla está marcada, o `null` si no lo está.
La propiedad {{domxref("HTMLInputElement.checked")}} correspondiente devuelve `true` o `false` según el estado de marcado.
Por lo demás, los atributos booleanos reflejados funcionan igual que cualquier otro atributo reflejado.

### Atributos enumerados reflejados

En HTML, los [atributos enumerados](https://html.spec.whatwg.org/multipage/common-microsyntaxes.html#enumerated-attribute) son atributos con un conjunto limitado y predefinido de valores de texto. Por ejemplo, el atributo global [`dir`](/es/docs/Web/HTML/Reference/Global_attributes/dir) de HTML tiene tres valores válidos: `ltr`, `rtl` y `auto`.

```html
<p dir="rtl">De derecha a izquierda</p>
```

Al igual que los nombres de las etiquetas HTML, los atributos enumerados de HTML y sus valores no distinguen entre mayúsculas y minúsculas, así que `LTR`, `RTL` y `AUTO` también funcionan.

```html
<p dir="RTL">De derecha a izquierda</p>
```

La propiedad IDL reflejada, {{domxref("HTMLElement.dir")}}, devuelve siempre un valor canónico, tal como se define en la especificación (en este ejemplo, valores en minúsculas). Al establecer el valor, este también se serializa a su forma canónica.

```js
const pElement = document.querySelector("p");
console.log(pElement.dir); // "rtl"
pElement.dir = "RTL";
console.log(pElement.dir); // "rtl"
```

Como alternativa, puedes usar el método {{domxref("Element.getAttribute()","getAttribute()")}} de la interfaz {{domxref("Element")}}. Este obtiene el valor del atributo del HTML sin modificaciones.

```js
const pElement = document.querySelector("p");
console.log(pElement.getAttribute("dir")); // "RTL"
```

## Referencias reflejadas a elementos

> [!NOTE]
> Esta sección se aplica a los [atributos ARIA reflejados que contienen referencias a elementos](/es/docs/Web/API/Element#propiedades_de_instancia_reflejadas_desde_referencias_a_elementos_aria).
> Es probable que las mismas consideraciones se apliquen a otros atributos, tanto existentes como futuros, que reflejen referencias a elementos.

Algunos atributos reciben _referencias_ a elementos como valores: ya sea el valor `id` de un elemento, o una cadena con valores `id` de elementos separados por espacios.
Estos valores `id` hacen referencia a otros elementos relacionados con el atributo, o que contienen información que el atributo necesita.
Estos atributos se reflejan mediante la propiedad correspondiente como un array de instancias de objetos derivados de {{domxref("HTMLElement")}} que coinciden con los valores `id`, con algunas salvedades.

Por ejemplo, el atributo [`aria-labelledby`](/es/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-labelledby) enumera los valores `id` de los elementos cuyo texto interno contiene el nombre accesible de un elemento.
El HTML de abajo lo muestra con un {{htmlelement("input")}} que tiene una etiqueta definida en elementos {{htmlelement("span")}} con valores `id` de `label_1`, `label_2` y `label_3`:

```html
<span id="label_1">(Texto de la etiqueta 1)</span>
<span id="label_2">(Texto de la etiqueta 2)</span>
<input aria-labelledby="label_1 label_2 label_3" />
```

Este atributo se refleja mediante la propiedad {{domxref("Element.ariaLabelledByElements")}}, que devuelve el array de elementos con los valores `id` correspondientes.
El atributo y la propiedad correspondiente se pueden obtener así:

```js
const inputElement = document.querySelector("input");

console.log(inputElement.getAttribute("aria-labelledby"));
// "label_1 label_2 label_3"

console.log(inputElement.ariaLabelledByElements);
// [HTMLSpanElement, HTMLSpanElement]
```

Lo primero que se aprecia en el código de arriba es que el atributo y la propiedad contienen un número distinto de elementos: la propiedad no refleja el atributo _directamente_ porque la referencia `label_3` no tiene un elemento correspondiente.
También puede ocurrir que una referencia no coincida porque el `id` está [fuera del ámbito del elemento](#ámbito_de_las_referencias_por_id_a_elementos).
Esto puede pasar si el elemento referenciado no está en el mismo DOM o shadow DOM que el elemento, ya que los id solo son válidos en el ámbito en el que se declaran.

Podemos recorrer los elementos del array de la propiedad, en este caso para obtener el nombre accesible a partir de su texto interno (esto es más natural que usar el atributo, porque no hace falta obtener primero las referencias a los elementos y luego usarlas para encontrarlos, y solo trabajamos con elementos que sabemos que están disponibles en el ámbito actual):

```js
const inputElement = document.querySelector("input");
const accessibleName = inputElement.ariaLabelledByElements
  .map((e) => e.textContent.trim())
  .join(" ");
console.log(accessibleName);
// (Texto de la etiqueta 1) (Texto de la etiqueta 2)
```

### Establecer la propiedad y el atributo

En las propiedades reflejadas normales, las actualizaciones de la propiedad se reflejan en el atributo correspondiente y viceversa.
Con las referencias reflejadas a elementos no ocurre así.
En su lugar, al establecer la propiedad se borra (se anula) el atributo, de modo que la propiedad y el atributo dejan de reflejarse mutuamente.
Por ejemplo, partiendo del siguiente HTML:

```html
<span id="label_1">(Texto de la etiqueta 1)</span>
<span id="label_2">(Texto de la etiqueta 2)</span>
<input aria-labelledby="label_1 label_2" />
```

El valor inicial de `aria-labelledby` es `"label_1 label_2"`, pero si lo establecemos desde la DOM API, el atributo se restablece a `""`:

```js
const inputElement = document.querySelector("input");

let attributeValue = inputElement.getAttribute("aria-labelledby");
console.log(attributeValue);
// "label_1 label_2"

// Establecer el atributo mediante la propiedad reflejada
inputElement.ariaLabelledByElements = document.querySelectorAll("span");

attributeValue = inputElement.getAttribute("aria-labelledby");
console.log(attributeValue);
// ""
```

Esto tiene sentido porque, de lo contrario, podrías asignar a la propiedad elementos que no tienen una referencia `id` y que, por tanto, no se pueden representar en el atributo.

Al establecer el valor del atributo se restaura la relación entre el atributo y la propiedad.
Continuando con el ejemplo de arriba:

```js
inputElement.setAttribute("aria-labelledby", "label_1");

attributeValue = inputElement.getAttribute("aria-labelledby");
console.log(attributeValue);
// "label_1"

// Establecer el atributo mediante la propiedad reflejada
console.log(inputElement.ariaLabelledByElements);
// [HTMLSpanElement] - correspondiente a `label_1`
```

El array que devuelve la propiedad es estático, así que no puedes modificar el array devuelto para provocar cambios en el atributo correspondiente.
Cuando se asigna un array a la propiedad, este se copia, por lo que los cambios que se hagan en el atributo no se reflejarán en un array que la propiedad haya devuelto antes.

### Ámbito de las referencias por id a elementos

Las referencias a elementos de los atributos solo pueden apuntar a otros elementos del mismo DOM o [Shadow DOM](/es/docs/Web/API/Web_components#shadow_dom_2), porque los id de los elementos solo son válidos en el ámbito en el que se declaran.

Podemos verlo en el siguiente código.
El atributo [`aria-labelledby`](/es/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-labelledby) del elemento {{htmlelement("input")}} hace referencia a los elementos con los id `label_1`, `label_2` y `label_3`.
Sin embargo, `label_3` no es un id válido en este caso porque no está definido en el mismo ámbito que el elemento {{htmlelement("input")}}.
Por tanto, la etiqueta solo procederá de los elementos con los id `label_1` y `label_2`.

```html
<div id="in_dom">
  <span id="label_3">(Texto de la etiqueta 3)</span>
</div>
<div id="host">
  <template shadowrootmode="open">
    <span id="label_1">(Texto de la etiqueta 1)</span>
    <input aria-labelledby="label_1 label_2 label_3" />
    <span id="label_2">(Texto de la etiqueta 2)</span>
  </template>
</div>
```

### Ámbito de las referencias reflejadas a elementos

Al usar las [propiedades de instancia reflejadas a partir de referencias a elementos ARIA](/es/docs/Web/API/Element#propiedades_de_instancia_reflejadas_desde_referencias_a_elementos_aria), como {{domxref("Element.ariaLabelledByElements")}} para `aria-labelledby`, las reglas de ámbito son un poco diferentes.
Para estar dentro del ámbito, un elemento de destino debe estar en el mismo DOM que el elemento que hace la referencia, o en un DOM padre.
Los elementos de otros DOM, incluidos los shadow DOM que son hijos o hermanos del DOM que hace la referencia, están fuera del ámbito.

El ejemplo de abajo muestra el caso en el que un elemento de un DOM padre (`label_3`) se establece como destino, junto con los elementos con los id `label_1` y `label_2`, que se declaran en el mismo shadow root.
Esto funciona porque todos los elementos de destino están dentro del ámbito del elemento que hace la referencia.

```html
<div id="in_dom">
  <span id="label_3">(Texto de la etiqueta 3)</span>
</div>
<div id="host">
  <template shadowrootmode="open">
    <span id="label_1">(Texto de la etiqueta 1)</span>
    <input id="input" />
    <span id="label_2">(Texto de la etiqueta 2)</span>
  </template>
</div>
```

```js
const host = document.getElementById("host");
const input = host.shadowRoot.getElementById("input");
input.ariaLabelledByElements = [
  host.shadowRoot.getElementById("label_1"),
  host.shadowRoot.getElementById("label_2"),
  document.getElementById("label_3"),
];
```

El código equivalente en el que un elemento del DOM hace referencia a otro del shadow DOM no funcionaría, porque los elementos de destino que están en shadow DOM anidados quedan fuera del ámbito:

```html
<div id="in_dom">
  <span id="label_1">(Texto de la etiqueta 1)</span>
  <input id="input" />
  <span id="label_2">(Texto de la etiqueta 2)</span>
</div>
<div id="host">
  <template shadowrootmode="open">
    <span id="label_3">(Texto de la etiqueta 3)</span>
  </template>
</div>
```

```js
const host = document.getElementById("host");
const input = document.getElementById("input");
input.ariaLabelledByElements = [
  host.shadowRoot.getElementById("label_3"),
  document.getElementById("label_1"),
  document.getElementById("label_2"),
];
```

Ten en cuenta que un elemento puede estar inicialmente "dentro del ámbito" y quedar después fuera de él al moverse a un shadow root anidado.
En este caso, el elemento referenciado seguirá apareciendo en el atributo, pero la propiedad no lo devolverá.
Sin embargo, si el elemento vuelve a moverse dentro del ámbito, estará de nuevo presente en la propiedad reflejada.

### Resumen de la relación entre atributo y propiedad

La relación entre los atributos que contienen referencias a elementos y su propiedad correspondiente es la siguiente:

- Las referencias a elementos por `id` en un atributo solo están [dentro del ámbito](#ámbito_de_las_referencias_por_id_a_elementos) para los elementos de destino declarados en el mismo DOM o shadow DOM que el elemento.
- Las propiedades que reflejan referencias a elementos ARIA pueden apuntar a elementos del mismo ámbito o de un ámbito padre. Los elementos de ámbitos anidados no son accesibles.
- Al establecer la propiedad se borra el atributo y ambos dejan de reflejarse mutuamente.
  Si se lee el atributo con {{domxref("Element.getAttribute()")}}, el valor es `""`.
- Al establecer el atributo con {{domxref("Element.setAttribute()")}}, también se establece la propiedad y se restaura la "relación de reflejo".
- Si se establece el atributo con una referencia a un elemento que después se mueve fuera del ámbito, el elemento correspondiente se eliminará del array de la propiedad.
  Sin embargo, el atributo sigue conteniendo la referencia y, si el elemento vuelve a moverse dentro del ámbito, la propiedad volverá a incluirlo (es decir, se restaura la relación).
