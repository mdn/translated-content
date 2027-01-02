---
title: Listas
slug: Learn_web_development/Core/Structuring_content/Lists
l10n:
  sourceCommit: 27f34d8b137f9bb2b467f9f9a1c4e1d04e12ed89
---

{{PreviousMenuNext("Learn_web_development/Core/Structuring_content/Emphasis_and_importance", "Learn_web_development/Core/Structuring_content/Test_your_skills/HTML_text_basics", "Learn_web_development/Core/Structuring_content")}}

Usamos listas para todo: para hacer las compras, indicar cómo llegar a un lugar o explicar los pasos de un ejercicio. HTML distingue tres tipos: listas no ordenadas, listas ordenadas y listas de descripción. En esta lección aprenderás a crear cada una y a decidir cuándo usarla.

<table>
  <tbody>
    <tr>
      <th scope="row">Requisitos previos:</th>
      <td>
        Nociones de HTML, como las que se explican en
        <a href="/es/docs/Learn_web_development/Core/Structuring_content/Basic_HTML_syntax"
          >Sintaxis básica de HTML</a
        >.
      </td>
    </tr>
    <tr>
      <th scope="row">Resultados del aprendizaje:</th>
      <td>
        <ul>
          <li>Reconocer la estructura HTML de los tres tipos de listas.</li>
          <li>Elegir el tipo de lista adecuado para cada situación.</li>
          <li>Identificar otros usos de las listas, como los menús de navegación.</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

## Listas no ordenadas

Usa una lista no ordenada cuando el orden de los elementos no importe. Por ejemplo, una lista de compras:

```plain
leche
huevos
pan
hummus
```

Puedes poner estos productos en cualquier orden. Para crear la lista en HTML, coloca todos los productos dentro de un elemento {{htmlelement("ul")}} (lista no ordenada) y cada producto dentro de un elemento {{htmlelement("li")}} (elemento de lista):

```html
<ul>
  <li>leche</li>
  <li>huevos</li>
  <li>pan</li>
  <li>hummus</li>
</ul>
```

### Crear una lista no ordenada

Practica con la lista anterior:

1. Haz clic en **Play** en el ejemplo de abajo para editarlo en el Playground de MDN.
2. Convierte los cuatro productos en una lista no ordenada.

Si quieres volver a empezar, usa el botón **Reset** del Playground. Si te atascas, consulta el ejemplo anterior.

```html hidden live-sample___lists_1
leche huevos pan hummus
```

{{EmbedLiveSample("lists_1", "100%", 60)}}

## Listas ordenadas

Usa una lista ordenada cuando el orden de los elementos _sí_ importe. Por ejemplo, estas indicaciones:

```plain
Avanza hasta el final de la calle
Gira a la derecha
Sigue derecho en las dos primeras glorietas
Gira a la izquierda en la tercera glorieta
La escuela está a la derecha, a 300 metros
```

La estructura es la misma que la de una lista no ordenada, salvo que los elementos van dentro de {{htmlelement("ol")}}, en lugar de `<ul>`:

```html
<ol>
  <li>Avanza hasta el final de la calle</li>
  <li>Gira a la derecha</li>
  <li>Sigue derecho en las dos primeras glorietas</li>
  <li>Gira a la izquierda en la tercera glorieta</li>
  <li>La escuela está a la derecha, a 300 metros</li>
</ol>
```

### Crear una lista ordenada

Ahora practica con las indicaciones anteriores:

1. Haz clic en **Play** en el ejemplo de abajo para editarlo en el Playground de MDN.
2. Convierte las cinco indicaciones en una lista ordenada.

Si quieres volver a empezar, usa el botón **Reset** del Playground. Si te atascas, consulta el ejemplo anterior.

```html hidden live-sample___lists_2
Avanza hasta el final de la calle. Gira a la derecha. Sigue derecho en las dos
primeras glorietas. Gira a la izquierda en la tercera glorieta. La escuela está
a la derecha, a 300 metros.
```

{{EmbedLiveSample("lists_2", "100%", 60)}}

## Estructurar una página de recetas

Prueba ahora con algo más completo: una receta de hummus.

Puedes elegir una de estas dos opciones:

- Guarda una copia local de [text-start.html](https://github.com/mdn/learning-area/blob/main/html/introduction-to-html/html-text-formatting/text-start.html) (en inglés) y edítala con tu editor de código.
- Haz clic en **Play** en el ejemplo de abajo para editar el texto en español en el Playground de MDN.

Sigue estos pasos:

1. Usa un elemento `<h1>` para el título principal y elementos `<h2>` para los tres subtítulos.
2. Marca con elementos `<p>` los cinco fragmentos que funcionan como párrafos.
3. Marca los ingredientes como una lista no ordenada.
4. Marca los pasos de preparación como una lista ordenada.

Usa el botón **Reset** si quieres volver a empezar. Si te atascas, consulta la solución debajo del ejemplo.

```html-nolint live-sample___lists_3
Receta rápida de hummus

Con esta receta puedes preparar un hummus sabroso y sin complicaciones. Es una adaptación de varias recetas que he leído a lo largo de los años.

El hummus es una pasta espesa que se usa en la cocina griega y de Oriente Medio. Queda muy bien con ensaladas, carnes a la parrilla y pan de pita.

Ingredientes

1 lata de garbanzos (400 g)
175 g de tahini
6 tomates secos
Medio pimiento rojo
Una pizca de pimienta de Cayena
1 diente de ajo
Un chorrito de aceite de oliva

Preparación

Pela el ajo y pícalo en trozos grandes
Retira las semillas y el tallo del pimiento y pícalo en trozos grandes
Pon todos los ingredientes en un procesador de alimentos
Tritura los ingredientes hasta formar una pasta
Si prefieres un hummus con trozos, tritura durante poco tiempo
Si prefieres un hummus cremoso, tritura durante más tiempo

Para variar el sabor, prueba a añadir un poco de limón y cilantro; ají, lima y chipotle; harissa y menta; o espinacas y queso feta. Experimenta hasta encontrar tu combinación favorita.

Conservación

Refrigera el hummus en un recipiente cerrado. Puedes consumirlo durante aproximadamente una semana. Si empieza a burbujear, deséchalo.

También puedes congelarlo; una vez descongelado, consúmelo pronto y en un plazo máximo de dos meses desde que lo congelaste.
```

{{EmbedLiveSample("lists_3", "100%", 260)}}

<details>
<summary>Haz clic para ver la solución</summary>

Puedes consultar la solución (en inglés) en [text-complete.html](https://github.com/mdn/learning-area/blob/main/html/introduction-to-html/html-text-formatting/text-complete.html).

</details>

## Anidamiento de listas

Puedes colocar una lista dentro de otra para agrupar puntos secundarios. Fíjate en las instrucciones de la receta:

```html
<ol>
  <li>Pela el ajo y pícalo en trozos grandes.</li>
  <li>
    Retira las semillas y el tallo del pimiento y pícalo en trozos grandes.
  </li>
  <li>Pon todos los ingredientes en un procesador de alimentos.</li>
  <li>Tritura los ingredientes hasta formar una pasta.</li>
  <li>Si prefieres un hummus con trozos, tritura durante poco tiempo.</li>
  <li>Si prefieres un hummus cremoso, tritura durante más tiempo.</li>
</ol>
```

Los dos últimos pasos son opciones del cuarto. Puedes agruparlos en una lista no ordenada dentro del cuarto elemento de la lista:

```html
<ol>
  <li>Pela el ajo y pícalo en trozos grandes.</li>
  <li>
    Retira las semillas y el tallo del pimiento y pícalo en trozos grandes.
  </li>
  <li>Pon todos los ingredientes en un procesador de alimentos.</li>
  <li>
    Tritura los ingredientes hasta formar una pasta.
    <ul>
      <li>Si prefieres un hummus con trozos, tritura durante poco tiempo.</li>
      <li>Si prefieres un hummus cremoso, tritura durante más tiempo.</li>
    </ul>
  </li>
</ol>
```

Vuelve al ejercicio de la receta y prueba este cambio en la lista de instrucciones.

## Listas de descripción

Las listas de descripción agrupan elementos con sus descripciones. Sirven, por ejemplo, para presentar términos y definiciones o preguntas y respuestas:

```plain
soliloquio
En teatro, intervención en la que un personaje se habla a sí mismo y da a conocer sus pensamientos o sentimientos al público, pero no a los otros personajes.
monólogo
En teatro, intervención en la que un personaje expresa sus pensamientos en voz alta ante el público y los demás personajes presentes.
aparte
En teatro, comentario que un personaje dirige únicamente al público con un fin cómico o dramático. Suele expresar un sentimiento, un pensamiento o un dato de contexto.
```

Estas listas se colocan dentro de un elemento {{htmlelement("dl")}}. Cada término va en un elemento {{htmlelement("dt")}} y cada descripción, en un elemento {{htmlelement("dd")}}.

### Ejemplo de lista de descripción

Así se marca el ejemplo anterior:

```html live-sample___Description_list_example
<dl>
  <dt>soliloquio</dt>
  <dd>
    En teatro, intervención en la que un personaje se habla a sí mismo y da a
    conocer sus pensamientos o sentimientos al público, pero no a los otros
    personajes.
  </dd>
  <dt>monólogo</dt>
  <dd>
    En teatro, intervención en la que un personaje expresa sus pensamientos en
    voz alta ante el público y los demás personajes presentes.
  </dd>
  <dt>aparte</dt>
  <dd>
    En teatro, comentario que un personaje dirige únicamente al público con un
    fin cómico o dramático. Suele expresar un sentimiento, un pensamiento o un
    dato de contexto.
  </dd>
</dl>
```

Con los estilos predeterminados del navegador, las descripciones aparecen con una sangría respecto a los términos.

{{EmbedLiveSample("Description_list_example", "100%", "285px")}}

### Múltiples descripciones para un término

Un mismo término puede tener más de una descripción:

```html live-sample___Multiple_descriptions_for_one_term
<dl>
  <dt>aparte</dt>
  <dd>
    En teatro, comentario que un personaje dirige únicamente al público con un
    fin cómico o dramático. Suele expresar un sentimiento, un pensamiento o un
    dato de contexto.
  </dd>
  <dd>
    En un texto, contenido relacionado con el tema principal que se presenta por
    separado, a menudo en un recuadro al margen.
  </dd>
</dl>
```

{{EmbedLiveSample("Multiple_descriptions_for_one_term", "100%", "193px")}}

### Marcar un conjunto de definiciones

Pon en práctica lo que aprendiste sobre listas de descripción:

1. Haz clic en **Play** para editar el ejemplo en el Playground de MDN.
2. Usa los elementos adecuados para marcar los tres términos y sus cuatro descripciones. Recuerda que el tercer término tiene dos descripciones.

Puedes empezar de nuevo con el botón **Reset** o consultar la solución debajo del ejemplo.

```html-nolint live-sample___lists_4
Amor
Lo que mantiene unido al mundo.
Huevos
Lo que mantiene unido un pastel.
Café
La bebida que pone al mundo en marcha por la mañana.
Un color marrón claro.
```

{{EmbedLiveSample("lists_4", "100%", 60)}}

<details>
<summary>Haz clic para ver la solución</summary>

El HTML final debería quedar así:

```html
<dl>
  <dt>Amor</dt>
  <dd>Lo que mantiene unido al mundo.</dd>
  <dt>Huevos</dt>
  <dd>Lo que mantiene unido un pastel.</dd>
  <dt>Café</dt>
  <dd>La bebida que pone al mundo en marcha por la mañana.</dd>
  <dd>Un color marrón claro.</dd>
</dl>
```

</details>

## Resumen

Ya sabes cómo crear listas en HTML. A continuación, podrás probar cuánto recuerdas de los fundamentos del texto en HTML con algunos ejercicios.

{{PreviousMenuNext("Learn_web_development/Core/Structuring_content/Emphasis_and_importance", "Learn_web_development/Core/Structuring_content/Test_your_skills/HTML_text_basics", "Learn_web_development/Core/Structuring_content")}}
