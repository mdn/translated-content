---
title: Cómo crear controles de formularios personalizados
short-title: Controles de formularios personalizados
slug: Learn_web_development/Extensions/Forms/How_to_build_custom_form_controls
l10n:
  sourceCommit: e976b4bf6b9e0c68b4321904560df47804d8cc48
---

Es posible que los controles de formulario HTML nativos disponibles no ofrezcan la funcionalidad suficiente en todos los casos. Por ejemplo, si necesitas [aplicar un estilo avanzado](/es/docs/Learn_web_development/Extensions/Forms/Advanced_form_styling) a algunos controles, como el elemento {{HTMLElement("select")}}, o si quieres ofrecer comportamientos personalizados, puedes considerar construir tus propios controles.

En este artículo veremos cómo construir un control personalizado. Reconstruiremos el elemento {{HTMLElement("select")}}. También hablaremos de si tiene sentido construir tu propio control y de qué requisitos hay que tener en cuenta.

> [!NOTE]
> Nos centraremos en construir el control, no en cómo hacer que el código sea genérico y reutilizable; eso implicaría código JavaScript no trivial y manipulación del DOM en un contexto desconocido, lo cual queda fuera del alcance de este artículo.

## Diseño, estructura y semántica

Antes de construir un control personalizado, deberías empezar por definir exactamente lo que quieres. Esto te ahorrará tiempo durante la implementación. En particular, deberías definir claramente todos los estados de tu control. Es buena idea imitar lo más fielmente posible un control existente cuyos estados y comportamiento sean bien conocidos.

En nuestro ejemplo, reconstruiremos el elemento {{HTMLElement("select")}}. Este es el resultado que queremos lograr:

![Los tres estados de un cuadro de selección](custom-select.png)

Esta captura de pantalla muestra los tres estados principales de nuestro control. De izquierda a derecha: normal, activo y abierto.

Estamos recreando el comportamiento de un elemento HTML nativo. Por lo tanto, debería tener los mismos comportamientos y la misma semántica que el elemento HTML nativo. Necesitamos que nuestro control se pueda usar con el ratón y con el teclado, y que sea comprensible para un lector de pantalla, igual que cualquier control nativo. Empecemos por definir cómo el control llega a cada estado:

**El control está en su estado normal cuando:**

- la página se carga.
- el control estaba activo y el usuario hace clic en cualquier lugar fuera de él.
- el control estaba activo y el usuario mueve el foco a otro control usando el teclado (por ejemplo, la tecla <kbd>Tab</kbd>).

**El control está en su estado activo cuando:**

- el usuario hace clic en él o lo toca en una pantalla táctil.
- el usuario pulsa la tecla Tab y el control obtiene el foco.
- el control está en su estado abierto y el usuario hace clic en él.

**El control está en su estado abierto cuando:**

- el control está en cualquier estado distinto de abierto y el usuario hace clic en él.

Una vez que sabemos cómo cambiar de estado, es importante definir cómo cambiar el valor del control:

**El valor cambia cuando:**

- el usuario hace clic en una opción mientras el control está en el estado abierto.
- el usuario pulsa las flechas hacia arriba o hacia abajo mientras el control está en su estado activo.

**El valor no cambia cuando:**

- el usuario pulsa la flecha hacia arriba cuando la primera opción está seleccionada.
- el usuario pulsa la flecha hacia abajo cuando la última opción está seleccionada.

Por último, definamos cómo se comportarán las opciones del control:

- Cuando el control se abre, la opción seleccionada se resalta.
- Cuando el ratón está sobre una opción, esa opción se resalta y la opción resaltada previamente vuelve a su estado normal.

> [!NOTE]
> Esta especificación es provisional. Describe las primeras etapas de la lección, en las que el objetivo es recrear en JavaScript puro una interacción conocida, parecida a la nativa. Cuando más adelante se añaden la semántica de accesibilidad y un comportamiento de teclado explícito (en la sección [Hacerlo accesible](#hacerlo_accesible) y en la subsección [Interacción con el teclado](#interacción_con_el_teclado)), este modelo se refina: una _opción activa_ independiente puede moverse por la lista sin elegir todavía una opción, y el valor elegido solo cambia en momentos concretos, no durante la navegación. Por eso, el código posterior reemplaza la función auxiliar que abre y cierra la lista por pasos separados: abrir la lista, elegir una opción, cerrar la lista y cancelar sin cambiar el valor.

Nos detendremos aquí; puede que notes que faltan algunos comportamientos. Por ejemplo, ¿qué crees que pasará si el usuario pulsa la tecla Tab mientras el control está abierto? La respuesta es _nada_. El comportamiento correcto parece obvio, pero es fácil pasarlo por alto porque no está definido en nuestras especificaciones. Esto es especialmente cierto en un entorno de equipo, cuando las personas que diseñan el comportamiento del control son distintas de las que lo implementan.

Otro ejemplo curioso: ¿qué pasará si el usuario pulsa las flechas hacia arriba o hacia abajo mientras el control está en el estado abierto? Este es un poco más complicado. Si consideras que los estados activo y abierto son completamente distintos, la respuesta vuelve a ser "no pasará nada", porque no definimos ninguna interacción de teclado para el estado abierto. Por otro lado, si consideras que el estado activo y el estado abierto se solapan un poco, el valor podría cambiar, pero la opción definitivamente no se resaltará en consecuencia, de nuevo porque no definimos ninguna interacción de teclado sobre las opciones cuando el control está en su estado abierto (solo definimos qué debe pasar cuando el control se abre, pero nada después de eso).

Tenemos que pensar un poco más allá: ¿qué pasa con la tecla Escape? Al pulsar <kbd>Esc</kbd> se cierra un select abierto. Recuerda que, si quieres ofrecer la misma funcionalidad general que el elemento nativo {{htmlelement('select')}} existente, el mecanismo para mostrar y elegir opciones debería resultar familiar con teclado, ratón, pantalla táctil y lector de pantalla. La etapa final accesible de esta lección se basa en el comportamiento de navegación y selección que muestra el [ejemplo de combobox de solo selección de WAI-ARIA APG](https://www.w3.org/WAI/ARIA/apg/patterns/combobox/examples/combobox-select-only/), no en cada detalle de las implementaciones nativas: interacciones adicionales como la búsqueda al escribir, <kbd>PageUp</kbd>/<kbd>PageDown</kbd> y <kbd>Alt</kbd>+<kbd>Flecha</kbd> quedan fuera de lo que muestra esta lección.

En nuestro ejemplo, las especificaciones que faltan son evidentes, así que las resolveremos, pero esto puede ser un verdadero problema para controles nuevos y exóticos. Los elementos estandarizados como {{htmlelement('select')}} tienen todas sus interacciones especificadas cuidadosamente para cada caso de uso y en todos los dispositivos de entrada. Crear controles nuevos es difícil, especialmente si estás creando algo nuevo y, por lo tanto, nadie sabe cuáles son los comportamientos e interacciones esperados. Al menos select ya se ha hecho antes, ¡así que sabemos cómo debería comportarse!

Diseñar interacciones nuevas suele ser una opción solo para los grandes actores de la industria, que tienen suficiente alcance como para que una interacción que creen pueda convertirse en un estándar. Por ejemplo, Apple introdujo la rueda de desplazamiento con el iPod en 2001. Tenían la cuota de mercado necesaria para introducir con éxito una forma completamente nueva de interactuar con un dispositivo, algo que la mayoría de las empresas de dispositivos no pueden hacer.

Lo mejor es evitar inventar nuevas interacciones de usuario siempre que sea posible. Si añades una nueva interacción, su diseño es importante. Si defines mal un comportamiento, u olvidas definirlo, será difícil redefinirlo una vez que los usuarios se hayan acostumbrado a él. Si tienes dudas, pide varias opiniones y [realiza pruebas con usuarios](https://en.wikipedia.org/wiki/Usability_testing). Este proceso se llama diseño de UX. Si quieres aprender más sobre este tema, deberías consultar los siguientes recursos útiles:

- [UXMatters.com](https://www.uxmatters.com/)
- [La sección de UX Design de SmashingMagazine](https://www.smashingmagazine.com/)

> [!NOTE]
> Además, en la mayoría de los sistemas hay una forma de abrir el elemento {{HTMLElement("select")}} con el teclado para ver todas las opciones disponibles (esto equivale a hacer clic en el elemento {{HTMLElement("select")}} con el ratón). En Windows esto se consigue con <kbd>Alt</kbd> + <kbd>Flecha abajo</kbd>. No implementamos esto en nuestro ejemplo, pero sería fácil hacerlo tomando como modelo el evento `click`.

## Definir la estructura HTML y (algo de) semántica

Ahora que hemos decidido la funcionalidad básica del control, es hora de empezar a construirlo. El primer paso es definir su estructura HTML y su semántica. Esto es lo que necesitamos para reconstruir un elemento {{HTMLElement("select")}}:

```html
<!-- Este es nuestro contenedor principal para el control.
     El atributo tabindex es lo que permite al usuario enfocar el control.
     Más adelante veremos que es mejor establecerlo mediante JavaScript. -->
<div class="select" tabindex="0">
  <!-- Este contenedor se usará para mostrar el valor actual del control -->
  <span class="value">Cherry</span>

  <!-- Este contenedor incluirá todas las opciones disponibles para nuestro control.
       Como es una lista, tiene sentido usar el elemento ul. -->
  <ul class="optList">
    <!-- Cada opción solo contiene el valor que se mostrará; más adelante veremos
         cómo manejar el valor real que se enviará con los datos del formulario -->
    <li class="option">Cherry</li>
    <li class="option">Lemon</li>
    <li class="option">Banana</li>
    <li class="option">Strawberry</li>
    <li class="option">Apple</li>
  </ul>
</div>
```

Fíjate en el uso de nombres de clase para identificar cada parte relevante, independientemente de los elementos HTML subyacentes. Esto nos permite evitar atar nuestro CSS y JavaScript a una estructura HTML rígida, de modo que podamos hacer cambios de implementación más adelante sin romper el código que usa el control. Por ejemplo, ¿qué pasa si más adelante quieres implementar el equivalente del elemento {{HTMLElement("optgroup")}}?

Sin embargo, los nombres de clase no aportan ningún valor semántico. En este estado actual, el usuario de un lector de pantalla solo "ve" una lista desordenada. Añadiremos semántica ARIA dentro de poco.

## Crear el aspecto visual con CSS

Ahora que tenemos una estructura, podemos empezar a diseñar nuestro control. El objetivo principal de construir este control personalizado es poder darle el estilo exacto que queremos. Para ello, dividiremos nuestro trabajo de CSS en dos partes: la primera parte serán las reglas CSS necesarias para que nuestro control se comporte como un elemento {{HTMLElement("select")}}, y la segunda parte consistirá en los estilos vistosos usados para darle el aspecto que queremos.

### Estilos requeridos

Necesitamos estilos para manejar los tres estados de nuestro control.

```css
.select {
  /* Esto creará un contexto de posicionamiento para la lista de opciones;
     añadir esto a `.select:focus-within` será una mejor opción cuando tenga soporte completo
  */
  position: relative;

  /* Esto hará que nuestro control pase a formar parte del flujo de texto y sea redimensionable a la vez */
  display: inline-block;
}
```

Necesitamos una clase extra `active` para definir el aspecto de nuestro control cuando está en su estado activo. Como nuestro control es enfocable, duplicamos este estilo personalizado con la pseudoclase {{cssxref(":focus")}} para ofrecer interactividad a los usuarios de teclado.

```css
.select.active,
.select:focus {
  outline-color: transparent;

  /* Esta propiedad box-shadow no es exactamente obligatoria, sin embargo es imprescindible para asegurar
     que el estado activo sea visible, especialmente para los usuarios de teclado, por lo que la usamos como valor predeterminado. */
  box-shadow: 0 0 3px 1px #227755;
}
```

Ahora, manejemos la lista de opciones:

```css
/* El selector .select aquí ayuda a asegurarnos de que solo seleccionamos
   elementos dentro de nuestro control. */
.select .optList {
  /* Esto asegurará que nuestra lista de opciones se muestre debajo del valor
     y fuera del flujo HTML */
  position: absolute;
  top: 100%;
  left: 0;
}
```

Necesitamos una clase extra para ocultar la lista de opciones. Esto es necesario para gestionar las diferencias entre los estados activo y abierto.

```css
.select .optList.hidden {
  /* Esta es una forma sencilla de ocultar la lista de manera accesible;
     hablaremos más sobre accesibilidad al final */
  max-height: 0;
  visibility: hidden;
}
```

> [!NOTE]
> También podríamos haber usado `transform: scale(1, 0)` para que la lista de opciones no tenga altura y sí ancho completo.

### Embellecimiento

Ahora que tenemos la funcionalidad básica en su lugar, puede empezar la parte divertida. Lo siguiente es solo un ejemplo de lo que es posible, y coincidirá con la captura de pantalla del principio de este artículo. Sin embargo, siéntete libre de experimentar y ver qué se te ocurre.

```css
.select {
  /* Nuestro código asume que 1em equivale a 16px, que es el valor predeterminado en la mayoría de los navegadores.
     Si tienes dudas sobre la conversión de px a em, prueba https://nekocalc.com/px-to-em-converter */
  font-size: 0.625em; /* esto (10px) es el nuevo contexto de tamaño de fuente para el valor em en este contexto */
  font-family: "Verdana", "Arial", sans-serif;

  box-sizing: border-box;

  /* Necesitamos espacio extra para la flecha hacia abajo que añadiremos */
  padding: 0.1em 2.5em 0.2em 0.5em;
  width: 10em; /* 100px */

  border: 0.2em solid black;
  border-radius: 0.4em;
  box-shadow: 0 0.1em 0.2em rgb(0 0 0 / 45%);

  background: linear-gradient(0deg, #e3e3e3, #fcfcfc 50%, #f0f0f0);
}

.select .value {
  /* Como el valor puede ser más ancho que nuestro control, tenemos que asegurarnos de que no
     cambie el ancho del control. Si el contenido se desborda, mostramos puntos suspensivos */
  display: inline-block;
  width: 100%;
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
  vertical-align: top;
}
```

No necesitamos un elemento extra para crear la flecha hacia abajo. En su lugar, usaremos el pseudoelemento {{cssxref("::after")}}:

```css
.select::after {
  content: "▼"; /* Usamos el carácter unicode U+25BC; asegúrate de establecer una etiqueta meta charset */
  position: absolute;
  z-index: 1; /* Esto será importante para evitar que la flecha se superponga a la lista de opciones */
  top: 0;
  right: 0;

  box-sizing: border-box;

  height: 100%;
  width: 2em;
  padding-top: 0.1em;

  border-left: 0.2em solid black;
  border-radius: 0 0.1em 0.1em 0;

  background-color: black;
  color: white;
  text-align: center;
}
```

A continuación, demos estilo a la lista de opciones:

```css
.select .optList {
  z-index: 2; /* Dijimos explícitamente que la lista de opciones siempre estará por encima de la flecha hacia abajo */

  /* esto restablecerá el estilo predeterminado del elemento ul */
  list-style: none;
  margin: 0;
  padding: 0;

  box-sizing: border-box;

  /* Si los valores son más pequeños que el control, la lista de opciones
     será tan ancha como el control mismo */
  min-width: 100%;

  /* En caso de que la lista sea demasiado larga, su contenido se desbordará verticalmente
     (lo cual añadirá una barra de desplazamiento vertical automáticamente) pero nunca horizontalmente
     (porque no hemos establecido un ancho, la lista ajustará su ancho automáticamente.
     Si no puede, el contenido se truncará) */
  max-height: 10em; /* 100px */
  overflow-y: auto;
  overflow-x: hidden;

  border: 0.2em solid black;
  border-top-width: 0.1em;
  border-radius: 0 0 0.4em 0.4em;

  box-shadow: 0 0.2em 0.4em rgb(0 0 0 / 40%);
  background: #f0f0f0;
}
```

Para las opciones, añadimos una clase `highlight` para identificar el valor que el usuario elegirá (o ha elegido).

```css
.select .option {
  padding: 0.2em 0.3em; /* 2px 3px */
}

.select .highlight {
  background: black;
  color: white;
}
```

Aquí está el resultado con nuestros tres estados ([consulta el código fuente aquí](/es/docs/Learn_web_development/Extensions/Forms/How_to_build_custom_form_controls/Example_1)):

#### Estado básico

```html hidden
<div class="select">
  <span class="value">Cherry</span>
  <ul class="optList hidden">
    <li class="option">Cherry</li>
    <li class="option">Lemon</li>
    <li class="option">Banana</li>
    <li class="option">Strawberry</li>
    <li class="option">Apple</li>
  </ul>
</div>
```

```css hidden
.select {
  position: relative;
  display: inline-block;
}

.select.active,
.select:focus {
  box-shadow: 0 0 3px 1px #227755;
  outline-color: transparent;
}

.select .optList {
  position: absolute;
  top: 100%;
  left: 0;
}

.select .optList.hidden {
  max-height: 0;
  visibility: hidden;
}

.select {
  font-size: 0.625em; /* 10px */
  font-family: "Verdana", "Arial", sans-serif;

  box-sizing: border-box;

  padding: 0.1em 2.5em 0.2em 0.5em; /* 1px 25px 2px 5px */
  width: 10em; /* 100px */

  border: 0.2em solid black; /* 2px */
  border-radius: 0.4em; /* 4px */

  box-shadow: 0 0.1em 0.2em rgb(0 0 0 / 45%); /* 0 1px 2px */

  background: linear-gradient(0deg, #e3e3e3, #fcfcfc 50%, #f0f0f0);
}

.select .value {
  display: inline-block;
  width: 100%;
  overflow: hidden;

  white-space: nowrap;
  text-overflow: ellipsis;
  vertical-align: top;
}

.select::after {
  content: "▼";
  position: absolute;
  z-index: 1;
  height: 100%;
  width: 2em; /* 20px */
  top: 0;
  right: 0;

  padding-top: 0.1em;

  box-sizing: border-box;

  text-align: center;

  border-left: 0.2em solid black;
  border-radius: 0 0.1em 0.1em 0;

  background-color: black;
  color: white;
}

.select .optList {
  z-index: 2;

  list-style: none;
  margin: 0;
  padding: 0;

  background: #f0f0f0;
  border: 0.2em solid black;
  border-top-width: 0.1em;
  border-radius: 0 0 0.4em 0.4em;

  box-shadow: 0 0.2em 0.4em rgb(0 0 0 / 40%);

  box-sizing: border-box;

  min-width: 100%;
  max-height: 10em; /* 100px */
  overflow-y: auto;
  overflow-x: hidden;
}

.select .option {
  padding: 0.2em 0.3em;
}

.select .highlight {
  background: black;
  color: white;
}
```

{{EmbedLiveSample("Estado_básico",120,130)}}

#### Estado activo

```html hidden
<div class="select active">
  <span class="value">Cherry</span>
  <ul class="optList hidden">
    <li class="option">Cherry</li>
    <li class="option">Lemon</li>
    <li class="option">Banana</li>
    <li class="option">Strawberry</li>
    <li class="option">Apple</li>
  </ul>
</div>
```

```css hidden
.select {
  position: relative;
  display: inline-block;
}

.select.active,
.select:focus {
  box-shadow: 0 0 3px 1px #227755;
  outline-color: transparent;
}

.select .optList {
  position: absolute;
  top: 100%;
  left: 0;
}

.select .optList.hidden {
  max-height: 0;
  visibility: hidden;
}

.select {
  font-size: 0.625em; /* 10px */
  font-family: "Verdana", "Arial", sans-serif;

  box-sizing: border-box;

  padding: 0.1em 2.5em 0.2em 0.5em; /* 1px 25px 2px 5px */
  width: 10em; /* 100px */

  border: 0.2em solid black; /* 2px */
  border-radius: 0.4em; /* 4px */

  box-shadow: 0 0.1em 0.2em rgb(0 0 0 / 45%); /* 0 1px 2px */

  background: linear-gradient(0deg, #e3e3e3, #fcfcfc 50%, #f0f0f0);
}

.select .value {
  display: inline-block;
  width: 100%;
  overflow: hidden;

  white-space: nowrap;
  text-overflow: ellipsis;
  vertical-align: top;
}

.select::after {
  content: "▼";
  position: absolute;
  z-index: 1;
  height: 100%;
  width: 2em; /* 20px */
  top: 0;
  right: 0;

  padding-top: 0.1em;

  box-sizing: border-box;

  text-align: center;

  border-left: 0.2em solid black;
  border-radius: 0 0.1em 0.1em 0;

  background-color: black;
  color: white;
}

.select .optList {
  z-index: 2;

  list-style: none;
  margin: 0;
  padding: 0;

  background: #f0f0f0;
  border: 0.2em solid black;
  border-top-width: 0.1em;
  border-radius: 0 0 0.4em 0.4em;

  box-shadow: 0 0.2em 0.4em rgb(0 0 0 / 40%);

  box-sizing: border-box;

  min-width: 100%;
  max-height: 10em; /* 100px */
  overflow-y: auto;
  overflow-x: hidden;
}

.select .option {
  padding: 0.2em 0.3em;
}

.select .highlight {
  background: black;
  color: white;
}
```

{{EmbedLiveSample("Estado_activo",120,130)}}

#### Estado abierto

```html hidden
<div class="select active">
  <span class="value">Cherry</span>
  <ul class="optList">
    <li class="option highlight">Cherry</li>
    <li class="option">Lemon</li>
    <li class="option">Banana</li>
    <li class="option">Strawberry</li>
    <li class="option">Apple</li>
  </ul>
</div>
```

```css hidden
.select {
  position: relative;
  display: inline-block;
}

.select.active,
.select:focus {
  box-shadow: 0 0 3px 1px #227755;
  outline-color: transparent;
}

.select .optList {
  position: absolute;
  top: 100%;
  left: 0;
}

.select .optList.hidden {
  max-height: 0;
  visibility: hidden;
}

.select {
  font-size: 0.625em; /* 10px */
  font-family: "Verdana", "Arial", sans-serif;

  box-sizing: border-box;

  padding: 0.1em 2.5em 0.2em 0.5em; /* 1px 25px 2px 5px */
  width: 10em; /* 100px */

  border: 0.2em solid black; /* 2px */
  border-radius: 0.4em; /* 4px */

  box-shadow: 0 0.1em 0.2em rgb(0 0 0 / 45%); /* 0 1px 2px */

  background: linear-gradient(0deg, #e3e3e3, #fcfcfc 50%, #f0f0f0);
}

.select .value {
  display: inline-block;
  width: 100%;
  overflow: hidden;

  white-space: nowrap;
  text-overflow: ellipsis;
  vertical-align: top;
}

.select::after {
  content: "▼";
  position: absolute;
  z-index: 1;
  height: 100%;
  width: 2em; /* 20px */
  top: 0;
  right: 0;

  padding-top: 0.1em;

  box-sizing: border-box;

  text-align: center;

  border-left: 0.2em solid black;
  border-radius: 0 0.1em 0.1em 0;

  background-color: black;
  color: white;
}

.select .optList {
  z-index: 2;

  list-style: none;
  margin: 0;
  padding: 0;

  background: #f0f0f0;
  border: 0.2em solid black;
  border-top-width: 0.1em;
  border-radius: 0 0 0.4em 0.4em;

  box-shadow: 0 0.2em 0.4em rgb(0 0 0 / 40%);

  box-sizing: border-box;

  min-width: 100%;
  max-height: 10em; /* 100px */
  overflow-y: auto;
  overflow-x: hidden;
}

.select .option {
  padding: 0.2em 0.3em;
}

.select .highlight {
  background: black;
  color: white;
}
```

{{EmbedLiveSample("Estado_abierto",120,130)}}

## Dar vida a tu control con JavaScript

Ahora que nuestro diseño y estructura están listos, podemos escribir JavaScript para hacer que el control funcione de verdad.

> [!WARNING]
> Lo que sigue es código educativo, no código de producción, y no debería usarse tal cual. Tiene partes redundantes que deberían optimizarse en código de producción.

### ¿Por qué no funciona?

Antes de empezar, es importante recordar que **JavaScript en el navegador es una tecnología poco confiable**. Los controles personalizados dependen de JavaScript para unir todo. Sin embargo, hay casos en los que JavaScript no puede ejecutarse en el navegador:

- El usuario ha desactivado JavaScript: esto es inusual, muy poca gente desactiva JavaScript hoy en día.
- El script no se cargó: este es uno de los casos más comunes, especialmente en el mundo móvil, donde la red no es muy confiable.
- El script tiene errores: siempre debes considerar esta posibilidad.
- El script entra en conflicto con un script de terceros: esto puede pasar con scripts de seguimiento o cualquier bookmarklet que use el usuario.
- El script entra en conflicto con una extensión del navegador, o se ve afectado por ella, como la extensión [NoScript](https://addons.mozilla.org/en-US/firefox/addon/noscript/) de Firefox.
- El usuario está usando un navegador antiguo, y una de las funciones que necesitas no es compatible: esto pasará con frecuencia cuando uses APIs de vanguardia.
- El usuario interactúa con el contenido antes de que el JavaScript se haya descargado, analizado y ejecutado por completo.

Debido a estos riesgos, es importante considerar qué pasará si tu JavaScript no funciona. Hablaremos de las opciones a tener en cuenta y cubriremos lo básico en nuestro ejemplo (una discusión completa sobre cómo resolver este problema para todos los escenarios necesitaría un libro entero). Solo recuerda que es fundamental hacer que tu script sea genérico y reutilizable.

En nuestro ejemplo, si nuestro código JavaScript no se ejecuta, recurriremos a mostrar un elemento {{HTMLElement("select")}} estándar. Empezamos incluyendo nuestro control y el {{HTMLElement("select")}}, y luego ocultamos uno de los dos según si nuestro script se ejecuta correctamente, usando valores de `class` establecidos en el elemento `<body>`.

Para lograrlo, necesitamos dos cosas:

Primero, añadimos un elemento {{HTMLElement("select")}} normal antes de cada instancia de nuestro control personalizado. Hay un beneficio en tener este select "extra" incluso si nuestro JavaScript funciona como se espera: usaremos este select para enviar los datos de nuestro control personalizado junto con el resto de los datos del formulario. Hablaremos de esto con más detalle más adelante.

```html
<body class="no-widget">
  <form>
    <select name="myFruit">
      <option>Cherry</option>
      <option>Lemon</option>
      <option>Banana</option>
      <option>Strawberry</option>
      <option>Apple</option>
    </select>

    <div class="select">
      <span class="value">Cherry</span>
      <ul class="optList hidden">
        <li class="option">Cherry</li>
        <li class="option">Lemon</li>
        <li class="option">Banana</li>
        <li class="option">Strawberry</li>
        <li class="option">Apple</li>
      </ul>
    </div>
  </form>
</body>
```

Segundo, creamos dos clases nuevas que nos permiten ocultar el elemento que no se necesita: ocultamos visualmente el control personalizado si nuestro script no se está ejecutando, o el elemento {{HTMLElement("select")}} "real" si sí se está ejecutando. Por defecto, nuestro código HTML oculta nuestro control personalizado.

```css
.widget select,
.no-widget .select {
  /* Este selector CSS básicamente dice:
     - o establecemos la clase del body como "widget", con lo que se oculta el elemento <select> real
     - o mantenemos la clase "no-widget" en el body, con lo que se ocultan los elementos con la clase "select"
  */
  position: absolute;
  left: -5000em;
  height: 0;
  overflow: hidden;
}
```

Este CSS oculta visualmente uno de los elementos, pero ambos siguen estando disponibles para los lectores de pantalla.

> [!NOTE]
> Este tutorial conserva la técnica anterior de ocultación visual. Antes de
> que se ejecute JavaScript, el select nativo es la alternativa prevista, pero el
> control personalizado oculto visualmente también puede seguir expuesto a las
> tecnologías de asistencia. El ejemplo final accesible que aparece más abajo
> mantiene el control inactivo fuera del árbol de accesibilidad tanto en el
> estado alternativo como en el mejorado.

Ahora necesitamos un interruptor de JavaScript para determinar si el script se está ejecutando. Si nuestro script se ejecuta al cargar la página, las siguientes líneas eliminarán la clase `no-widget` y añadirán la clase `widget`, intercambiando así la visibilidad del elemento {{HTMLElement("select")}} y del control personalizado.

```js
document.body.classList.remove("no-widget");
document.body.classList.add("widget");
```

#### Sin JS

Consulta el [código fuente completo](/es/docs/Learn_web_development/Extensions/Forms/How_to_build_custom_form_controls/Example_2#no_js).

```html hidden
<form class="no-widget">
  <select name="myFruit">
    <option>Cherry</option>
    <option>Lemon</option>
    <option>Banana</option>
    <option>Strawberry</option>
    <option>Apple</option>
  </select>

  <div class="select">
    <span class="value">Cherry</span>
    <ul class="optList hidden">
      <li class="option">Cherry</li>
      <li class="option">Lemon</li>
      <li class="option">Banana</li>
      <li class="option">Strawberry</li>
      <li class="option">Apple</li>
    </ul>
  </div>
</form>
```

```css hidden
.widget select,
.no-widget .select {
  position: absolute;
  left: -5000em;
  height: 0;
  overflow: hidden;
}
```

{{EmbedLiveSample("Sin_JS",120,130)}}

#### Con JS

Consulta el [código fuente completo](/es/docs/Learn_web_development/Extensions/Forms/How_to_build_custom_form_controls/Example_2#js).

```html hidden
<form class="no-widget">
  <select name="myFruit">
    <option>Cherry</option>
    <option>Lemon</option>
    <option>Banana</option>
    <option>Strawberry</option>
    <option>Apple</option>
  </select>

  <div class="select">
    <span class="value">Cherry</span>
    <ul class="optList hidden">
      <li class="option">Cherry</li>
      <li class="option">Lemon</li>
      <li class="option">Banana</li>
      <li class="option">Strawberry</li>
      <li class="option">Apple</li>
    </ul>
  </div>
</form>
```

```css hidden
.widget select,
.no-widget .select {
  position: absolute;
  left: -5000em;
  height: 0;
  overflow: hidden;
}

.select {
  position: relative;
  display: inline-block;
}

.select.active,
.select:focus {
  box-shadow: 0 0 3px 1px #227755;
  outline-color: transparent;
}

.select .optList {
  position: absolute;
  top: 100%;
  left: 0;
}

.select .optList.hidden {
  max-height: 0;
  visibility: hidden;
}

.select {
  font-size: 0.625em; /* 10px */
  font-family: "Verdana", "Arial", sans-serif;

  box-sizing: border-box;

  padding: 0.1em 2.5em 0.2em 0.5em; /* 1px 25px 2px 5px */
  width: 10em; /* 100px */

  border: 0.2em solid black; /* 2px */
  border-radius: 0.4em; /* 4px */

  box-shadow: 0 0.1em 0.2em rgb(0 0 0 / 45%); /* 0 1px 2px */

  background: linear-gradient(0deg, #e3e3e3, #fcfcfc 50%, #f0f0f0);
}

.select .value {
  display: inline-block;
  width: 100%;
  overflow: hidden;

  white-space: nowrap;
  text-overflow: ellipsis;
  vertical-align: top;
}

.select::after {
  content: "▼";
  position: absolute;
  z-index: 1;
  height: 100%;
  width: 2em; /* 20px */
  top: 0;
  right: 0;

  padding-top: 0.1em;

  box-sizing: border-box;

  text-align: center;

  border-left: 0.2em solid black;
  border-radius: 0 0.1em 0.1em 0;

  background-color: black;
  color: white;
}

.select .optList {
  z-index: 2;

  list-style: none;
  margin: 0;
  padding: 0;

  background: #f0f0f0;
  border: 0.2em solid black;
  border-top-width: 0.1em;
  border-radius: 0 0 0.4em 0.4em;

  box-shadow: 0 0.2em 0.4em rgb(0 0 0 / 40%);

  box-sizing: border-box;

  min-width: 100%;
  max-height: 10em; /* 100px */
  overflow-y: auto;
  overflow-x: hidden;
}

.select .option {
  padding: 0.2em 0.3em;
}

.select .highlight {
  background: black;
  color: white;
}
```

```js hidden
const form = document.querySelector("form");

form.classList.remove("no-widget");
form.classList.add("widget");
```

{{EmbedLiveSample("Con_JS",120,130)}}

> [!NOTE]
> En lugar de hacer un cambio de clase, podrías añadir la clase widget para ocultar los elementos {{HTMLElement("select")}} y añadir dinámicamente el árbol DOM que representa el control personalizado después de cada uno de ellos. Esto haría que el código fuera más reutilizable.

### Funciones de scripting del DOM que usaremos

En el código que vamos a construir, usaremos las siguientes funciones de scripting del DOM:

1. {{domxref("element.classList","classList")}}
2. {{domxref("EventTarget.addEventListener","addEventListener()")}}
3. {{domxref("NodeList.forEach()")}}
4. {{domxref("element.querySelector","querySelector()")}} y {{domxref("element.querySelectorAll","querySelectorAll()")}}

### Construir las funciones de retorno de eventos

El trabajo preliminar está hecho. Ahora podemos definir las funciones que controlarán la funcionalidad de nuestro select personalizado.

```js
// Esta función se usará cada vez que queramos desactivar un control personalizado
// Recibe un parámetro
// select: el nodo del DOM con la clase `select` a desactivar
function deactivateSelect(select) {
  // Si el control no está activo, no hay nada que hacer
  if (!select.classList.contains("active")) return;

  // Necesitamos obtener la lista de opciones del control personalizado
  const optList = select.querySelector(".optList");

  // Cerramos la lista de opciones
  optList.classList.add("hidden");

  // y desactivamos el control personalizado en sí
  select.classList.remove("active");
}

// Esta función se usará cada vez que el usuario quiera activar el control
// (lo cual, a su vez, desactivará otros controles select)
// Recibe dos parámetros:
// select: el nodo del DOM con la clase `select` a activar
// selectList: la lista de todos los nodos del DOM con la clase `select`
function activeSelect(select, selectList) {
  // Si el control ya está activo, no hay nada que hacer
  if (select.classList.contains("active")) return;

  // Tenemos que desactivar el estado activo en todos los controles personalizados
  // Como la función deactivateSelect cumple todos los requisitos de la función
  // de retorno de forEach, la usamos directamente sin usar una función
  // anónima intermedia.
  selectList.forEach(deactivateSelect);

  // Y activamos el estado activo para este control específico
  select.classList.add("active");
}

// Esta función se usará cada vez que el usuario quiera abrir/cerrar la lista de opciones
// Recibe un parámetro:
// select: el nodo del DOM con la lista a alternar
function toggleOptList(select) {
  // La lista se obtiene a partir del control
  const optList = select.querySelector(".optList");

  // Cambiamos la clase de la lista para mostrarla/ocultarla
  optList.classList.toggle("hidden");
}

// Esta función se usará cada vez que necesitemos resaltar una opción
// Recibe dos parámetros:
// select: el nodo del DOM con la clase `select` que contiene la opción a resaltar
// option: el nodo del DOM con la clase `option` a resaltar
function highlightOption(select, option) {
  // Obtenemos la lista de todas las opciones disponibles para nuestro elemento select personalizado
  const optionList = select.querySelectorAll(".option");

  // Quitamos el resaltado de todas las opciones
  optionList.forEach((other) => {
    other.classList.remove("highlight");
  });

  // Resaltamos la opción correcta
  option.classList.add("highlight");
}
```

Necesitas estas funciones para manejar los distintos estados del control personalizado.

A continuación, vinculamos estas funciones a los eventos correspondientes:

```js
const selectList = document.querySelectorAll(".select");

// Cada control personalizado necesita ser inicializado
selectList.forEach((select) => {
  // así como todos sus elementos `option`
  const optionList = select.querySelectorAll(".option");

  // Cada vez que el usuario pasa el ratón sobre una opción, resaltamos esa opción
  optionList.forEach((option) => {
    option.addEventListener("mouseover", () => {
      // Nota: las variables `select` y `option` son clausuras (closures)
      // disponibles en el ámbito de nuestra llamada a la función.
      highlightOption(select, option);
    });
  });

  // Cada vez que el usuario hace clic o toca un elemento select personalizado
  select.addEventListener("click", (event) => {
    // Nota: la variable `select` es una clausura (closure)
    // disponible en el ámbito de nuestra llamada a la función.

    // Alternamos la visibilidad de la lista de opciones
    toggleOptList(select);
  });

  // En caso de que el control obtenga el foco
  // El control obtiene el foco cada vez que el usuario hace clic en él o cada vez
  // que usa la tecla de tabulación para acceder al control
  select.addEventListener("focus", (event) => {
    // Nota: las variables `select` y `selectList` son clausuras (closures)
    // disponibles en el ámbito de nuestra llamada a la función.

    // Activamos el control
    activeSelect(select, selectList);
  });

  // En caso de que el control pierda el foco
  select.addEventListener("blur", (event) => {
    // Nota: la variable `select` es una clausura (closure)
    // disponible en el ámbito de nuestra llamada a la función.

    // Desactivamos el control
    deactivateSelect(select);
  });

  // Pierde el foco si el usuario pulsa `esc`
  select.addEventListener("keyup", (event) => {
    // desactivar al soltar la tecla `esc`
    if (event.key === "Escape") {
      deactivateSelect(select);
    }
  });
});
```

Llegados a este punto, nuestro control cambia de estado según nuestro diseño, pero su valor todavía no se actualiza. Nos ocuparemos de eso a continuación.

> [!NOTE]
> Las funciones auxiliares presentadas arriba (`toggleOptList()`, `deactivateSelect()` y `activeSelect()`) pertenecen a la primera etapa didáctica de este artículo. Los ejemplos progresivos [Ejemplo 3](/es/docs/Learn_web_development/Extensions/Forms/How_to_build_custom_form_controls/Example_3) y [Ejemplo 4](/es/docs/Learn_web_development/Extensions/Forms/How_to_build_custom_form_controls/Example_4) conservan a propósito estos nombres y comportamientos, para que cada ejemplo se construya sobre el anterior. En la etapa final accesible, `toggleOptList()`, la función que abre y cierra la lista, se reemplaza por cuatro funciones auxiliares separadas: `openOptList()` para abrir la lista, `commitActiveOption()` para elegir una opción, `closeOptList()` para cerrar la lista y `cancelSelection()` para cerrar la lista sin cambiar el valor. `activeSelect()` pasa a llamarse `deactivateOtherSelects()`, porque ahora solo necesita cerrar los demás controles personalizados abiertos cuando uno recibe el foco.

#### Ejemplo en vivo

Consulta el [código fuente completo](/es/docs/Learn_web_development/Extensions/Forms/How_to_build_custom_form_controls/Example_3).

```html hidden
<form class="no-widget">
  <select name="myFruit" tabindex="-1">
    <option>Cherry</option>
    <option>Lemon</option>
    <option>Banana</option>
    <option>Strawberry</option>
    <option>Apple</option>
  </select>

  <div class="select" tabindex="0">
    <span class="value">Cherry</span>
    <ul class="optList hidden">
      <li class="option">Cherry</li>
      <li class="option">Lemon</li>
      <li class="option">Banana</li>
      <li class="option">Strawberry</li>
      <li class="option">Apple</li>
    </ul>
  </div>
</form>
```

```css hidden
.widget select,
.no-widget .select {
  position: absolute;
  left: -5000em;
  height: 0;
  overflow: hidden;
}

.select {
  position: relative;
  display: inline-block;
}

.select.active,
.select:focus {
  box-shadow: 0 0 3px 1px #227755;
  outline-color: transparent;
}

.select .optList {
  position: absolute;
  top: 100%;
  left: 0;
}

.select .optList.hidden {
  max-height: 0;
  visibility: hidden;
}

.select {
  font-size: 0.625em; /* 10px */
  font-family: "Verdana", "Arial", sans-serif;

  box-sizing: border-box;

  padding: 0.1em 2.5em 0.2em 0.5em; /* 1px 25px 2px 5px */
  width: 10em; /* 100px */

  border: 0.2em solid black; /* 2px */
  border-radius: 0.4em; /* 4px */

  box-shadow: 0 0.1em 0.2em rgb(0 0 0 / 45%); /* 0 1px 2px */

  background: linear-gradient(0deg, #e3e3e3, #fcfcfc 50%, #f0f0f0);
}

.select .value {
  display: inline-block;
  width: 100%;
  overflow: hidden;

  white-space: nowrap;
  text-overflow: ellipsis;
  vertical-align: top;
}

.select::after {
  content: "▼";
  position: absolute;
  z-index: 1;
  height: 100%;
  width: 2em; /* 20px */
  top: 0;
  right: 0;

  padding-top: 0.1em;

  box-sizing: border-box;

  text-align: center;

  border-left: 0.2em solid black;
  border-radius: 0 0.1em 0.1em 0;

  background-color: black;
  color: white;
}

.select .optList {
  z-index: 2;

  list-style: none;
  margin: 0;
  padding: 0;

  background: #f0f0f0;
  border: 0.2em solid black;
  border-top-width: 0.1em;
  border-radius: 0 0 0.4em 0.4em;

  box-shadow: 0 0.2em 0.4em rgb(0 0 0 / 40%);

  box-sizing: border-box;

  min-width: 100%;
  max-height: 10em; /* 100px */
  overflow-y: auto;
  overflow-x: hidden;
}

.select .option {
  padding: 0.2em 0.3em;
}

.select .highlight {
  background: black;
  color: white;
}
```

```js hidden
function deactivateSelect(select) {
  if (!select.classList.contains("active")) return;

  const optList = select.querySelector(".optList");

  optList.classList.add("hidden");
  select.classList.remove("active");
}

function activeSelect(select, selectList) {
  if (select.classList.contains("active")) return;

  selectList.forEach(deactivateSelect);
  select.classList.add("active");
}

function toggleOptList(select, show) {
  const optList = select.querySelector(".optList");

  optList.classList.toggle("hidden");
}

function highlightOption(select, option) {
  const optionList = select.querySelectorAll(".option");

  optionList.forEach((other) => {
    other.classList.remove("highlight");
  });

  option.classList.add("highlight");
}

const form = document.querySelector("form");

form.classList.remove("no-widget");
form.classList.add("widget");

const selectList = document.querySelectorAll(".select");

selectList.forEach((select) => {
  const optionList = select.querySelectorAll(".option");

  optionList.forEach((option) => {
    option.addEventListener("mouseover", () => {
      highlightOption(select, option);
    });
  });

  select.addEventListener("click", (event) => {
    toggleOptList(select);
  });

  select.addEventListener("focus", (event) => {
    activeSelect(select, selectList);
  });

  select.addEventListener("blur", (event) => {
    deactivateSelect(select);
  });

  select.addEventListener("keyup", (event) => {
    if (event.key === "Escape") {
      deactivateSelect(select);
    }
  });
});
```

{{EmbedLiveSample("Ejemplo_en_vivo",120,130)}}

### Manejar el valor del control

A continuación, añadiremos código para actualizar el valor del control según la entrada del usuario y enviar el valor junto con los datos del formulario.

La forma más sencilla de hacerlo es usar un control nativo por debajo. Ese control se encargará de llevar el registro del valor con todos los controles integrados que ofrece el navegador, y el valor se enviará como de costumbre cuando se envíe un formulario. No tiene sentido reinventar la rueda.

Como vimos antes, ya usamos un control select nativo como alternativa por razones de accesibilidad; podemos sincronizar su valor con el de nuestro control personalizado:

```js
// Esta función actualiza el valor mostrado y lo sincroniza con el control nativo.
// Recibe dos parámetros:
// select: el nodo del DOM con la clase `select` que contiene el valor a actualizar
// index: el índice del valor que se debe seleccionar
function updateValue(select, index) {
  // Necesitamos obtener el control nativo correspondiente al control personalizado dado
  // En nuestro ejemplo, ese control nativo es hermano del control personalizado
  const nativeWidget = select.previousElementSibling;

  // También necesitamos obtener el contenedor del valor de nuestro control personalizado
  const value = select.querySelector(".value");

  // Y necesitamos la lista completa de opciones
  const optionList = select.querySelectorAll(".option");

  // Establecemos el índice seleccionado con el índice de nuestra elección
  nativeWidget.selectedIndex = index;

  // Actualizamos el contenedor del valor en consecuencia
  value.textContent = optionList[index].textContent;

  // Y resaltamos la opción correspondiente en nuestro control personalizado
  highlightOption(select, optionList[index]);
}

// Esta función devuelve el índice actualmente seleccionado en el control nativo
// Recibe un parámetro:
// select: el nodo del DOM con la clase `select` relacionado con el control nativo
function getIndex(select) {
  // Necesitamos acceder al control nativo correspondiente al control personalizado dado
  // En nuestro ejemplo, ese control nativo es hermano del control personalizado
  const nativeWidget = select.previousElementSibling;

  return nativeWidget.selectedIndex;
}
```

Con estas dos funciones, podemos vincular los controles nativos con los personalizados:

```js
const selectList = document.querySelectorAll(".select");

// Cada control personalizado necesita ser inicializado
selectList.forEach((select) => {
  const optionList = select.querySelectorAll(".option");
  const selectedIndex = getIndex(select);

  // Hacemos que nuestro control personalizado sea enfocable
  select.tabIndex = 0;

  // Hacemos que el control nativo ya no sea enfocable
  select.previousElementSibling.tabIndex = -1;

  // Nos aseguramos de que el valor seleccionado por defecto se muestre correctamente
  updateValue(select, selectedIndex);

  // Cada vez que el usuario hace clic en una opción, actualizamos el valor en consecuencia
  optionList.forEach((option, index) => {
    option.addEventListener("click", (event) => {
      updateValue(select, index);
    });
  });

  // Cada vez que el usuario usa el teclado en un control enfocado, actualizamos el valor en consecuencia
  select.addEventListener("keyup", (event) => {
    let index = getIndex(select);
    // Cuando el usuario pulsa la tecla Escape, desactivamos el control personalizado
    if (event.key === "Escape") {
      deactivateSelect(select);
    }

    // Cuando el usuario pulsa la flecha hacia abajo, saltamos a la siguiente opción
    if (event.key === "ArrowDown" && index < optionList.length - 1) {
      index++;
      // Prevenimos la acción por defecto de la pulsación de la flecha hacia abajo.
      // Sin esto, la página se desplazaría hacia abajo cuando se pulse la flecha hacia abajo.
      event.preventDefault();
    }

    // Cuando el usuario pulsa la flecha hacia arriba, saltamos a la opción anterior
    if (event.key === "ArrowUp" && index > 0) {
      index--;
      // Prevenimos la acción por defecto de la pulsación de la flecha hacia arriba.
      event.preventDefault();
    }
    if (event.key === "Enter" || event.key === " ") {
      // Si se pulsa Enter o Espacio, alternamos la lista de opciones
      toggleOptList(select);
    }

    updateValue(select, index);
  });
});
```

En el código anterior, fíjate en el uso de la propiedad [`tabIndex`](/es/docs/Web/API/HTMLElement/tabIndex). Establecer `select.previousElementSibling.tabIndex = -1` quita el control nativo de la navegación secuencial con el teclado, y establecer `select.tabIndex = 0` hace que el control personalizado sea enfocable, para que obtenga el foco cuando el usuario use el teclado o el ratón. Un tabindex negativo quita un elemento de la navegación secuencial con el teclado, pero todavía se le puede dar el foco mediante programación.

¡Con esto, hemos terminado!

#### Ejemplo en vivo

Consulta el [código fuente aquí](/es/docs/Learn_web_development/Extensions/Forms/How_to_build_custom_form_controls/Example_4).

```html hidden
<form class="no-widget">
  <select name="myFruit">
    <option>Cherry</option>
    <option>Lemon</option>
    <option>Banana</option>
    <option>Strawberry</option>
    <option>Apple</option>
  </select>

  <div class="select">
    <span class="value">Cherry</span>
    <ul class="optList hidden">
      <li class="option">Cherry</li>
      <li class="option">Lemon</li>
      <li class="option">Banana</li>
      <li class="option">Strawberry</li>
      <li class="option">Apple</li>
    </ul>
  </div>
</form>
```

```css hidden
.widget select,
.no-widget .select {
  position: absolute;
  left: -5000em;
  height: 0;
  overflow: hidden;
}

.select {
  position: relative;
  display: inline-block;
}

.select.active,
.select:focus {
  box-shadow: 0 0 3px 1px #227755;
  outline-color: transparent;
}

.select .optList {
  position: absolute;
  top: 100%;
  left: 0;
}

.select .optList.hidden {
  max-height: 0;
  visibility: hidden;
}

.select {
  font-size: 0.625em; /* 10px */
  font-family: "Verdana", "Arial", sans-serif;

  box-sizing: border-box;

  padding: 0.1em 2.5em 0.2em 0.5em; /* 1px 25px 2px 5px */
  width: 10em; /* 100px */

  border: 0.2em solid black; /* 2px */
  border-radius: 0.4em; /* 4px */

  box-shadow: 0 0.1em 0.2em rgb(0 0 0 / 45%); /* 0 1px 2px */

  background: linear-gradient(0deg, #e3e3e3, #fcfcfc 50%, #f0f0f0);
}

.select .value {
  display: inline-block;
  width: 100%;
  overflow: hidden;

  white-space: nowrap;
  text-overflow: ellipsis;
  vertical-align: top;
}

.select::after {
  content: "▼";
  position: absolute;
  z-index: 1;
  height: 100%;
  width: 2em; /* 20px */
  top: 0;
  right: 0;

  padding-top: 0.1em;

  box-sizing: border-box;

  text-align: center;

  border-left: 0.2em solid black;
  border-radius: 0 0.1em 0.1em 0;

  background-color: black;
  color: white;
}

.select .optList {
  z-index: 2;

  list-style: none;
  margin: 0;
  padding: 0;

  background: #f0f0f0;
  border: 0.2em solid black;
  border-top-width: 0.1em;
  border-radius: 0 0 0.4em 0.4em;

  box-shadow: 0 0.2em 0.4em rgb(0 0 0 / 40%);

  box-sizing: border-box;

  min-width: 100%;
  max-height: 10em; /* 100px */
  overflow-y: auto;
  overflow-x: hidden;
}

.select .option {
  padding: 0.2em 0.3em;
}

.select .highlight {
  background: black;
  color: white;
}
```

```js hidden
function deactivateSelect(select) {
  if (!select.classList.contains("active")) return;

  const optList = select.querySelector(".optList");

  optList.classList.add("hidden");
  select.classList.remove("active");
}

function activeSelect(select, selectList) {
  if (select.classList.contains("active")) return;

  selectList.forEach(deactivateSelect);
  select.classList.add("active");
}

function toggleOptList(select, show) {
  const optList = select.querySelector(".optList");

  optList.classList.toggle("hidden");
}

function highlightOption(select, option) {
  const optionList = select.querySelectorAll(".option");

  optionList.forEach((other) => {
    other.classList.remove("highlight");
  });

  option.classList.add("highlight");
}

function updateValue(select, index) {
  const nativeWidget = select.previousElementSibling;
  const value = select.querySelector(".value");
  const optionList = select.querySelectorAll(".option");

  nativeWidget.selectedIndex = index;
  value.textContent = optionList[index].textContent;
  highlightOption(select, optionList[index]);
}

function getIndex(select) {
  const nativeWidget = select.previousElementSibling;

  return nativeWidget.selectedIndex;
}

const form = document.querySelector("form");

form.classList.remove("no-widget");
form.classList.add("widget");

const selectList = document.querySelectorAll(".select");

selectList.forEach((select) => {
  const optionList = select.querySelectorAll(".option");

  optionList.forEach((option) => {
    option.addEventListener("mouseover", () => {
      highlightOption(select, option);
    });
  });

  select.addEventListener("click", (event) => {
    toggleOptList(select);
  });

  select.addEventListener("focus", (event) => {
    activeSelect(select, selectList);
  });

  select.addEventListener("blur", (event) => {
    deactivateSelect(select);
  });

  const selectedIndex = getIndex(select);

  select.tabIndex = 0;
  select.previousElementSibling.tabIndex = -1;

  updateValue(select, selectedIndex);

  optionList.forEach((option, index) => {
    option.addEventListener("click", (event) => {
      updateValue(select, index);
    });
  });

  select.addEventListener("keyup", (event) => {
    let index = getIndex(select);

    if (event.key === "Escape") {
      deactivateSelect(select);
    }
    if (event.key === "ArrowDown" && index < optionList.length - 1) {
      index++;
      event.preventDefault();
    }
    if (event.key === "ArrowUp" && index > 0) {
      index--;
      event.preventDefault();
    }

    if (event.key === "Enter" || event.key === " ") {
      toggleOptList(select);
    }

    updateValue(select, index);
  });
});
```

{{EmbedLiveSample("Ejemplo_en_vivo_2",120,130)}}

Pero espera un momento, ¿de verdad hemos terminado?

## Hacerlo accesible

Hemos construido algo que funciona y, aunque estamos lejos de un cuadro de selección con todas las funciones, funciona bien. Pero lo que hemos hecho no es más que trastear con el DOM. No tiene una semántica real y, aunque se parezca a un cuadro de selección, las tecnologías de asistencia no lo reconocerán como tal. En resumen, ¡este bonito cuadro de selección nuevo no es accesible!

Por suerte, hay una solución: [ARIA](/es/docs/Web/Accessibility/ARIA). ARIA significa "Accessible Rich Internet Applications" (aplicaciones de Internet enriquecidas y accesibles), y es [una especificación del W3C](https://w3c.github.io/aria/) diseñada específicamente para lo que estamos haciendo aquí: hacer que las aplicaciones web y los controles personalizados sean accesibles. Es un conjunto de atributos que extienden HTML para describir roles, estados y propiedades, lo que nos permite añadir la semántica que falta. Algunos se añaden en el HTML y otros se mantienen actualizados con JavaScript.

### El atributo `role`

El atributo clave usado por [ARIA](/es/docs/Web/Accessibility/ARIA) es el atributo [`role`](/es/docs/Web/Accessibility/ARIA/Guides/Techniques). El atributo [`role`](/es/docs/Web/Accessibility/ARIA/Guides/Techniques) acepta un valor que define para qué se usa un elemento. Cada rol define sus propios requisitos y comportamientos.

En nuestro ejemplo, el elemento `<div class="select">` usa [`role="combobox"`](/es/docs/Web/Accessibility/ARIA/Reference/Roles/combobox_role), que indica que el elemento presenta una lista de opciones que se puede expandir o contraer. También añadimos [`aria-haspopup="listbox"`](/es/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-haspopup) para declarar el tipo de ventana emergente, y [`aria-controls`](/es/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-controls) para apuntar al `id` de la lista de opciones.
Un listbox es el tipo de ventana emergente predeterminado de un combobox, así que `aria-haspopup="listbox"` no es obligatorio aquí; este ejemplo lo mantiene explícito.
Como el formulario inicializado puede contener más de un control personalizado, no escribimos estos ID directamente en el HTML: los ID duplicados romperían las referencias de ARIA. En su lugar, durante la inicialización, el JavaScript genera un `id` único para el listbox de cada control y para cada una de sus opciones, y establece `aria-controls` para que apunte al `id` generado del listbox.

El combobox y el listbox son hermanos dentro de un elemento contenedor neutro. El contenedor no tiene ningún rol de ARIA propio, y es el atributo `aria-controls` del combobox el que lo asocia con su listbox hermano.

El elemento `<ul>` usa [`role="listbox"`](/es/docs/Web/Accessibility/ARIA/Reference/Roles/listbox_role), que indica a las tecnologías de asistencia que el elemento presenta una lista de elementos seleccionables. Cada elemento `<li>` usa [`role="option"`](/es/docs/Web/Accessibility/ARIA/Reference/Roles/option_role).

Tanto el `<select>` nativo como el `<div>` personalizado reciben un atributo [`aria-label="Fruit"`](/es/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-label) para que las tecnologías de asistencia puedan anunciar un nombre significativo para el control. El listbox emergente también usa `aria-label="Fruit"` para proporcionar el nombre accesible que requiere el rol `listbox`.

El `<select>` nativo conserva su nombre accesible como alternativa sin JavaScript. Cuando JavaScript habilita el widget personalizado, el CSS final que se muestra más abajo quita el control nativo del renderizado, de la navegación con el foco y del árbol de accesibilidad, de modo que el combobox personalizado queda como el control accesible expuesto.

Para dar soporte a estos roles, actualizamos nuestro HTML así:

```html
<form class="no-widget">
  <select name="myFruit" aria-label="Fruit">
    <option>Cherry</option>
    <!-- ... -->
  </select>

  <div class="select-wrapper">
    <div
      class="select"
      role="combobox"
      aria-label="Fruit"
      aria-haspopup="listbox"
      aria-expanded="false">
      <span class="value">Cherry</span>
    </div>

    <ul class="optList hidden" role="listbox" aria-label="Fruit">
      <li class="option" role="option" aria-selected="true">Cherry</li>
      <li class="option" role="option" aria-selected="false">Lemon</li>
      <!-- ... -->
    </ul>
  </div>
</form>
```

> [!NOTE]
> En este tutorial mantenemos tanto el atributo `role` como el atributo
> `class`: el `role` aporta la semántica para las tecnologías de asistencia,
> mientras que la `class` la usan el CSS y el JavaScript. En una implementación
> más genérica, podrías usar en su lugar selectores como
> `[role="option"]`, siempre que actualices el CSS y el JavaScript de forma
> coherente.

En las primeras etapas, el control personalizado inactivo se mueve fuera de la
pantalla. En esas etapas todavía no tiene la semántica final de widget de ARIA,
así que exponerlo no crea un segundo control de formulario con nombre. En esta
versión final accesible, el control personalizado tiene semántica de combobox y
un nombre accesible. Por lo tanto, dejarlo en el árbol de accesibilidad antes de
que se ejecute JavaScript expondría tanto el `<select>` nativo como un combobox
personalizado inactivo. Para evitar esa duplicación, el ejemplo final oculta el
control que esté inactivo con `display: none`. El widget personalizado se oculta
completo, seleccionando su elemento contenedor en lugar de solo el combobox,
para que su listbox emergente también quede oculto:

```css
.widget select,
.no-widget .select-wrapper {
  display: none;
}
```

El contenedor también es el contexto de posicionamiento del listbox emergente,
que se posiciona de forma absoluta respecto a él:

```css
.select-wrapper {
  position: relative;
  display: inline-block;
}
```

El `<select>` nativo sigue asociado al formulario, y `updateValue()` mantiene
sincronizado su valor seleccionado para el envío del formulario.

### Los atributos `aria-selected` y `aria-activedescendant`

Usar el atributo [`role`](/es/docs/Web/Accessibility/ARIA/Guides/Techniques) no es suficiente. [ARIA](/es/docs/Web/Accessibility/ARIA) también ofrece muchos atributos de estado y de propiedad para que las tecnologías de asistencia puedan entender tu control.

El atributo `aria-selected` identifica la opción que el usuario eligió como selección actual; esto permite que las tecnologías de asistencia informen al usuario cuál es la selección actual. El atributo [`aria-activedescendant`](/es/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-activedescendant) del combobox identifica la opción que está activa y resaltada visualmente en ese momento, pero solo mientras el listbox está expandido. Como ambos atributos hacen referencia a una opción concreta, cada opción tiene un `id` único.

Las siguientes funciones colaboran para mantener sincronizados estos estados:

- `openOptList(select, activeIndex)` abre el listbox y, como parte de la apertura, establece la opción activa: asigna `"true"` a `aria-expanded`, quita la clase `hidden`, añade la clase `active` y usa `highlightOption()` para alinear el resaltado visual y `aria-activedescendant` con la opción que está en `activeIndex`.
- `commitActiveOption(select)` elige la opción activa en ese momento llamando a `updateValue()`. Si el listbox está cerrado o no se encuentra la opción activa, termina sin cambiar nada; no se encarga de cerrar el listbox.
- `closeOptList(select)` cierra el listbox: restablece el resaltado visual de la opción elegida mediante `highlightOption()`, oculta el listbox, quita la clase `active`, asigna `"false"` a `aria-expanded` y elimina `aria-activedescendant`.
- `cancelSelection(select)` es el camino de Escape: deja sin cambios el valor elegido y cierra mediante `closeOptList()`, que restablece la opción elegida como resaltado visual activo antes de contraer el listbox.
- `highlightOption(select, option)` actualiza el resaltado visual activo de la opción que recibe y, mientras el listbox está expandido, también actualiza `aria-activedescendant`. Por sí sola no cambia `aria-selected` ni el `selectedIndex` del `<select>` nativo; estos solo cambian mediante `updateValue()`.
- `updateValue()` es el único lugar donde cambia la opción elegida: actualiza `aria-selected`, el `selectedIndex` nativo, el valor visible, el resaltado visual y (mientras está expandido) `aria-activedescendant`.

Cuando el listbox está abierto, las teclas de flecha mueven el resaltado activo y `aria-activedescendant` mediante `highlightOption()`; nunca llaman a `updateValue()` y, por lo tanto, nunca cambian `aria-selected` ni el valor del `<select>` nativo. Pasar el ratón sobre una opción solo cambia su apariencia mediante CSS; no cambia `aria-activedescendant`, `aria-selected`, el `selectedIndex` del `<select>` nativo ni el valor elegido. La respuesta visual al pasar el ratón está en una sola regla CSS, aplicada a las opciones que no son la opción activa:

```css
.select-wrapper .option:not(.highlight):hover {
  background-color: rgb(0 0 0 / 10%);
}
```

Consulta el código más abajo, en [Actualizar el estado expandido](#actualizar_el_estado_expandido).

`updateValue()` es el único lugar donde cambia la opción elegida:

```js
function updateValue(select, index) {
  const wrapper = select.parentElement;
  const nativeWidget = wrapper.previousElementSibling;
  const value = select.querySelector(".value");
  const optionList = wrapper.querySelectorAll(".option");

  nativeWidget.selectedIndex = index;
  value.textContent = optionList[index].textContent;

  optionList.forEach((option, optionIndex) => {
    const isSelected = optionIndex === index;
    option.classList.toggle("highlight", isSelected);
    option.setAttribute("aria-selected", String(isSelected));

    if (isSelected) {
      if (select.getAttribute("aria-expanded") === "true") {
        select.setAttribute("aria-activedescendant", option.id);
      } else {
        select.removeAttribute("aria-activedescendant");
      }
    }
  });
}
```

`highlightOption()` mantiene `aria-activedescendant` sincronizado con el resaltado visual mientras el listbox está abierto:

```js
function highlightOption(select, option) {
  const wrapper = select.parentElement;
  const optionList = wrapper.querySelectorAll(".option");

  optionList.forEach((other) => {
    other.classList.remove("highlight");
  });

  option.classList.add("highlight");

  if (select.getAttribute("aria-expanded") === "true") {
    select.setAttribute("aria-activedescendant", option.id);
  }
}
```

Podría parecer más sencillo dejar que un lector de pantalla se enfoque en el select oculto fuera de pantalla e ignore el nuestro con estilo propio, pero no deberías depender de un select nativo fuera de pantalla como único control accesible. Los lectores de pantalla no se limitan a personas ciegas; las personas con baja visión, e incluso con visión perfecta, también los usan. Por esta razón, es importante sincronizar los atributos ARIA con el estado visual.

### Mantener visible la opción activa

Un listbox con muchas opciones puede ser más alto que el espacio disponible, así que la opción activa debería seguir visible en dos lugares: dentro del área de desplazamiento del listbox y en la página. Dos funciones auxiliares se encargan de ello:

```js
// Esta función desplaza el propio listbox para que la opción indicada sea
// visible dentro del área de desplazamiento del listbox.
// Recibe dos parámetros:
// select: el nodo del DOM con la clase `select` relacionado con el control nativo
// option: la opción que debe ser visible dentro del listbox
function scrollOptionIntoListbox(select, option) {
  const optList = select.parentElement.querySelector(".optList");
  const optionRect = option.getBoundingClientRect();
  const listRect = optList.getBoundingClientRect();

  if (optionRect.top < listRect.top) {
    optList.scrollTop -= listRect.top - optionRect.top;
  } else if (optionRect.bottom > listRect.bottom) {
    optList.scrollTop += optionRect.bottom - listRect.bottom;
  }
}

// Esta función mantiene visible la opción indicada mientras el listbox está abierto.
// Desplaza el listbox como se describió arriba y luego desplaza también
// la página, pero solo si la opción todavía no es visible en el viewport.
// Recibe dos parámetros:
// select: el nodo del DOM con la clase `select` relacionado con el control nativo
// option: la opción que debe seguir visible
function keepOptionVisible(select, option) {
  scrollOptionIntoListbox(select, option);
  option.scrollIntoView({ block: "nearest" });
}
```

`scrollOptionIntoListbox()` mueve la posición de desplazamiento del listbox para que la opción indicada siga visible dentro de él. Se ejecuta cada vez que se abre el listbox, ya sea con el teclado o con un puntero, para que la opción en la que se abre el listbox siempre sea visible. `keepOptionVisible()` la llama y luego desplaza también la página, pero solo cuando la opción todavía no es visible en el viewport. Se usa mientras el listbox ya está abierto y el teclado mueve la opción activa, para que la opción a la que apunta `aria-activedescendant` siga a la vista.

### Actualizar el estado expandido

El atributo [`aria-expanded`](/es/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-expanded) indica si la lista de opciones está abierta o cerrada en ese momento. El estado de la ventana emergente se cambia con las funciones auxiliares separadas `openOptList()` y `closeOptList()`, en lugar de una sola función que abre y cierra la lista. `openOptList()` abre la lista directamente, asigna `"true"` a `aria-expanded` y usa `highlightOption()` para alinear el resaltado visual y `aria-activedescendant` con la opción del `activeIndex` que recibió. `closeOptList()` asigna `"false"` a `aria-expanded` y elimina `aria-activedescendant`. `openOptList()` comprueba la opción solicitada antes de abrir el listbox, así que un listbox abierto siempre tiene una opción activa:

```js
function openOptList(select, activeIndex) {
  const wrapper = select.parentElement;
  const optList = wrapper.querySelector(".optList");
  const optionList = optList.querySelectorAll(".option");

  // Comprobamos la opción activa solicitada antes de abrir el listbox.
  // Si el índice no es válido, dejamos el listbox cerrado.
  if (
    !Number.isInteger(activeIndex) ||
    activeIndex < 0 ||
    activeIndex >= optionList.length
  ) {
    return;
  }

  optList.classList.remove("hidden");
  select.classList.add("active");
  select.setAttribute("aria-expanded", "true");

  highlightOption(select, optionList[activeIndex]);
  scrollOptionIntoListbox(select, optionList[activeIndex]);
}

function commitActiveOption(select) {
  if (select.getAttribute("aria-expanded") !== "true") {
    return;
  }

  const wrapper = select.parentElement;
  const optionList = wrapper.querySelectorAll(".option");
  const activeId = select.getAttribute("aria-activedescendant");
  const activeIndex = [...optionList].findIndex(
    (option) => option.id === activeId,
  );

  if (activeIndex === -1) {
    return;
  }

  updateValue(select, activeIndex);
}

function closeOptList(select) {
  // Usamos aria-expanded para comprobar si el listbox está abierto.
  // openOptList() y closeOptList() mantienen las clases .active y .hidden
  // sincronizadas con ese estado.
  if (select.getAttribute("aria-expanded") !== "true") {
    return;
  }

  const wrapper = select.parentElement;
  const optionList = wrapper.querySelectorAll(".option");
  const committedOption = optionList[getIndex(select)];
  if (committedOption) {
    highlightOption(select, committedOption);
  }

  const optList = wrapper.querySelector(".optList");

  optList.classList.add("hidden");
  select.classList.remove("active");
  select.setAttribute("aria-expanded", "false");
  select.removeAttribute("aria-activedescendant");
}

function cancelSelection(select) {
  if (select.getAttribute("aria-expanded") !== "true") {
    return;
  }

  closeOptList(select);
}
```

No todas las formas de cerrar la lista hacen lo mismo. Pulsar <kbd>Enter</kbd>, <kbd>Espacio</kbd> o <kbd>Tab</kbd>, mover el foco a otra parte o hacer clic en una opción primero elige la opción activa llamando a `commitActiveOption()` y luego cierra la lista con `closeOptList()`. Mientras el listbox está expandido, <kbd>Escape</kbd> llama a `cancelSelection()`, que cierra la lista sin cambiar el valor. Hacer clic en el combobox mientras la lista está abierta solo llama a `closeOptList()`. En todos los casos, `closeOptList()` restablece la opción elegida como resaltado activo, oculta el listbox añadiendo la clase `hidden`, quita la clase `active`, asigna `"false"` a `aria-expanded` y elimina `aria-activedescendant`, para que el combobox contraído no haga referencia a una opción dentro de un listbox oculto.

La clase `active` sigue al estado expandido: `openOptList()` la añade al abrir y `closeOptList()` la quita al cerrar. La función auxiliar complementaria `deactivateOtherSelects()`, sucesora renombrada de la función `activeSelect()` anterior, sigue cumpliendo el mismo propósito que en la primera etapa didáctica: cuando un control recibe el foco, cierra los demás controles personalizados abiertos en la página llamando a `closeOptList()` en cada uno de ellos:

```js
function deactivateOtherSelects(select, selectList) {
  selectList.forEach((other) => {
    if (other !== select) {
      closeOptList(other);
    }
  });
}
```

### Interacción con el teclado

Para que sea accesible con el teclado, el control debe poder manejarse con el teclado. Escuchamos los eventos `keydown` y usamos una sentencia `switch` para manejar las siguientes teclas:

- <kbd>ArrowDown</kbd>: si está contraído, abre el listbox con la opción elegida actualmente como opción activa; si está expandido, mueve la opción activa a la siguiente opción sin cambiar el valor elegido
- <kbd>ArrowUp</kbd>: si está contraído, abre el listbox con la opción elegida actualmente como opción activa; si está expandido, mueve la opción activa a la opción anterior sin cambiar el valor elegido
- <kbd>Home</kbd>: si está contraído, abre el listbox con la primera opción como opción activa; si está expandido, mueve la opción activa a la primera opción sin cambiar el valor elegido
- <kbd>End</kbd>: si está contraído, abre el listbox con la última opción como opción activa; si está expandido, mueve la opción activa a la última opción sin cambiar el valor elegido
- <kbd>Enter</kbd> / <kbd>Espacio</kbd>: si está contraído, abre el listbox con la opción elegida actualmente como opción activa; si está expandido, elige la opción activa y cierra
- <kbd>Tab</kbd>: si está expandido, elige la opción activa y cierra; en caso contrario, permite el movimiento normal del foco
- <kbd>Escape</kbd>: si está expandido, conserva el valor elegido anteriormente, restablece el estado activo y el resaltado en la opción elegida, y cierra; si está contraído, la tecla se deja a la página

Las teclas de navegación (<kbd>ArrowDown</kbd>, <kbd>ArrowUp</kbd>, <kbd>Home</kbd>, <kbd>End</kbd>) y las teclas que eligen una opción (<kbd>Enter</kbd>, <kbd>Espacio</kbd>) llaman a `event.preventDefault()` para evitar el desplazamiento o el envío del formulario predeterminados del navegador. Cuando el select personalizado está contraído, estas teclas abren el listbox mediante `openOptList()` sin cambiar el valor elegido. Una vez abierto el listbox, <kbd>ArrowDown</kbd> y <kbd>ArrowUp</kbd> parten de la opción activa resaltada en ese momento y no de la opción elegida, de modo que la navegación con el teclado continúa desde la opción activa establecida al abrir o en la navegación anterior. El índice de partida lo calcula una pequeña función auxiliar, `getActiveIndex()`, que recurre a la opción elegida que devuelve `getIndex()` cuando el listbox está contraído o cuando el descendiente activo falta o ya no coincide con ninguna opción:

```js
function getActiveIndex(select, optionList) {
  if (select.getAttribute("aria-expanded") === "true") {
    const activeId = select.getAttribute("aria-activedescendant");
    const index = [...optionList].findIndex((option) => option.id === activeId);

    if (index !== -1) {
      return index;
    }
  }

  return getIndex(select);
}
```

El comportamiento de navegación y selección admitido se basa en el [ejemplo de combobox de solo selección de WAI-ARIA APG](https://www.w3.org/WAI/ARIA/apg/patterns/combobox/examples/combobox-select-only/): una ventana emergente que se abre con una opción inicial elegida, teclas de navegación que mueven la opción activa sin cambiar el valor elegido y teclas de aceptación que eligen la opción activa y cierran. Esta lección se centra en esas interacciones básicas; interacciones adicionales como la búsqueda al escribir, <kbd>PageUp</kbd>/<kbd>PageDown</kbd> y <kbd>Alt</kbd>+<kbd>Flecha</kbd> quedan fuera de la implementación mostrada.

El manejador de `keydown` usa la función auxiliar anterior para obtener su índice de partida. Cuando el listbox está abierto, las teclas de flecha solo mueven la opción activa mediante `highlightOption()`; nunca llaman a `updateValue()`, así que nunca cambian el valor elegido. Cada paso de navegación va seguido de `keepOptionVisible()`, para que la opción a la que apunta `aria-activedescendant` siga visible dentro del listbox y en la página:

```js
select.addEventListener("keydown", (event) => {
  if (event.key === "Tab") {
    if (select.getAttribute("aria-expanded") === "true") {
      commitActiveOption(select);
      closeOptList(select);
    }
    return;
  }

  let index = getActiveIndex(select, optionList);
  const expanded = select.getAttribute("aria-expanded") === "true";

  switch (event.key) {
    case "ArrowDown":
      event.preventDefault();

      if (!expanded) {
        openOptList(select, getIndex(select));
        break;
      }

      if (index < optionList.length - 1) {
        index++;
        highlightOption(select, optionList[index]);
        keepOptionVisible(select, optionList[index]);
      }
      break;

    case "ArrowUp":
      event.preventDefault();

      if (!expanded) {
        openOptList(select, getIndex(select));
        break;
      }

      if (index > 0) {
        index--;
        highlightOption(select, optionList[index]);
        keepOptionVisible(select, optionList[index]);
      }
      break;

    case "Home":
      event.preventDefault();

      if (!expanded) {
        openOptList(select, 0);
        break;
      }

      highlightOption(select, optionList[0]);
      keepOptionVisible(select, optionList[0]);
      break;

    case "End":
      event.preventDefault();

      if (!expanded) {
        openOptList(select, optionList.length - 1);
        break;
      }

      highlightOption(select, optionList[optionList.length - 1]);
      keepOptionVisible(select, optionList[optionList.length - 1]);
      break;

    case "Enter":
    case " ":
      event.preventDefault();

      if (!expanded) {
        openOptList(select, getIndex(select));
        break;
      }

      commitActiveOption(select);
      closeOptList(select);
      break;

    case "Escape":
      if (expanded) {
        event.preventDefault();
        cancelSelection(select);
      }
      break;
    default:
    // Ignorar las demás teclas
  }
});
```

### Manejo del foco y de los clics

Una buena gestión del foco garantiza que la lista de opciones se abra y se cierre de forma predecible. Cuando el control personalizado recibe el foco, desactivamos los demás selects abiertos. Al perder el foco (`blur`), si el listbox está abierto, elegimos la opción activa y lo cerramos; si el listbox ya está cerrado, dejamos el valor como está.

En cuanto a la interacción con el ratón, pasar el ratón sobre una opción solo cambia su apariencia mediante CSS (`.select-wrapper .option:not(.highlight):hover`); no cambia la opción activa ni el valor elegido. Añadimos a cada opción un manejador de `mousedown` que llama a `event.preventDefault()` para evitar que el clic provoque un evento `blur` en el contenedor. El manejador de `click` de cada opción llama explícitamente a `highlightOption()` sobre la opción en la que se hizo clic para convertirla en la opción activa, luego llama a `commitActiveOption()` y a `closeOptList()`, y devuelve el foco al control. Como el listbox es hermano del combobox y no un descendiente, un clic en una opción nunca llega al manejador de clic del propio combobox, así que el manejador no necesita detener la propagación del evento. Como salir del control elige la opción activa en ese momento, mover el foco a otra parte después de solo pasar el ratón por encima elige la opción que estaba activa antes (la establecida al abrir o con la navegación con el teclado), no la opción sobre la que se pasó el ratón:

```js
optionList.forEach((option, index) => {
  option.addEventListener("mousedown", (event) => {
    event.preventDefault();
  });

  option.addEventListener("click", (event) => {
    highlightOption(select, optionList[index]);
    commitActiveOption(select);
    closeOptList(select);
    select.focus();
  });
});

select.addEventListener("click", () => {
  if (select.getAttribute("aria-expanded") === "true") {
    closeOptList(select);
    return;
  }
  openOptList(select, getIndex(select));
});
```

Abrir con un puntero sigue el mismo principio de punto de partida que <kbd>ArrowDown</kbd> y <kbd>ArrowUp</kbd>: mientras el listbox está cerrado, ninguna de estas interacciones se mueve por las opciones; todas abren el listbox con la opción elegida actualmente como opción activa.

El elemento `<select>` nativo se mantiene sincronizado mediante `nativeWidget.selectedIndex = index` dentro de `updateValue()`, lo que garantiza que los datos del formulario sigan siendo correctos incluso cuando se usa el control personalizado.

A continuación está el resultado final de todos estos cambios (te harás una mejor idea probándolo con una tecnología de asistencia como [NVDA](https://www.nvaccess.org/) o [VoiceOver](https://www.apple.com/accessibility/features/?vision)).

El formulario cambia al estado `widget` solo después de que se hayan inicializado todos los selects personalizados. Si la inicialización síncrona se detiene antes de ese punto, el estado original `no-widget` mantiene disponibles los controles nativos.

#### Ejemplo en vivo

Consulta el [código fuente completo aquí](/es/docs/Learn_web_development/Extensions/Forms/How_to_build_custom_form_controls/Example_5).

```html hidden
<form class="no-widget">
  <select name="myFruit" aria-label="Fruit">
    <option>Cherry</option>
    <option>Lemon</option>
    <option>Banana</option>
    <option>Strawberry</option>
    <option>Apple</option>
  </select>

  <div class="select-wrapper">
    <div
      class="select"
      role="combobox"
      aria-label="Fruit"
      aria-haspopup="listbox"
      aria-expanded="false">
      <span class="value">Cherry</span>
    </div>

    <ul class="optList hidden" role="listbox" aria-label="Fruit">
      <li class="option" role="option" aria-selected="true">Cherry</li>
      <li class="option" role="option" aria-selected="false">Lemon</li>
      <li class="option" role="option" aria-selected="false">Banana</li>
      <li class="option" role="option" aria-selected="false">Strawberry</li>
      <li class="option" role="option" aria-selected="false">Apple</li>
    </ul>
  </div>
</form>
```

```css hidden
.widget select,
.no-widget .select-wrapper {
  display: none;
}

.select-wrapper {
  position: relative;
  display: inline-block;
}

.select {
  position: relative;
  display: inline-block;
}

.select.active,
.select:focus {
  box-shadow: 0 0 3px 1px #227755;
  outline-color: transparent;
}

.select-wrapper .optList {
  position: absolute;
  top: 100%;
  left: 0;
}

.select-wrapper .optList.hidden {
  max-height: 0;
  visibility: hidden;
}

.select {
  font-size: 0.625em; /* 10px */
  font-family: "Verdana", "Arial", sans-serif;

  box-sizing: border-box;

  padding: 0.1em 2.5em 0.2em 0.5em; /* 1px 25px 2px 5px */
  width: 10em; /* 100px */

  border: 0.2em solid black; /* 2px */
  border-radius: 0.4em; /* 4px */

  box-shadow: 0 0.1em 0.2em rgb(0 0 0 / 45%); /* 0 1px 2px */

  background: linear-gradient(0deg, #e3e3e3, #fcfcfc 50%, #f0f0f0);
}

.select .value {
  display: inline-block;
  width: 100%;
  overflow: hidden;

  white-space: nowrap;
  text-overflow: ellipsis;
  vertical-align: top;
}

.select::after {
  content: "▼";
  position: absolute;
  z-index: 1;
  height: 100%;
  width: 2em; /* 20px */
  top: 0;
  right: 0;

  padding-top: 0.1em;

  box-sizing: border-box;

  text-align: center;

  border-left: 0.2em solid black;
  border-radius: 0 0.1em 0.1em 0;

  background-color: black;
  color: white;
}

.select-wrapper .optList {
  z-index: 2;

  list-style: none;
  margin: 0;
  padding: 0;

  background: #f0f0f0;
  border: 0.2em solid black;
  border-top-width: 0.1em;
  border-radius: 0 0 0.4em 0.4em;

  box-shadow: 0 0.2em 0.4em rgb(0 0 0 / 40%);

  box-sizing: border-box;

  min-width: 100%;
  max-height: 10em; /* 100px */
  overflow-y: auto;
  overflow-x: hidden;
}

.select-wrapper .option {
  padding: 0.2em 0.3em;
}

.select-wrapper .highlight {
  background: black;
  color: white;
}

.select-wrapper .option:not(.highlight):hover {
  background-color: rgb(0 0 0 / 10%);
}
```

```js hidden
// --------------------------- //
// Definiciones de funciones   //
// --------------------------- //

function openOptList(select, activeIndex) {
  const wrapper = select.parentElement;
  const optList = wrapper.querySelector(".optList");
  const optionList = optList.querySelectorAll(".option");

  // Comprobamos la opción activa solicitada antes de abrir el listbox.
  // Si el índice no es válido, dejamos el listbox cerrado.
  if (
    !Number.isInteger(activeIndex) ||
    activeIndex < 0 ||
    activeIndex >= optionList.length
  ) {
    return;
  }

  optList.classList.remove("hidden");
  select.classList.add("active");
  select.setAttribute("aria-expanded", "true");

  highlightOption(select, optionList[activeIndex]);
  scrollOptionIntoListbox(select, optionList[activeIndex]);
}

function commitActiveOption(select) {
  if (select.getAttribute("aria-expanded") !== "true") {
    return;
  }

  const wrapper = select.parentElement;
  const optionList = wrapper.querySelectorAll(".option");
  const activeId = select.getAttribute("aria-activedescendant");
  const activeIndex = [...optionList].findIndex(
    (option) => option.id === activeId,
  );

  if (activeIndex === -1) {
    return;
  }

  updateValue(select, activeIndex);
}

function closeOptList(select) {
  // Usamos aria-expanded para comprobar si el listbox está abierto.
  // openOptList() y closeOptList() mantienen las clases .active y .hidden
  // sincronizadas con ese estado.
  if (select.getAttribute("aria-expanded") !== "true") {
    return;
  }

  const wrapper = select.parentElement;
  const optionList = wrapper.querySelectorAll(".option");
  const committedOption = optionList[getIndex(select)];
  if (committedOption) {
    highlightOption(select, committedOption);
  }

  const optList = wrapper.querySelector(".optList");

  optList.classList.add("hidden");
  select.classList.remove("active");
  select.setAttribute("aria-expanded", "false");
  select.removeAttribute("aria-activedescendant");
}

function cancelSelection(select) {
  if (select.getAttribute("aria-expanded") !== "true") {
    return;
  }

  closeOptList(select);
}

function deactivateOtherSelects(select, selectList) {
  selectList.forEach((other) => {
    if (other !== select) {
      closeOptList(other);
    }
  });
}

function highlightOption(select, option) {
  const wrapper = select.parentElement;
  const optionList = wrapper.querySelectorAll(".option");

  optionList.forEach((other) => {
    other.classList.remove("highlight");
  });

  option.classList.add("highlight");

  if (select.getAttribute("aria-expanded") === "true") {
    select.setAttribute("aria-activedescendant", option.id);
  }
}

// Esta función desplaza el propio listbox para que la opción indicada sea
// visible dentro del área de desplazamiento del listbox.
// Recibe dos parámetros:
// select : el nodo del DOM con la clase `select` relacionado con el control nativo
// option : la opción que debe ser visible dentro del listbox
function scrollOptionIntoListbox(select, option) {
  const optList = select.parentElement.querySelector(".optList");
  const optionRect = option.getBoundingClientRect();
  const listRect = optList.getBoundingClientRect();

  if (optionRect.top < listRect.top) {
    optList.scrollTop -= listRect.top - optionRect.top;
  } else if (optionRect.bottom > listRect.bottom) {
    optList.scrollTop += optionRect.bottom - listRect.bottom;
  }
}

// Esta función mantiene visible la opción indicada mientras el listbox está abierto.
// Desplaza el listbox como se describió arriba y luego desplaza también
// la página, pero solo si la opción todavía no es visible en el viewport.
// Recibe dos parámetros:
// select : el nodo del DOM con la clase `select` relacionado con el control nativo
// option : la opción que debe seguir visible
function keepOptionVisible(select, option) {
  scrollOptionIntoListbox(select, option);
  option.scrollIntoView({ block: "nearest" });
}

function updateValue(select, index) {
  const wrapper = select.parentElement;
  const nativeWidget = wrapper.previousElementSibling;
  const value = select.querySelector(".value");
  const optionList = wrapper.querySelectorAll(".option");

  nativeWidget.selectedIndex = index;
  value.textContent = optionList[index].textContent;

  optionList.forEach((option, optionIndex) => {
    const isSelected = optionIndex === index;
    option.classList.toggle("highlight", isSelected);
    option.setAttribute("aria-selected", String(isSelected));

    if (isSelected) {
      if (select.getAttribute("aria-expanded") === "true") {
        select.setAttribute("aria-activedescendant", option.id);
      } else {
        select.removeAttribute("aria-activedescendant");
      }
    }
  });
}

function getIndex(select) {
  const nativeWidget = select.parentElement.previousElementSibling;

  return nativeWidget.selectedIndex;
}

// Esta función devuelve el índice de la opción activa en el listbox
// cuando el select personalizado está expandido. Mientras el listbox está abierto,
// `aria-activedescendant` identifica la opción activa, y la navegación con el teclado
// continúa desde esa opción. Si el listbox está cerrado, o si no se encuentra
// ninguna opción activa que coincida, usamos la opción elegida actualmente que devuelve
// `getIndex()`.
// Recibe dos parámetros:
// select: el nodo del DOM con la clase `select` relacionado con el control nativo
// optionList: la lista de opciones del control personalizado indicado
function getActiveIndex(select, optionList) {
  if (select.getAttribute("aria-expanded") === "true") {
    const activeId = select.getAttribute("aria-activedescendant");
    const index = [...optionList].findIndex((option) => option.id === activeId);

    if (index !== -1) {
      return index;
    }
  }

  return getIndex(select);
}

// ---------------------- //
// Asociación de eventos  //
// ---------------------- //

const form = document.querySelector("form");

const selectList = form.querySelectorAll(".select");

selectList.forEach((select, selectIndex) => {
  const wrapper = select.parentElement;
  const optList = wrapper.querySelector(".optList");
  const optionList = optList.querySelectorAll(".option");
  const selectedIndex = getIndex(select);

  select.tabIndex = 0;

  const listboxId = `custom-select-${selectIndex}-listbox`;
  optList.id = listboxId;
  select.setAttribute("aria-controls", listboxId);

  optionList.forEach((option, optionIndex) => {
    option.id = `custom-select-${selectIndex}-option-${optionIndex}`;
  });

  updateValue(select, selectedIndex);

  optionList.forEach((option, index) => {
    option.addEventListener("mousedown", (event) => {
      event.preventDefault();
    });

    option.addEventListener("click", (event) => {
      highlightOption(select, optionList[index]);
      commitActiveOption(select);
      closeOptList(select);
      select.focus();
    });
  });

  select.addEventListener("click", () => {
    if (select.getAttribute("aria-expanded") === "true") {
      closeOptList(select);
      return;
    }
    openOptList(select, getIndex(select));
  });

  select.addEventListener("focus", () => {
    deactivateOtherSelects(select, selectList);
  });

  select.addEventListener("blur", () => {
    if (select.getAttribute("aria-expanded") === "true") {
      commitActiveOption(select);
      closeOptList(select);
    }
  });

  select.addEventListener("keydown", (event) => {
    if (event.key === "Tab") {
      if (select.getAttribute("aria-expanded") === "true") {
        commitActiveOption(select);
        closeOptList(select);
      }
      return;
    }

    let index = getActiveIndex(select, optionList);
    const expanded = select.getAttribute("aria-expanded") === "true";

    switch (event.key) {
      case "ArrowDown":
        event.preventDefault();

        if (!expanded) {
          openOptList(select, getIndex(select));
          break;
        }

        if (index < optionList.length - 1) {
          index++;
          highlightOption(select, optionList[index]);
          keepOptionVisible(select, optionList[index]);
        }
        break;

      case "ArrowUp":
        event.preventDefault();

        if (!expanded) {
          openOptList(select, getIndex(select));
          break;
        }

        if (index > 0) {
          index--;
          highlightOption(select, optionList[index]);
          keepOptionVisible(select, optionList[index]);
        }
        break;

      case "Home":
        event.preventDefault();

        if (!expanded) {
          openOptList(select, 0);
          break;
        }

        highlightOption(select, optionList[0]);
        keepOptionVisible(select, optionList[0]);
        break;

      case "End":
        event.preventDefault();

        if (!expanded) {
          openOptList(select, optionList.length - 1);
          break;
        }

        highlightOption(select, optionList[optionList.length - 1]);
        keepOptionVisible(select, optionList[optionList.length - 1]);
        break;

      case "Enter":
      case " ":
        event.preventDefault();

        if (!expanded) {
          openOptList(select, getIndex(select));
          break;
        }

        commitActiveOption(select);
        closeOptList(select);
        break;

      case "Escape":
        if (expanded) {
          event.preventDefault();
          cancelSelection(select);
        }
        break;
      default:
      // Ignorar las demás teclas
    }
  });
});

if (selectList.length > 0) {
  form.classList.remove("no-widget");
  form.classList.add("widget");
}
```

{{EmbedLiveSample("Ejemplo_en_vivo_3",120,130)}}

El código de este ejemplo todavía se puede mejorar para hacerlo más genérico y reutilizable. El primer argumento de todas las funciones es el mismo, lo que significa que todas necesitan el mismo contexto. Como ejercicio, intenta construir un objeto para compartir ese contexto.

## Un enfoque alternativo: usar botones de radio

En el ejemplo anterior, reinventamos un elemento {{htmlelement('select')}} usando HTML, CSS y JavaScript no semánticos. Nuestro widget personalizado selecciona una opción entre un número limitado de ellas; esto ofrece la misma funcionalidad que un grupo de botones {{htmlelement('input/radio', 'radio')}}.

Por lo tanto, podríamos reinventarlo usando botones de radio; veamos esta opción.

Podemos empezar con una lista desordenada completamente semántica y accesible de botones {{htmlelement('input/radio','radio')}}, cada uno con su {{htmlelement('label')}} asociada, etiquetando todo el grupo con un par {{htmlelement('fieldset')}} y {{htmlelement('legend')}} semánticamente apropiado.

```html
<fieldset>
  <legend>Pick a fruit</legend>
  <ul class="styledSelect">
    <li>
      <input
        type="radio"
        name="fruit"
        value="Cherry"
        id="fruitCherry"
        checked />
      <label for="fruitCherry">Cherry</label>
    </li>
    <li>
      <input type="radio" name="fruit" value="Lemon" id="fruitLemon" />
      <label for="fruitLemon">Lemon</label>
    </li>
    <li>
      <input type="radio" name="fruit" value="Banana" id="fruitBanana" />
      <label for="fruitBanana">Banana</label>
    </li>
    <li>
      <input
        type="radio"
        name="fruit"
        value="Strawberry"
        id="fruitStrawberry" />
      <label for="fruitStrawberry">Strawberry</label>
    </li>
    <li>
      <input type="radio" name="fruit" value="Apple" id="fruitApple" />
      <label for="fruitApple">Apple</label>
    </li>
  </ul>
</fieldset>
```

Aplicaremos un poco de estilo a la lista de botones de radio (no al legend/fieldset) para que se parezca un poco al ejemplo anterior, solo para mostrar que se puede hacer:

```css
.styledSelect {
  display: inline-block;
  padding: 0;
}
.styledSelect li {
  list-style-type: none;
  padding: 0;
  display: flex;
}
.styledSelect [type="radio"] {
  position: absolute;
  left: -100vw;
  top: -100vh;
}
.styledSelect label {
  margin: 0;
  line-height: 2;
  padding-left: 4px;
}
.styledSelect:not(:focus-within) input:not(:checked) + label {
  height: 0;
  outline-color: transparent;
  overflow: hidden;
}
.styledSelect:not(:focus-within) input:checked + label {
  border: 0.2em solid black;
  border-radius: 0.4em;
  box-shadow: 0 0.1em 0.2em rgb(0 0 0 / 45%);
}
.styledSelect:not(:focus-within) input:checked + label::after {
  content: "▼";
  background: black;
  float: right;
  color: white;
  padding: 0 4px;
  margin: 0 -4px 0 4px;
}
.styledSelect:focus-within {
  border: 0.2em solid black;
  border-radius: 0.4em;
  box-shadow: 0 0.1em 0.2em rgb(0 0 0 / 45%);
}
.styledSelect:focus-within input:checked + label {
  background-color: #333333;
  color: white;
  width: 100%;
}
```

Sin JavaScript y con solo un poco de CSS, podemos dar estilo a los botones de radio para mostrar únicamente el elemento marcado. Cuando el foco está dentro del `<ul>` en el `<fieldset>`, la lista se abre, y las flechas arriba y abajo (y también izquierda y derecha) permiten seleccionar el elemento anterior y el siguiente. Pruébalo:

{{EmbedLiveSample("Un_enfoque_alternativo_usar_botones_de_radio",200,240)}}

Esto funciona, hasta cierto punto, sin JavaScript. Hemos creado un control similar a nuestro widget personalizado que funciona incluso si el JavaScript falla. Parece una gran solución, ¿verdad? Bueno, no del todo. Funciona con el teclado, pero no como se esperaría con un clic de ratón. Probablemente tenga más sentido usar los estándares web como base para los controles personalizados en lugar de depender de frameworks para crear elementos sin semántica nativa. Sin embargo, nuestro control no tiene la misma funcionalidad que un `<select>` tiene de forma nativa.

Por el lado positivo, este control es totalmente accesible para un lector de pantalla y totalmente navegable mediante el teclado. Sin embargo, este control no es un reemplazo de {{htmlelement('select')}}. Hay funcionalidad que difiere o que falta. Por ejemplo, las cuatro flechas permiten navegar por las opciones, pero al pulsar la flecha hacia abajo cuando el usuario está en el último botón, lo lleva al primer botón; no se detiene en la parte superior e inferior de la lista de opciones como lo hace un `<select>`.

Dejaremos añadir esta funcionalidad faltante como ejercicio para el lector.

## Conclusión

En este artículo hemos construido un control de formulario personalizado, pero el esfuerzo que requiere no es trivial. Antes de crear tu propio control personalizado, considera si los controles HTML existentes cubren tus necesidades. Si de verdad necesitas un control personalizado, modifica elementos existentes o usa una biblioteca de terceros; a menudo es más fácil que construir el tuyo propio. Crear un control de formulario usable y accesible es más complicado de lo que parece.

Aquí tienes algunas bibliotecas que deberías considerar antes de programar la tuya:

- [jQuery UI](https://jqueryui.com/)
- [AXE accessible custom select dropdowns](https://www.webaxe.org/accessible-custom-select-dropdowns/)
- [msDropDown](https://github.com/marghoobsuleman/ms-Dropdown)
