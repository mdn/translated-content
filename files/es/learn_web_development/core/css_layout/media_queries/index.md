---
title: Fundamentos de las media queries
short-title: media queries
slug: Learn_web_development/Core/CSS_layout/Media_queries
l10n:
  sourceCommit: 4c58f4735f986a91bee1b77e336143630df727a2
---

{{PreviousMenuNext("Learn_web_development/Core/CSS_layout/Responsive_Design", "Learn_web_development/Core/CSS_layout/Test_your_skills/Responsive_design", "Learn_web_development/Core/CSS_layout")}}

Las **media queries (consultas de medios) en CSS** te dan una forma de aplicar CSS solo cuando el navegador y el entorno del dispositivo coinciden con una regla que especifiques, por ejemplo, "el viewport es más ancho que 480 píxeles". Las media queries son una parte clave del [diseño web adaptable](/es/docs/Learn_web_development/Core/CSS_layout/Responsive_Design), ya que te permiten crear diferentes diseños según el tamaño del viewport, pero también se pueden utilizar para detectar otras cosas sobre el entorno en el que se está ejecutando tu sitio, por ejemplo, si el usuario está utilizando una pantalla táctil en lugar de un ratón.

En esta lección, primero aprenderás sobre la sintaxis utilizada en las media queries, y luego pasarás a utilizarlas en ejemplos que muestran cómo un diseño básico podría hacerse adaptable.

<table>
  <tbody>
    <tr>
      <th scope="row">Requisitos previos:</th>
      <td>
        <a href="/es/docs/Learn_web_development/Core/Structuring_content"
          >Estructuración del contenido con HTML</a
        >,
        <a href="/es/docs/Learn_web_development/Core/Styling_basics">Fundamentos del estilo CSS</a>,
        <a href="/es/docs/Learn_web_development/Core/Text_styling/Fundamentals">Estilo fundamental de texto y fuentes</a>,
        familiaridad con <a href="/es/docs/Learn_web_development/Core/CSS_layout/Introduction">conceptos fundamentales del diseño CSS</a>.
      </td>
    </tr>
    <tr>
      <th scope="row">Resultados del aprendizaje:</th>
      <td>
        <ul>
          <li>La sintaxis de las media queries.</li>
          <li>Los tipos comunes de media queries.</li>
          <li>Usar media queries de <code>width</code> y <code>height</code> para crear diseños adaptativos.</li>
          <li>Elegir puntos de ruptura (breakpoints).</li>
          <li>Usar media queries para implementar un diseño primero móvil (mobile first).</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

## Conceptos básicos de las media queries

La sintaxis de media query más simple se ve así:

```css
@media media-type and (media-feature-rule) {
  /* Las reglas CSS van aquí */
}
```

Consta de:

- Un tipo de medio, que le dice al navegador para qué tipo de medio es este código (impresión o pantalla).
- Una expresión de medio, que es una regla, o prueba que debe aprobarse para que se aplique el CSS contenido.
- Un conjunto de reglas CSS que se aplicarán si la prueba pasa y el tipo de medio es correcto.

### Tipos de medios

Los tipos posibles de medios que puedes especificar son:

- `all`
- `print`
- `screen`

La siguiente media query solo establecerá el cuerpo en 12pt si la página se imprime. No se aplicará cuando la página se cargue en un navegador.

```css
@media print {
  body {
    font-size: 12pt;
  }
}
```

> [!NOTE]
> El tipo de medio aquí es diferente del llamado {{glossary("MIME type")}}.
> Se definieron una serie de otros tipos de medios en la especificación de media queries de Nivel 3; estos han sido desaprobados y deben evitarse.
> Los tipos de medios son opcionales; si no indicas un tipo de medio en tu media query, entonces la media query predeterminará que sea para todos los tipos de medios.

### Reglas de características de medios

Después de especificar el tipo, puedes luego apuntar a una característica de medios con una regla. Los siguientes ejemplos muestran cómo usar diferentes media queries. Para cambiar el `width` de tu pantalla, cambia el tamaño de tu navegador o rota tu dispositivo de mano.

> [!NOTE]
> Como alternativa, puedes usar las funciones de dimensionamiento adaptable de las herramientas de desarrollo del navegador (por ejemplo, el [Modo de diseño adaptable](https://firefox-source-docs.mozilla.org/devtools-user/responsive_design_mode/) de Firefox) para simular diferentes anchos de dispositivo.

#### Ancho y alto

La característica que tendemos a detectar con más frecuencia para crear diseños adaptativos (y que tiene un amplio soporte del navegador) es el ancho del viewport, y podemos aplicar CSS si el viewport está por encima o por debajo de un cierto ancho — o un ancho exacto — utilizando la característica de medios `width` y añadiéndole el prefijo `min-` o `max-` según sea necesario.

Estas características se utilizan para crear diseños que responden a diferentes tamaños de pantalla. Por ejemplo, para establecer el color del texto del cuerpo en rojo si el viewport es exactamente de 600 píxeles, usarías la siguiente media query.

```css live-sample___width
@media screen and (width: 600px) {
  body {
    color: red;
  }
}
```

```html live-sample___width
<p>
  Una noche de noviembre del año 1782, según cuenta la historia, dos hermanos se
  sentaron junto al fuego de invierno en la pequeña ciudad francesa de Annonay,
  observando las cenicientas volutas de humo de la chimenea rizarse por la
  amplia chimenea. Sus nombres eran Stephen y Joseph Montgolfier, eran
  fabricantes de papel de oficio y eran conocidos por poseer mentes reflexivas y
  un profundo interés en todo el conocimiento científico y los nuevos
  descubrimientos.
</p>
```

{{EmbedLiveSample("width")}}

Intenta ajustar el ancho de la ventana del navegador para ver si encuentras el punto exacto en el que la demo anterior mide `600px` de ancho y el texto se vuelve rojo.

Las características de medios `width` (y `height`) se pueden utilizar como rangos, y por lo tanto pueden tener el prefijo `min-` o `max-` para indicar que el valor dado es un mínimo o un máximo. Por ejemplo, para que el color sea azul si el viewport es de 600 píxeles o menos, usa `max-width`:

```css live-sample___max-width
@media screen and (max-width: 600px) {
  body {
    color: blue;
  }
}
```

```html hidden live-sample___max-width
<p>
  Una noche de noviembre del año 1782, según cuenta la historia, dos hermanos se
  sentaron junto al fuego de invierno en la pequeña ciudad francesa de Annonay,
  observando las cenicientas volutas de humo de la chimenea rizarse por la
  amplia chimenea. Sus nombres eran Stephen y Joseph Montgolfier, eran
  fabricantes de papel de oficio y eran conocidos por poseer mentes reflexivas y
  un profundo interés en todo el conocimiento científico y los nuevos
  descubrimientos.
</p>
```

{{EmbedLiveSample("max-width")}}

Intenta estrechar la ventana hasta que el texto anterior se vuelva azul.

En la práctica, el uso de valores mínimos o máximos es mucho más útil para el diseño adaptable, por lo que rara vez verás `width` o `height` utilizados solos.

Hay muchas otras características de medios que puedes probar, aunque algunas de las características más nuevas introducidas en los Niveles 4 y 5 de la especificación de media queries tienen un soporte limitado del navegador. Cada característica está documentada en MDN junto con información sobre el soporte del navegador, y puedes encontrar una lista completa en [Usando media queries: Sintaxis](/es/docs/Web/CSS/Guides/Media_queries/Using#sintaxis).

#### Orientación

Una característica de medios bien soportada es `orientation`, que nos permite probar la orientación vertical u horizontal. Para cambiar el color del texto del cuerpo si el dispositivo está en orientación horizontal, utiliza la siguiente media query.

```css live-sample___orientation
@media (orientation: landscape) {
  body {
    color: rebeccapurple;
  }
}
```

```html hidden live-sample___orientation
<p>
  Una noche de noviembre del año 1782, según cuenta la historia, dos hermanos se
  sentaron junto al fuego de invierno en la pequeña ciudad francesa de Annonay,
  observando las cenicientas volutas de humo de la chimenea rizarse por la
  amplia chimenea. Sus nombres eran Stephen y Joseph Montgolfier, eran
  fabricantes de papel de oficio y eran conocidos por poseer mentes reflexivas y
  un profundo interés en todo el conocimiento científico y los nuevos
  descubrimientos.
</p>
```

{{EmbedLiveSample("orientation")}}

El ejemplo anterior es bastante difícil de probar en la propia página; para verlo en acción, se recomienda copiar el código anterior en un archivo HTML local y abrirlo en su propia pestaña.

Una vista de escritorio estándar tiene una orientación horizontal, y un diseño que funciona bien en esta orientación puede no funcionar tan bien cuando se ve en un teléfono o tableta en modo vertical. Probar la orientación puede ayudarte a crear un diseño que esté optimizado para dispositivos en modo vertical.

#### Uso de dispositivos señaladores

Como parte de la especificación de Nivel 4, se introdujo la característica de medios `hover`. Esta característica significa que puedes probar si el usuario tiene la capacidad de pasar el cursor sobre un elemento, lo que esencialmente significa que están utilizando algún tipo de dispositivo señalador; la navegación con pantalla táctil y teclado no pasa el cursor.

```css live-sample___hover-example
@media screen and (hover: hover) {
  body:hover {
    color: white;
    background: black;
  }
}
```

```html hidden live-sample___hover-example
<p>
  Una noche de noviembre del año 1782, según cuenta la historia, dos hermanos se
  sentaron junto al fuego de invierno en la pequeña ciudad francesa de Annonay,
  observando las cenicientas volutas de humo de la chimenea rizarse por la
  amplia chimenea. Sus nombres eran Stephen y Joseph Montgolfier, eran
  fabricantes de papel de oficio y eran conocidos por poseer mentes reflexivas y
  un profundo interés en todo el conocimiento científico y los nuevos
  descubrimientos.
</p>
```

{{EmbedLiveSample("hover-example")}}

El ejemplo anterior cambia a texto blanco sobre fondo negro al pasar el cursor, pero solo en dispositivos en los que es posible pasar el cursor. Si sabemos que el usuario no puede pasar el cursor, podríamos mostrar algunas características interactivas de forma predeterminada. Para los usuarios que pueden pasar el cursor, podríamos optar por hacerlas disponibles cuando se pasa el cursor sobre un enlace.

También en el Nivel 4 está la característica de medios `pointer`. Esto toma tres valores posibles, `none`, `fine` y `coarse`. Un puntero `fine` es algo así como un ratón o trackpad. Permite al usuario apuntar con precisión a un área pequeña. Un puntero `coarse` es tu dedo en una pantalla táctil. El valor `none` significa que el usuario no tiene ningún dispositivo señalador; tal vez están navegando solo con el teclado o con comandos de voz.

El uso de `pointer` puede ayudarte a diseñar mejores interfaces que respondan al tipo de interacción que un usuario está teniendo con una pantalla. Por ejemplo, podrías crear áreas de impacto más grandes si sabes que el usuario está interactuando con el dispositivo como una pantalla táctil.

### Usando la sintaxis de rango

Un caso común es verificar si el ancho del viewport está entre dos valores:

```css
@media (min-width: 30em) and (max-width: 50em) {
  /* … */
}
```

Si quieres mejorar la legibilidad de esto, puedes usar la sintaxis "range":

```css
@media (30em <= width <= 50em) {
  /* … */
}
```

Entonces, en este caso, los estilos se aplican cuando el ancho del viewport está entre `30em` y `50em`.

## Media queries más complejas

Con todas las diferentes media queries posibles, es posible que desees combinarlas o crear listas de consultas, cualquiera de las cuales podría coincidir.

Como antes, prueba los ejemplos de esta sección ajustando el ancho de tu navegador.

### Lógica "and" en las media queries

Para combinar características de medios, puedes usar `and` de la misma manera que hemos usado `and` anteriormente para combinar un tipo de medio y una característica. Por ejemplo, podríamos querer probar `width` y `orientation`. El texto del cuerpo solo será azul si el viewport tiene al menos 600 píxeles de ancho y el dispositivo está en modo horizontal.

```css live-sample___and
@media screen and (width >= 600px) and (orientation: landscape) {
  body {
    color: blue;
  }
}
```

```html hidden live-sample___and
<p>
  Una noche de noviembre del año 1782, según cuenta la historia, dos hermanos se
  sentaron junto al fuego de invierno en la pequeña ciudad francesa de Annonay,
  observando las cenicientas volutas de humo de la chimenea rizarse por la
  amplia chimenea. Sus nombres eran Stephen y Joseph Montgolfier, eran
  fabricantes de papel de oficio y eran conocidos por poseer mentes reflexivas y
  un profundo interés en todo el conocimiento científico y los nuevos
  descubrimientos.
</p>
```

{{EmbedLiveSample("and")}}

### Lógica "or" en las media queries

Si tienes un conjunto de consultas, cualquiera de las cuales podría coincidir, entonces puedes separar estas consultas con comas. En el siguiente ejemplo, el texto será azul si el viewport tiene al menos 600 píxeles de ancho O el dispositivo está en orientación horizontal. Si alguna de estas cosas es cierta, la consulta coincide.

```css live-sample___or
@media screen and (width >= 600px), screen and (orientation: landscape) {
  body {
    color: blue;
  }
}
```

```html hidden live-sample___or
<p>
  Una noche de noviembre del año 1782, según cuenta la historia, dos hermanos se
  sentaron junto al fuego de invierno en la pequeña ciudad francesa de Annonay,
  observando las cenicientas volutas de humo de la chimenea rizarse por la
  amplia chimenea. Sus nombres eran Stephen y Joseph Montgolfier, eran
  fabricantes de papel de oficio y eran conocidos por poseer mentes reflexivas y
  un profundo interés en todo el conocimiento científico y los nuevos
  descubrimientos.
</p>
```

{{EmbedLiveSample("or")}}

### Lógica "not" en las media queries

Puedes negar una media query completa utilizando el operador `not`. Esto invierte el significado de toda la media query. Por lo tanto, en este siguiente ejemplo, el texto solo será azul si el viewport _no_ tiene al menos 600 píxeles de ancho.

```css live-sample___not
@media not (width >= 600px) {
  body {
    color: blue;
  }
}
```

```html hidden live-sample___not
<p>
  Una noche de noviembre del año 1782, según cuenta la historia, dos hermanos se
  sentaron junto al fuego de invierno en la pequeña ciudad francesa de Annonay,
  observando las cenicientas volutas de humo de la chimenea rizarse por la
  amplia chimenea. Sus nombres eran Stephen y Joseph Montgolfier, eran
  fabricantes de papel de oficio y eran conocidos por poseer mentes reflexivas y
  un profundo interés en todo el conocimiento científico y los nuevos
  descubrimientos.
</p>
```

{{EmbedLiveSample("not")}}

También puedes usar `not` para negar expresiones específicas.

```css
@media (not (width < 600px)) and (not (width > 1000px)) {
  body {
    color: blue;
  }
}
```

Esto aplicará los estilos si el ancho del viewport está entre 600 y 1000 píxeles. Esto es equivalente a `(600px <= width <= 1000px)`.

## Cómo elegir puntos de ruptura

En los primeros días del diseño adaptable, muchos diseñadores intentaban apuntar a tamaños de pantalla muy específicos. Se publicaron listas de los tamaños de las pantallas de los teléfonos y tabletas populares para que se pudieran crear diseños que coincidieran perfectamente con esos viewports.

Ahora hay demasiados dispositivos, con una gran variedad de tamaños, para que eso sea factible. Esto significa que en lugar de apuntar a tamaños específicos para todos los diseños, un mejor enfoque es cambiar el diseño en el tamaño donde el contenido comienza a romperse de alguna manera. Tal vez las longitudes de las líneas se vuelven demasiado largas, o una barra lateral se aplasta y es difícil de leer. Ese es el punto en el que deseas usar una media query para cambiar el diseño a uno mejor para el espacio que tienes disponible. Este enfoque significa que no importa cuáles sean las dimensiones exactas del dispositivo que se esté utilizando; se cubre cada rango. Los puntos en los que se introduce una media query se conocen como **puntos de ruptura** (breakpoints).

El [Modo de diseño adaptable](https://firefox-source-docs.mozilla.org/devtools-user/responsive_design_mode/index.html) en Firefox DevTools es muy útil para determinar dónde deben ir estos puntos de ruptura. Puedes hacer fácilmente que el viewport sea más pequeño y más grande para ver dónde se mejoraría el contenido agregando una media query y ajustando el diseño.

![Una captura de pantalla de un diseño en una vista móvil en Firefox DevTools.](rwd-mode.png)

## Diseño adaptable primero móvil

En términos generales, puedes adoptar dos enfoques para un diseño adaptable. Puedes comenzar con tu escritorio o la vista más amplia y luego agregar puntos de ruptura para mover las cosas a medida que el viewport se hace más pequeño, o puedes comenzar con la vista más pequeña y agregar diseño a medida que el viewport se hace más grande. Este segundo enfoque se describe como diseño adaptable **primero móvil** (_mobile first_) y, con bastante frecuencia, es el mejor enfoque a seguir.

La vista para los dispositivos más pequeños suele ser una simple columna única de contenido, tal como aparece en el flujo normal. Esto significa que probablemente no necesitas hacer mucho diseño para dispositivos pequeños — ordena bien tu fuente y tendrás un diseño legible de forma predeterminada.

## Crea tu propio diseño adaptable primero móvil

Ahora es tu turno; en esta sección del tutorial crearás tu propio diseño adaptable primero móvil básico. En un sitio de producción es probable que tengas más cosas que ajustar dentro de tus media queries, sin embargo, el enfoque será exactamente el mismo.

### Punto de partida

Nuestro punto de partida es un documento HTML con algo de CSS aplicado para agregar colores de fondo a las diversas partes del diseño.

En primer lugar, copia el código HTML del bloque siguiente en un editor de texto, guárdalo como un archivo HTML en tu computadora y ábrelo en tu navegador:

```html live-sample___walkthrough
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width" />
  <title>Media Queries: un diseño simple Mobile First, paso 1</title>
  <style>
    /* Agrega estilos aquí */
  </style>
</head>
<div class="wrapper">
  <header>
    <nav>
      <ul>
        <li><a href="">Acerca de</a></li>
        <li><a href="">Contacto</a></li>
        <li><a href="">Conoce al equipo</a></li>
        <li><a href="">Blog</a></li>
      </ul>
    </nav>
  </header>
  <main>
    <article>
      <div class="content">
        <h1>¡Verduras!</h1>
        <p>
          Veggies es bonus vobis, proinde vos postulo essum magis kohlrabi welsh
          onion daikon amaranth tatsoi tomatillo melon azuki bean garlic.
        </p>

        <p>
          Gumbo beet greens corn soko endive gumbo gourd. Parsley shallot
          courgette tatsoi pea sprouts fava bean collard greens dandelion okra
          wakame tomato. Dandelion cucumber earthnut pea peanut soko zucchini.
        </p>

        <p>
          Turnip greens yarrow ricebean rutabaga endive cauliflower sea lettuce
          kohlrabi amaranth water spinach avocado daikon napa cabbage asparagus
          winter purslane kale. Celery potato scallion desert raisin horseradish
          spinach carrot soko. Lotus root water spinach fennel kombu maize
          bamboo shoot green bean swiss chard seakale pumpkin onion chickpea
          gram corn pea. Brussels sprout coriander water chestnut gourd swiss
          chard wakame kohlrabi beetroot carrot watercress. Corn amaranth
          salsify bunya nuts nori azuki bean chickweed potato bell pepper
          artichoke.
        </p>

        <p>
          Nori grape silver beet broccoli kombu beet greens fava bean potato
          quandong celery. Bunya nuts black-eyed pea prairie turnip leek lentil
          turnip greens parsnip. Sea lettuce lettuce water chestnut eggplant
          winter purslane fennel azuki bean earthnut pea sierra leone bologi
          leek soko chicory celtuce parsley jícama salsify.
        </p>
      </div>
      <aside class="related">
        <p>
          Todas estas verduras son traídas a usted por el
          <a href="https://veggieipsum.com/">generador de Veggie Ipsum</a>.
        </p>
      </aside>
    </article>
    <aside class="sidebar">
      <h2>Enlaces externos basados en vegetales</h2>
      <ul>
        <li>
          <a
            href="https://www.thekitchn.com/how-to-cook-broccoli-5-ways-167323">
            Cómo cocinar brócoli
          </a>
        </li>
        <li>
          <a href="https://www.bbcgoodfood.com/glossary/swiss-chard">
            Acelga Suiza
          </a>
        </li>
        <li>
          <a
            href="https://www.bbcgoodfood.com/recipes/collection/christmas-parsnip">
            Recetas navideñas de chirivía
          </a>
        </li>
      </ul>
    </aside>
  </main>

  <footer>
    <p>&copy; 2024</p>
  </footer>
</div>
```

El origen del documento está ordenado de una manera que hace que el contenido sea legible. Este es un primer paso importante y uno que asegura que si el contenido fuera leído por un lector de pantalla, sería comprensible.

Los estilos iniciales de nuestro ejemplo son los siguientes; cópialos en tu archivo HTML dentro de las etiquetas `<style></style>`, sustituyendo el comentario `/* Agrega estilos aquí */`.

```css live-sample___walkthrough
* {
  box-sizing: border-box;
}

body {
  width: 90%;
  margin: 2em auto;
  font:
    1em/1.3 "Helvetica",
    "Arial",
    sans-serif;
}

a:link,
a:visited {
  color: #333333;
}

nav ul,
aside ul {
  list-style: none;
  padding: 0;
}

nav a:link,
nav a:visited {
  background-color: rgb(207 232 220 / 20%);
  border: 2px solid rgb(79 185 227);
  text-decoration: none;
  display: block;
  padding: 10px;
  color: #333333;
  font-weight: bold;
}

nav a:hover {
  background-color: rgb(207 232 220 / 70%);
}

.related {
  background-color: rgb(79 185 227 / 30%);
  border: 1px solid rgb(79 185 227);
  padding: 10px;
}

.sidebar {
  background-color: rgb(207 232 220 / 50%);
  padding: 10px;
}

article {
  margin-bottom: 1em;
}
```

Si ves el diseño en el Modo de diseño adaptable de DevTools, o estrechas la ventana de tu navegador hasta un ancho similar al de un móvil, verás que funciona bastante bien como una vista móvil sencilla del sitio.

{{EmbedLiveSample("walkthrough", "", "600px")}}

### Crear un diseño de dos columnas para anchos medios

Arrastra el borde de la ventana para ensancharla hasta que puedas ver que las longitudes de las líneas se están volviendo bastante largas; en ese punto tienes espacio para que la navegación se muestre en una línea horizontal. Aquí es donde agregaremos nuestra primera media query. Usaremos unidades `em`, ya que esto significará que si el usuario ha aumentado el tamaño de su texto, el punto de ruptura ocurrirá en una longitud de línea similar pero en un viewport más ancho, que alguien con un tamaño de texto más pequeño.

Agrega lo siguiente al final de tu CSS:

```css
@media screen and (width >= 40em) {
  article {
    display: grid;
    grid-template-columns: 3fr 1fr;
    column-gap: 20px;
  }

  nav ul {
    display: flex;
  }

  nav li {
    flex: 1;
  }
}
```

Este CSS nos da un diseño de dos columnas dentro del `<article>`, del contenido del artículo e información relacionada en el elemento `<aside>`. También hemos utilizado flexbox para poner la navegación en una fila.

### Agregar una tercera columna para pantallas más anchas

Sigamos expandiendo el ancho hasta que sintamos que hay suficiente espacio para que la barra lateral también forme una nueva columna. Dentro de una media query haremos que el elemento `<main>` sea una cuadrícula de dos columnas. Luego, debemos eliminar el {{cssxref("margin-bottom")}} en el artículo para que las dos barras laterales se alineen entre sí, y agregaremos un {{cssxref("border")}} a la parte superior del pie de página. Por lo general, estos pequeños ajustes son el tipo de cosas que harás para que el diseño se vea bien en cada punto de ruptura.

Agrega lo siguiente al final de tu CSS:

```css
@media screen and (width >= 70em) {
  main {
    display: grid;
    grid-template-columns: 3fr 1fr;
    column-gap: 20px;
  }

  article {
    margin-bottom: 0;
  }

  footer {
    border-top: 1px solid #cccccc;
    margin-top: 2em;
  }
}
```

Ese es el ejemplo terminado. Si observas el resultado en diferentes anchos, puedes ver cómo el diseño responde y funciona como una sola columna, dos columnas o tres columnas, dependiendo del ancho disponible. Este es un ejemplo básico de un diseño adaptable primero móvil.

### La etiqueta meta viewport

Si observas el código fuente HTML en el ejemplo anterior, verás el siguiente elemento incluido en el encabezado del documento:

```html
<meta name="viewport" content="width=device-width" />
```

Esta es la etiqueta meta [`viewport`](/es/docs/Web/HTML/Reference/Elements/meta/name/viewport) — existe como una forma de controlar cómo los navegadores móviles representan el contenido, asegurando que respeten tus media queries. La anterior les dice a los navegadores móviles "no representes el contenido con un viewport de 980 píxeles — represéntalo utilizando el ancho real del dispositivo en su lugar". Las media queries se activarán entonces como se espera.

Para obtener más información sobre por qué es necesaria, consulta la sección [La etiqueta meta viewport](/es/docs/Learn_web_development/Core/CSS_layout/Responsive_Design#la_etiqueta_meta_viewport) del artículo anterior.

## ¿Realmente necesitas una media query?

Flexbox y CSS Grid te dan formas de crear componentes flexibles e incluso adaptables sin la necesidad de una media query: siempre vale la pena considerar si realmente necesitas una. Por ejemplo, es posible que desees un conjunto de tarjetas que tengan al menos 200 píxeles de ancho, y que quepan tantas de estos 200 píxeles como sea posible en la columna de contenido principal, independientemente de lo ancha que sea.

Esto se puede lograr con CSS Grid, sin usar ninguna media query:

```html live-sample___grid
<ul class="grid">
  <li>
    <h2>Tarjeta 1</h2>
    <p>…</p>
  </li>
  <li>
    <h2>Tarjeta 2</h2>
    <p>…</p>
  </li>
  <li>
    <h2>Tarjeta 3</h2>
    <p>…</p>
  </li>
  <li>
    <h2>Tarjeta 4</h2>
    <p>…</p>
  </li>
  <li>
    <h2>Tarjeta 5</h2>
    <p>…</p>
  </li>
</ul>
```

```css live-sample___grid
body {
  font: 1.2em / 1.5 sans-serif;
}
.grid {
  list-style: none;
  margin: 0;
  padding: 0;
  display: grid;
  gap: 20px;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
}

.grid li {
  border: 1px solid #666666;
  padding: 10px;
}
```

{{EmbedLiveSample("grid", "", "350px")}}

Intenta hacer la ventana de tu navegador más ancha y más estrecha para ver cambiar el número de pistas de columna.

Lo bueno de este método es que grid no está mirando el ancho del viewport, sino el ancho que tiene disponible para este componente. ¡Podría parecer extraño terminar una sección sobre media queries con una sugerencia de que es posible que no necesites una! Sin embargo, en la práctica, encontrarás que el buen uso de los métodos de diseño modernos, mejorados con media queries, dará los mejores resultados.

## Resumen

En esta lección has aprendido sobre las media queries, y también has descubierto cómo usarlas en la práctica para crear un diseño adaptable primero móvil.

Podrías utilizar el punto de partida que hemos creado para probar más media queries. Por ejemplo, tal vez podrías cambiar el tamaño de la navegación si detectas que el visitante tiene un puntero grueso, utilizando la característica de medios `pointer`.

También podrías experimentar con la adición de diferentes componentes y ver si la adición de una media query, o el uso de un método de diseño como flexbox o grid es la forma más apropiada de hacer que los componentes sean adaptables. Muy a menudo no hay una forma correcta o incorrecta — debes experimentar y ver qué funciona mejor para tu diseño y contenido.

Bien, casi hemos llegado al final de este módulo. En el [siguiente artículo](/es/docs/Learn_web_development/Core/CSS_layout/Test_your_skills/Responsive_design), te daremos algunas pruebas que puedes usar para comprobar lo bien que has entendido y retenido toda la información sobre diseño web adaptable y media queries proporcionada en los dos artículos anteriores.

{{PreviousMenuNext("Learn_web_development/Core/CSS_layout/Responsive_Design", "Learn_web_development/Core/CSS_layout/Test_your_skills/Responsive_design", "Learn_web_development/Core/CSS_layout")}}
