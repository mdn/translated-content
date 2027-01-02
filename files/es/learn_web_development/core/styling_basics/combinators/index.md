---
title: Combinadores
slug: Learn_web_development/Core/Styling_basics/Combinators
l10n:
  sourceCommit: 57bc2729e3963907c0b54158ae1a31318a2ebbd1
---

{{PreviousMenuNext("Learn_web_development/Core/Styling_basics/Pseudo_classes_and_elements", "Learn_web_development/Core/Styling_basics/Test_your_skills/Selectors", "Learn_web_development/Core/Styling_basics")}}

Los selectores finales que veremos se llaman combinadores. Los combinadores se utilizan para combinar otros selectores de una manera que nos permite seleccionar elementos basándonos en su ubicación en el DOM en relación con otros elementos (por ejemplo, hijo o hermano).

<table>
  <tbody>
    <tr>
      <th scope="row">Prerrequisitos:</th>
      <td>
        Conceptos básicos de HTML (estudiar
        <a href="/es/docs/Learn_web_development/Core/Structuring_content/Basic_HTML_syntax"
          >Sintaxis HTML básica</a
        >), <a href="/es/docs/Learn_web_development/Core/Styling_basics/Basic_selectors">Selectores CSS básicos</a>.
      </td>
    </tr>
    <tr>
      <th scope="row">Resultados del aprendizaje:</th>
      <td>
        <ul>
          <li>El concepto básico de combinadores.</li>
          <li>Combinadores descendientes e hijos.</li>
          <li>Combinadores de hermanos adyacentes y generales.</li>
          <li>Anidamiento.</li>
          <li>Combinación de combinadores con selectores.</li>
        <ul>
      </td>
    </tr>
  </tbody>
</table>

## Combinador descendiente

El **combinador descendiente**, que se representa con un simple carácter de espacio (<code> </code>), combina dos selectores de tal manera que los elementos que coinciden con el segundo selector se seleccionan si tienen un elemento ancestro (un padre, el padre de un padre, el padre del padre de un padre, etc.) que coincida con el primer selector. Los selectores que utilizan un combinador descendiente se denominan _selectores descendientes_.

```css
body article p {
}
```

En el siguiente ejemplo, estamos haciendo coincidir solo el elemento `<p>` que está dentro de un elemento con la clase `.box`.

```html live-sample___descendant
<div class="box"><p>Texto dentro de .box</p></div>
<p>Texto fuera de .box</p>
```

```css live-sample___descendant
.box p {
  color: red;
}
```

{{EmbedLiveSample("descendant")}}

> [!NOTE]
> La lección interactiva de Scrimba [Aside: Compound selectors](https://scrimba.com/frontend-path-c0j/~0br?via=mdn) <sup>[_socio de aprendizaje de MDN_](/es/docs/MDN/Writing_guidelines/Learning_content#enlaces_externos_o_embebidos)</sup> ofrece un tratamiento práctico de los combinadores descendientes.

## Combinador hijo

El **combinador hijo** (`>`) se coloca entre dos selectores CSS. Coincide solo con aquellos elementos que coinciden con el segundo selector que son hijos directos de los elementos que coinciden con el primero. Los elementos descendientes más abajo en la jerarquía no coinciden. Por ejemplo, para seleccionar solo los elementos `<p>` que son hijos directos de los elementos `<article>`:

```css
article > p {
  /* … */
}
```

En este siguiente ejemplo, tenemos una lista ordenada ({{htmlelement("ol")}}) anidada dentro de una lista desordenada ({{htmlelement("ul")}}). El combinador hijo selecciona solo aquellos elementos `<li>` que son hijos directos de un `<ul>` y les aplica un estilo con un borde superior.

```html live-sample___child
<ul>
  <li>Elemento sin ordenar</li>
  <li>
    Elemento sin ordenar
    <ol>
      <li>Elemento 1</li>
      <li>Elemento 2</li>
    </ol>
  </li>
</ul>
```

```css live-sample___child
ul > li {
  border-top: 5px solid red;
}
```

{{EmbedLiveSample("child")}}

En el ejemplo anterior, prueba a quitar el `>` que convierte el selector en un selector de hijo. Obtendrás un selector descendiente y todos los elementos `<li>` tendrán un borde rojo.

## Combinador de hermanos adyacentes

El **combinador de hermanos adyacentes** (`+`) se coloca entre dos selectores CSS. Coincide solo con aquellos elementos que coinciden con el segundo selector que vienen justo después del elemento que coincide con el primer selector. Por ejemplo, para seleccionar todos los elementos `<img>` que están inmediatamente precedidos por un elemento `<p>`:

```css
p + img {
  /* … */
}
```

Un caso de uso común es hacer algo con un párrafo que sigue a un encabezado, como en el ejemplo a continuación. Aquí seleccionamos cualquier párrafo que comparta un elemento padre con un `<h1>` y que siga inmediatamente a ese `<h1>`.

```html live-sample___adjacent
<article>
  <h1>Un encabezado</h1>
  <p>
    Veggies es bonus vobis, proinde vos postulo essum magis kohlrabi welsh onion
    daikon amaranth tatsoi tomatillo melon azuki bean garlic.
  </p>

  <p>
    Gumbo beet greens corn soko endive gumbo gourd. Parsley shallot courgette
    tatsoi pea sprouts fava bean collard greens dandelion okra wakame tomato.
    Dandelion cucumber earthnut pea peanut soko zucchini.
  </p>
</article>
```

```css live-sample___adjacent
body {
  font-family: sans-serif;
}

h1 + p {
  font-weight: bold;
  background-color: #333333;
  color: white;
  padding: 0.5em;
}
```

{{EmbedLiveSample("adjacent", "", "220px")}}

En el ejemplo anterior:

1. Prueba a insertar otro elemento, como un `<h2>`, entre el `<h1>` y el `<p>`. Verás que el párrafo ya no coincide con el selector y, por lo tanto, no se le aplican los colores de fondo y de primer plano que recibe cuando el elemento es adyacente.
2. Ahora modifica el selector `h1 + p` para que el estilo especial se vuelva a aplicar al primer párrafo.

## Combinador de hermanos generales

Si quieres seleccionar hermanos de un elemento, incluso si no son directamente adyacentes, puedes usar el **combinador de hermanos generales** (`~`). Para seleccionar todos los elementos `<img>` que vienen _en cualquier lugar_ después de los elementos `<p>`, haríamos esto:

```css
p ~ img {
  /* … */
}
```

En el siguiente ejemplo, estamos seleccionando todos los elementos `<p>` que vienen después del `<h1>`, e incluso aunque también hay un `<div>` en el documento, se selecciona el `<p>` que viene después.

```html live-sample___general
<article>
  <h1>Un encabezado</h1>
  <p>Yo soy un párrafo.</p>
  <div>Yo soy un div</div>
  <p>Yo soy otro párrafo.</p>
</article>
```

```css live-sample___general
body {
  font-family: sans-serif;
}

h1 ~ p {
  font-weight: bold;
  background-color: #333333;
  color: white;
  padding: 0.5em;
}
```

{{EmbedLiveSample("general", "", "220px")}}

## Combinación de combinadores con selectores

Puedes combinar cualquiera de los selectores que descubrimos en lecciones anteriores con combinadores para seleccionar parte de tu documento. Por ejemplo, para seleccionar elementos de lista con una `class` de `a` que son hijos directos de un `<ul>`, prueba lo siguiente:

```css
ul > li[class="a"] {
}
```

Ten cuidado, sin embargo, al crear grandes listas de selectores que seleccionan partes muy específicas de tu documento. Será difícil reutilizar las reglas CSS, ya que habrás hecho que el selector sea muy específico para la ubicación de ese elemento en el marcado.

A menudo, es mejor crear una clase simple y aplicarla al elemento en cuestión. Dicho esto, tu conocimiento de los combinadores será muy útil si necesitas dar estilo a algo en tu documento y no puedes acceder al HTML, tal vez debido a que está siendo generado por un {{Glossary("CMS")}}.

## Resumen

Eso es todo por ahora sobre selectores. A continuación, te daremos algunas pruebas que puedes usar para comprobar qué tan bien has entendido y retenido la información que te hemos dado sobre los selectores CSS.

{{PreviousMenuNext("Learn_web_development/Core/Styling_basics/Pseudo_classes_and_elements", "Learn_web_development/Core/Styling_basics/Test_your_skills/Selectors", "Learn_web_development/Core/Styling_basics")}}
