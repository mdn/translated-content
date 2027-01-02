---
title: "`<col>`: elemento HTML de columna de tabla"
short-title: <col>
slug: Web/HTML/Reference/Elements/col
l10n:
  sourceCommit: 599ae8b7ad414e91df473d91983f4ffc5cafabb3
---

El elemento [HTML](/es/docs/Web/HTML) **`<col>`** define una o más columnas dentro de un grupo de columnas representado por su elemento padre {{HTMLElement("colgroup")}}. El elemento `<col>` solo es válido como hijo de un elemento {{HTMLElement("colgroup")}} que no tenga definido el atributo [`span`](/es/docs/Web/HTML/Reference/Elements/colgroup#span).

{{InteractiveExample("Demo de HTML: &lt;col&gt;", "tabbed-taller")}}

```html interactive-example
<table>
  <caption>
    Superhéroes y sus ayudantes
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
      <td>Inteligencia, fuerza</td>
      <td>Destreza, acrobacia</td>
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
  - : Especifica el número de columnas consecutivas que abarca el elemento `<col>`. El valor debe ser un número entero positivo mayor que cero. Si se omite, su valor predeterminado es `1`.

### Atributos obsoletos

Los siguientes atributos están obsoletos y no deben usarse. Se documentan a continuación solo como referencia al actualizar código existente y por su interés histórico.

- `align` {{deprecated_inline}}
  - : Especifica la alineación horizontal de cada celda de la columna. Los posibles valores {{Glossary("enumerated", "enumerados")}} son `left`, `center`, `right`, `justify` y `char`. Cuando se admite, el valor `char` alinea el contenido textual respecto al carácter definido por el atributo [`char`](#char) y con el desplazamiento definido por el atributo [`charoff`](#charoff). Ten en cuenta que este atributo prevalece sobre el valor de [`align`](/es/docs/Web/HTML/Reference/Elements/colgroup#align) especificado en su elemento padre {{HTMLElement("colgroup")}}. En su lugar, usa la propiedad CSS {{cssxref("text-align")}} en los elementos {{htmlelement("td")}} y {{htmlelement("th")}}, ya que este atributo está obsoleto.

    > [!NOTE]
    > Establecer `text-align` en el elemento `<col>` no tiene efecto, porque `<col>` no tiene descendientes y, por tanto, ningún elemento hereda de él.
    >
    > Si la tabla no usa el atributo [`colspan`](/es/docs/Web/HTML/Reference/Elements/td#colspan), usa el selector CSS `td:nth-of-type(an+b)`. Establece `a` en cero y `b` en la posición de la columna en la tabla; por ejemplo, `td:nth-of-type(2) { text-align: right; }` sirve para alinear a la derecha las celdas de la segunda columna.
    >
    > Si la tabla sí usa el atributo [`colspan`](/es/docs/Web/HTML/Reference/Elements/td#colspan), el efecto se puede lograr combinando selectores de atributo CSS adecuados, como `[colspan=n]`, aunque no es sencillo.

- `bgcolor` {{deprecated_inline}}
  - : Define el color de fondo de cada celda de la columna. El valor es un color HTML, ya sea un [código RGB hexadecimal de 6 dígitos](/es/docs/Web/CSS/Reference/Values/hex-color), precedido por `#`, o una [palabra clave de color](/es/docs/Web/CSS/Reference/Values/named-color). No se admiten otros valores {{cssxref("&lt;color&gt;")}} de CSS. En su lugar, usa la propiedad CSS {{cssxref("background-color")}}, ya que este atributo está obsoleto.

- `char` {{deprecated_inline}}
  - : No hace nada. Originalmente se concibió para especificar la alineación del contenido respecto a un carácter en cada celda de la columna. Entre los valores habituales se encuentra el punto (`.`), cuando se intenta alinear números o valores monetarios. Si [`align`](#align) no tiene el valor `char`, este atributo se ignora, aunque seguirá prevaleciendo sobre el valor de [`char`](/es/docs/Web/HTML/Reference/Elements/colgroup#char) especificado en su elemento padre {{HTMLElement("colgroup")}}.

- `charoff` {{deprecated_inline}}
  - : No hace nada. Originalmente se concibió para especificar el número de caracteres por los que debía desplazarse el contenido de las celdas de la columna respecto al carácter de alineación indicado por el atributo [`char`](#char).

- `valign` {{deprecated_inline}}
  - : Especifica la alineación vertical de cada celda de la columna. Los posibles valores {{Glossary("enumerated", "enumerados")}} son `baseline`, `bottom`, `middle` y `top`. Ten en cuenta que este atributo prevalece sobre el valor de [`valign`](/es/docs/Web/HTML/Reference/Elements/colgroup#valign) especificado en su elemento padre {{HTMLElement("colgroup")}}. En su lugar, usa la propiedad CSS {{cssxref("vertical-align")}} en los elementos {{htmlelement("td")}} y {{htmlelement("th")}}, ya que este atributo está obsoleto.

    > [!NOTE]
    > Establecer `vertical-align` en el elemento `<col>` no tiene efecto, porque `<col>` no tiene descendientes y, por tanto, ningún elemento hereda de él.
    >
    > Si la tabla no usa el atributo [`colspan`](/es/docs/Web/HTML/Reference/Elements/td#colspan), usa el selector CSS `td:nth-of-type(an+b)`. Establece `a` en cero y `b` en la posición de la columna en la tabla; por ejemplo, `td:nth-of-type(2) { vertical-align: middle; }` centra verticalmente las celdas de la segunda columna.
    >
    > Si la tabla sí usa el atributo [`colspan`](/es/docs/Web/HTML/Reference/Elements/td#colspan), el efecto se puede lograr combinando selectores de atributo CSS adecuados, como `[colspan=n]`, aunque no es sencillo.

- `width` {{deprecated_inline}}
  - : Especifica un ancho predeterminado para cada columna. Además de los valores estándar en píxeles y porcentajes, este atributo puede tomar la forma especial `0*`, que significa que el ancho de cada columna abarcada debe ser el mínimo necesario para albergar el contenido de la columna. También se pueden usar anchos relativos, como `5*`. Ten en cuenta que este atributo prevalece sobre el valor de [`width`](/es/docs/Web/HTML/Reference/Elements/colgroup#width) especificado en su elemento padre {{HTMLElement("colgroup")}}. En su lugar, usa la propiedad CSS {{cssxref("width")}}, ya que este atributo está obsoleto.

## Notas de uso

- El elemento `<col>` se usa dentro de un elemento {{HTMLElement("colgroup")}} que no tiene un atributo `span`.
- Los elementos `<col>` no agrupan columnas estructuralmente. Esa es la función del elemento {{HTMLElement("colgroup")}}.
- Solo un número limitado de propiedades CSS afectan a `<col>`:
  - {{cssxref("background")}}: Las distintas propiedades `background` establecen el fondo de las celdas de la columna. Como el color de fondo de la columna se pinta encima de la tabla y de los grupos de columnas ({{HTMLElement("colgroup")}}), pero debajo de los colores de fondo aplicados a los grupos de filas ({{htmlelement("thead")}}, {{htmlelement("tbody")}} y {{htmlelement("tfoot")}}), a las filas ({{htmlelement("tr")}}) y a las celdas individuales ({{htmlelement("th")}} y {{htmlelement("td")}}), los fondos aplicados a las columnas de la tabla solo son visibles si todas las capas pintadas encima de ellos tienen un fondo transparente.
  - {{cssxref("border")}}: Las distintas propiedades `border` se aplican, pero solo si el elemento `<table>` tiene establecido {{cssxref("border-collapse", "border-collapse: collapse")}}.
  - {{cssxref("visibility")}}: El valor `collapse` en una columna hace que no se renderice ninguna celda de esa columna y que se recorten las celdas que se extienden hacia otras columnas. Se elimina el espacio que ocuparían esas columnas. Sin embargo, el tamaño de las demás columnas se sigue calculando como si las celdas de la columna o columnas colapsadas estuvieran presentes. Los demás valores de `visibility` no tienen efecto.
  - {{cssxref("width")}}: La propiedad `width` define un ancho mínimo para la columna, como si se hubiera establecido {{cssxref("min-width")}}.

## Ejemplo

Consulta {{HTMLElement("table")}} para ver un ejemplo completo de tabla que incorpora los estándares y las buenas prácticas habituales.

Este ejemplo ilustra una tabla de ocho columnas dividida en tres elementos `<col>`.

### HTML

Un elemento {{HTMLElement("colgroup")}} da estructura a una tabla básica y crea un único grupo de columnas implícito. Dentro de `<colgroup>` se incluyen tres elementos `<col>`, lo que crea tres columnas a las que se pueden aplicar estilos. El atributo [`span`](#span) especifica el número de columnas de la tabla que debe abarcar cada `<col>` (con `1` como valor predeterminado cuando se omite), lo que permite compartir atributos entre las columnas de cada `<col>`.

```html
<table>
  <caption>
    Actividades semanales personales
  </caption>
  <colgroup>
    <col />
    <col span="5" class="weekdays" />
    <col span="2" class="weekend" />
  </colgroup>
  <thead>
    <tr>
      <th>Periodo</th>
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
      <th>a. m.</th>
      <td>Limpiar la habitación</td>
      <td>Entrenamiento de fútbol</td>
      <td>Curso de baile</td>
      <td>Clase de historia</td>
      <td>Comprar bebidas</td>
      <td>Hora de estudio</td>
      <td>Tiempo libre</td>
    </tr>
    <tr>
      <th>p. m.</th>
      <td>Yoga</td>
      <td>Club de ajedrez</td>
      <td>Reunirse con amigos</td>
      <td>Gimnasia</td>
      <td>Fiesta de cumpleaños</td>
      <td>Salida de pesca</td>
      <td>Tiempo libre</td>
    </tr>
  </tbody>
</table>
```

### CSS

Usamos CSS, en lugar de los atributos HTML obsoletos, para dar color de fondo a las columnas y alinear el contenido de las celdas:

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
      <td>Ninguno; es un {{Glossary("void element", "elemento vacío")}}.</td>
    </tr>
    <tr>
      <th scope="row">Omisión de etiquetas</th>
      <td>Debe tener una etiqueta de apertura y no debe tener etiqueta de cierre.</td>
    </tr>
    <tr>
      <th scope="row">Padres permitidos</th>
      <td>
        Solo {{HTMLElement("colgroup")}}, aunque puede definirse de forma
        implícita, ya que su etiqueta de apertura no es obligatoria. El
        elemento {{HTMLElement("colgroup")}} no debe tener un atributo
        <a href="/es/docs/Web/HTML/Reference/Elements/colgroup#span"><code>span</code></a>.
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
      <th scope="row">Interfaz DOM</th>
      <td>{{domxref("HTMLTableColElement")}}</td>
    </tr>
  </tbody>
</table>

## Especificaciones

{{Specifications}}

## Compatibilidad con navegadores

{{Compat}}

## Véase también

- {{HTMLElement("caption")}}, {{HTMLElement("colgroup")}}, {{HTMLElement("table")}}, {{HTMLElement("tbody")}}, {{HTMLElement("td")}}, {{HTMLElement("tfoot")}}, {{HTMLElement("th")}}, {{HTMLElement("thead")}}, {{HTMLElement("tr")}}: otros elementos relacionados con tablas
- {{cssxref("background-color")}}: propiedad CSS para establecer el color de fondo de cada celda de la columna
- {{cssxref("border")}}: propiedad CSS para controlar los bordes de las celdas de la columna
- {{cssxref("text-align")}}: propiedad CSS para alinear horizontalmente el contenido de cada celda de la columna
- {{cssxref("vertical-align")}}: propiedad CSS para alinear verticalmente el contenido de cada celda de la columna
- {{cssxref("visibility")}}: propiedad CSS para ocultar las celdas de una columna
- {{cssxref("width")}}: propiedad CSS para controlar el ancho predeterminado de cada columna
- {{cssxref(":nth-of-type")}}, {{cssxref(":first-of-type")}}, {{cssxref(":last-of-type")}}: pseudoclases CSS para seleccionar las celdas de columna deseadas
