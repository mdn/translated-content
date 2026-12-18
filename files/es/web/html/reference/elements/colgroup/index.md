---
title: "`<colgroup>`: elemento HTML de grupo de columnas de tabla"
short-title: <colgroup>
slug: Web/HTML/Reference/Elements/colgroup
l10n:
  sourceCommit: 599ae8b7ad414e91df473d91983f4ffc5cafabb3
---

El elemento [HTML](/es/docs/Web/HTML) **`<colgroup>`** define un grupo de columnas dentro de una tabla.

{{InteractiveExample("Demo de HTML: &lt;colgroup&gt;", "tabbed-taller")}}

```html interactive-example
<table>
  <caption>
    Superhéroes y sus compañeros
  </caption>
  <colgroup>
    <col />
    <col span="2" class="batman" />
    <col span="2" class="flash" />
  </colgroup>
  <thead>
    <tr>
      <td></td>
      <th scope="col">Batman</th>
      <th scope="col">Robin</th>
      <th scope="col">The Flash</th>
      <th scope="col">Kid Flash</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">Habilidad</th>
      <td>Inteligente, fuerte</td>
      <td>Ágil, acróbata</td>
      <td>Supervelocidad</td>
      <td>Supervelocidad</td>
    </tr>
  </tbody>
</table>
```

```css interactive-example
.batman {
  background-color: #d7d9f2;
}

.flash {
  background-color: #ffe8d4;
}

table {
  border-collapse: collapse;
  border: 2px solid rgb(140 140 140);
  font-family: sans-serif;
  font-size: 0.8rem;
  letter-spacing: 1px;
}

caption {
  caption-side: bottom;
  padding: 10px;
}

th,
td {
  border: 1px solid rgb(160 160 160);
  padding: 8px 6px;
}

td {
  text-align: center;
}
```

## Atributos

Este elemento incluye los [atributos globales](/es/docs/Web/HTML/Reference/Global_attributes).

- `span`
  - : Especifica el número de columnas consecutivas que abarca el elemento `<colgroup>`. El valor debe ser un número entero positivo mayor que cero. Si no está presente, su valor predeterminado es `1`.

    > [!NOTE]
    > El atributo `span` no está permitido si hay uno o más elementos {{HTMLElement("col")}} dentro del `<colgroup>`.

### Atributos obsoletos

Los siguientes atributos están obsoletos y no deberían usarse. Se documentan a continuación únicamente como referencia para actualizar código existente y por interés histórico.

- `align` {{deprecated_inline}}
  - : Especifica la alineación horizontal de cada celda del grupo de columnas. Los posibles valores {{Glossary("enumerated", "enumerados")}} son `left`, `center`, `right`, `justify` y `char`. Cuando se admite, el valor `char` alinea el contenido textual respecto al carácter definido en el atributo [`char`](#char) y con el desplazamiento que define el atributo [`charoff`](#charoff). Ten en cuenta que los elementos {{HTMLElement("col")}} descendientes pueden sobrescribir este valor con su propio atributo [`align`](/es/docs/Web/HTML/Reference/Elements/col#align). Como este atributo está obsoleto, usa en su lugar la propiedad CSS {{cssxref("text-align")}} en los elementos {{htmlelement("td")}} y {{htmlelement("th")}}.

    > [!NOTE]
    > Definir `text-align` en el elemento `<colgroup>` no tiene ningún efecto, ya que los elementos {{HTMLElement("td")}} y {{HTMLElement("th")}} no son descendientes del elemento `<colgroup>` y, por lo tanto, no heredan de él.
    >
    > Si la tabla no usa el atributo [`colspan`](/es/docs/Web/HTML/Reference/Elements/td#colspan), recurre a un selector CSS `td:nth-of-type(an+b)` por cada columna, donde `a` es el número total de columnas de la tabla y `b` es la posición ordinal de la columna en la tabla; por ejemplo, `td:nth-of-type(7n+2) { text-align: right; }` para alinear a la derecha las celdas de la segunda columna.
    >
    > Si la tabla sí usa el atributo [`colspan`](/es/docs/Web/HTML/Reference/Elements/td#colspan), el efecto se puede lograr combinando selectores CSS de atributo adecuados, como `[colspan=n]`, aunque esto no resulta sencillo.

- `bgcolor` {{deprecated_inline}}
  - : Define el color de fondo de cada celda del grupo de columnas. El valor es un color HTML: un [código RGB hexadecimal de 6 dígitos](/es/docs/Web/CSS/Reference/Values/hex-color), precedido de `#`, o una [palabra clave de color](/es/docs/Web/CSS/Reference/Values/named-color). No se admiten otros valores CSS {{cssxref("&lt;color&gt;")}}. Como este atributo está obsoleto, usa en su lugar la propiedad CSS {{cssxref("background-color")}}.

- `char` {{deprecated_inline}}
  - : No hace nada. Originalmente, su propósito era especificar la alineación del contenido de cada celda del grupo de columnas respecto a un carácter. Entre sus valores habituales está el punto (`.`), cuando se quieren alinear números o valores monetarios. Si [`align`](#align) no tiene el valor `char`, este atributo se ignora, aunque se seguirá usando como valor predeterminado del atributo [`align`](/es/docs/Web/HTML/Reference/Elements/col#align) de los elementos {{HTMLElement("col")}} que forman parte de este grupo de columnas.

- `charoff` {{deprecated_inline}}
  - : No hace nada. Originalmente, su propósito era especificar cuántos caracteres debía desplazarse el contenido de cada celda del grupo de columnas respecto al carácter de alineación indicado por el atributo [`char`](#char).

- `valign` {{deprecated_inline}}
  - : Especifica la alineación vertical de cada celda del grupo de columnas. Los posibles valores {{Glossary("enumerated", "enumerados")}} son `baseline`, `bottom`, `middle` y `top`. Ten en cuenta que los elementos {{HTMLElement("col")}} descendientes pueden sobrescribir este valor con su propio atributo [`valign`](/es/docs/Web/HTML/Reference/Elements/col#valign). Como este atributo está obsoleto, usa en su lugar la propiedad CSS {{cssxref("vertical-align")}} en los elementos {{htmlelement("td")}} y {{htmlelement("th")}}.

    > [!NOTE]
    > Definir `vertical-align` en el elemento `<colgroup>` no tiene ningún efecto, ya que los elementos {{HTMLElement("td")}} y {{HTMLElement("th")}} no son descendientes del elemento `<colgroup>` y, por lo tanto, no heredan de él.
    >
    > Si la tabla no usa el atributo [`colspan`](/es/docs/Web/HTML/Reference/Elements/td#colspan), emplea el selector CSS [`td:nth-of-type()`](/es/docs/Web/CSS/Reference/Selectors/:nth-of-type) por cada columna; por ejemplo, `td:nth-of-type(2) { vertical-align: middle; }` para centrar verticalmente las celdas de la segunda columna.
    >
    > Si la tabla sí usa el atributo [`colspan`](/es/docs/Web/HTML/Reference/Elements/td#colspan), el efecto se puede lograr combinando selectores CSS de atributo adecuados, como `[colspan=n]`, aunque esto no resulta sencillo.

- `width` {{deprecated_inline}}
  - : Especifica un ancho predeterminado para cada columna del grupo de columnas actual. Además de los valores estándar en píxeles y porcentajes, este atributo admite la forma especial `0*`, que significa que el ancho de cada columna abarcada debe ser el mínimo necesario para alojar el contenido de la columna. También se pueden usar anchos relativos como `5*`. Ten en cuenta que los elementos {{HTMLElement("col")}} descendientes pueden sobrescribir este valor con su propio atributo [`width`](/es/docs/Web/HTML/Reference/Elements/col#width). Como este atributo está obsoleto, usa en su lugar la propiedad CSS {{cssxref("width")}}.

## Notas de uso

- El `<colgroup>` debe aparecer dentro de un elemento {{HTMLElement("table")}}, después de cualquier elemento {{HTMLElement("caption")}} (si se usa), pero antes de cualquier elemento {{HTMLElement("thead")}}, {{HTMLElement("tbody")}}, {{HTMLElement("tfoot")}} y {{HTMLElement("tr")}}.
- Solo unas pocas propiedades CSS afectan a `<colgroup>`:
  - {{cssxref("background")}}: Las distintas propiedades `background` definen el fondo de las celdas del grupo de columnas. El color de fondo del grupo de columnas se pinta por encima de la tabla, pero por detrás de los colores de fondo aplicados a las columnas ({{HTMLElement("col")}}), los grupos de filas ({{htmlelement("thead")}}, {{htmlelement("tbody")}} y {{htmlelement("tfoot")}}), las filas ({{htmlelement("tr")}}) y las celdas individuales ({{htmlelement("th")}} y {{htmlelement("td")}}). Por eso, los fondos aplicados a los grupos de columnas de una tabla solo se ven si todas las capas situadas encima de ellos tienen un fondo transparente.
  - {{cssxref("border")}}: Las distintas propiedades `border` se aplican, pero solo si el `<table>` tiene definido {{cssxref("border-collapse", "border-collapse: collapse")}}.
  - {{cssxref("visibility")}}: Con el valor `collapse` en un grupo de columnas, no se renderiza ninguna celda de las columnas de ese grupo y se recortan las celdas que abarcan también otras columnas. El espacio que habrían ocupado estas columnas del grupo se elimina. Sin embargo, el tamaño de las demás columnas se sigue calculando como si las celdas de la columna o columnas colapsadas del grupo estuvieran presentes. Los demás valores de `visibility` no tienen ningún efecto.
  - {{cssxref("width")}}: La propiedad `width` define un ancho mínimo para las columnas del grupo, como si se hubiera definido {{cssxref("min-width")}}.

## Ejemplo

Consulta {{HTMLElement("table")}} para ver un ejemplo de tabla completo que incorpora estándares comunes y buenas prácticas.

Este ejemplo muestra una tabla de siete columnas dividida en dos elementos `<colgroup>` que abarcan varias columnas.

### HTML

Se usan dos elementos `<colgroup>` para estructurar una tabla básica creando grupos de columnas. El número de columnas de cada grupo se especifica con el atributo [`span`](#span).

```html
<table>
  <caption>
    Actividades personales semanales
  </caption>
  <colgroup span="5" class="weekdays"></colgroup>
  <colgroup span="2" class="weekend"></colgroup>
  <thead>
    <tr>
      <th>Lun</th>
      <th>Mar</th>
      <th>Mié</th>
      <th>Jue</th>
      <th>Vie</th>
      <th>Sáb</th>
      <th>Dom</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Limpiar la habitación</td>
      <td>Entrenamiento de fútbol</td>
      <td>Curso de baile</td>
      <td>Clase de historia</td>
      <td>Comprar bebidas</td>
      <td>Hora de estudio</td>
      <td>Tiempo libre</td>
    </tr>
    <tr>
      <td>Yoga</td>
      <td>Club de ajedrez</td>
      <td>Reunión con amistades</td>
      <td>Gimnasia</td>
      <td>Fiesta de cumpleaños</td>
      <td>Salida de pesca</td>
      <td>Tiempo libre</td>
    </tr>
  </tbody>
</table>
```

### CSS

Las columnas agrupadas permiten resaltar visualmente la estructura con CSS:

```css
table {
  border-collapse: collapse;
  border: 2px solid rgb(140 140 140);
}

caption {
  caption-side: bottom;
  padding: 10px;
}

th,
td {
  border: 1px solid rgb(160 160 160);
  padding: 8px 6px;
  text-align: center;
}

.weekdays {
  background-color: #d7d9f2;
}

.weekend {
  background-color: #ffe8d4;
}
```

```css hidden
table {
  font-family: sans-serif;
  font-size: 0.8rem;
  letter-spacing: 1px;
}
```

#### Resultado

{{EmbedLiveSample('Ejemplo', 650, 170)}}

## Resumen técnico

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">
        <a href="/es/docs/Web/HTML/Guides/Content_categories"
          >Categorías de contenido</a
        >
      </th>
      <td>Ninguna.</td>
    </tr>
    <tr>
      <th scope="row">Contenido permitido</th>
      <td>
        Si el atributo <a href="#span"><code>span</code></a> está
        presente: ninguno.<br />Si
        el atributo no está presente: cero o más elementos {{HTMLElement("col")}}
      </td>
    </tr>
    <tr>
      <th scope="row">Omisión de etiquetas</th>
      <td>
        La etiqueta de apertura se puede omitir si el elemento tiene como primer hijo un elemento
        {{HTMLElement("col")}} y si no va precedido de un
        <code>&lt;colgroup&gt;</code> cuya etiqueta de cierre se haya omitido.<br />La
        etiqueta de cierre se puede omitir si no va seguida de un espacio o un comentario.
      </td>
    </tr>
    <tr>
      <th scope="row">Elementos padre permitidos</th>
      <td>
        Un elemento {{HTMLElement("table")}}. El
        <code>&lt;colgroup&gt;</code> debe aparecer después de cualquier
        elemento {{HTMLElement("caption")}}, pero antes de cualquier elemento
        {{HTMLElement("thead")}}, {{HTMLElement("tbody")}},
        {{HTMLElement("tfoot")}} y
        {{HTMLElement("tr")}}.
      </td>
    </tr>
    <tr>
      <th scope="row">Rol ARIA implícito</th>
      <td>
        <a href="https://w3c.github.io/html-aria/#dfn-no-corresponding-role"
          >Sin rol correspondiente</a
        >
      </td>
    </tr>
    <tr>
      <th scope="row">Roles ARIA permitidos</th>
      <td>No se permite ningún <code>role</code></td>
    </tr>
    <tr>
      <th scope="row">Interfaz del DOM</th>
      <td>{{domxref("HTMLTableColElement")}}</td>
    </tr>
  </tbody>
</table>

## Especificaciones

{{Specifications}}

## Compatibilidad con navegadores

{{Compat}}

## Véase también

- [Aprender: Conceptos básicos de las tablas HTML](/es/docs/Learn_web_development/Core/Structuring_content/HTML_table_basics)
- {{HTMLElement("caption")}}, {{HTMLElement("col")}}, {{HTMLElement("table")}}, {{HTMLElement("tbody")}}, {{HTMLElement("td")}}, {{HTMLElement("tfoot")}}, {{HTMLElement("th")}}, {{HTMLElement("thead")}}, {{HTMLElement("tr")}}: Otros elementos relacionados con las tablas
- {{cssxref("background-color")}}: Propiedad CSS para definir el color de fondo de cada celda del grupo de columnas
- {{cssxref("border")}}: Propiedad CSS para controlar los bordes de las celdas del grupo de columnas
- {{cssxref("text-align")}}: Propiedad CSS para alinear horizontalmente el contenido de cada celda del grupo de columnas
- {{cssxref("vertical-align")}}: Propiedad CSS para alinear verticalmente el contenido de cada celda del grupo de columnas
- {{cssxref("visibility")}}: Propiedad CSS para ocultar (o mostrar) las celdas de un grupo de columnas
- {{cssxref("width")}}: Propiedad CSS para controlar el ancho predeterminado de cada columna de un grupo de columnas
- {{cssxref(":nth-of-type")}}, {{cssxref(":first-of-type")}}, {{cssxref(":last-of-type")}}: Pseudoclases CSS para seleccionar las celdas de la columna deseada
