---
title: "Pon a prueba tus habilidades: imágenes HTML"
short-title: "Prueba: Imágenes"
slug: Learn_web_development/Core/Structuring_content/Test_your_skills/Images
l10n:
  sourceCommit: 2066cc916dfdcbb782340bf0ce562b230e947cba
---

{{PreviousMenuNext("Learn_web_development/Core/Structuring_content/HTML_images", "Learn_web_development/Core/Structuring_content/HTML_video_and_audio", "Learn_web_development/Core/Structuring_content")}}

El objetivo de esta prueba de habilidades es ayudarte a evaluar si entiendes las [imágenes y cómo incrustarlas en HTML](/es/docs/Learn_web_development/Core/Structuring_content/HTML_images).

> [!NOTE]
> Para obtener ayuda, lee nuestra guía de uso de [Pon a prueba tus habilidades](/es/docs/Learn_web_development). También puedes contactarnos a través de uno de nuestros [canales de comunicación](/es/docs/MDN/Community/Communication_channels).

## Imágenes 1

En esta tarea, queremos que incrustes en la página una imagen de unos arándanos.

Para completar la tarea:

1. Añade la ruta de la imagen en el atributo adecuado para incrustarla en la página. La imagen se llama `blueberries.jpg` y está disponible en la ruta `https://github.com/mdn/learning-area/blob/main/html/multimedia-and-embedding/tasks/images/blueberries.jpg?raw=true`.
2. Añade un texto alternativo en el atributo adecuado para describir la imagen a las personas que no pueden verla.
3. Dale al elemento `<img>` un atributo `width` de `400` y un atributo `height` adecuado para que se muestre con la {{glossary("aspect ratio", "relación de aspecto")}} correcta y no provoque un nuevo renderizado al cargarse. El {{glossary("intrinsic size", "tamaño intrínseco")}} de la imagen es de 615 x 419 píxeles.

El punto de partida de la tarea se ve así:

{{ EmbedLiveSample('images-1', "100%", 200) }}

Este es el código de este punto de partida:

```html live-sample___images-1
<h1>Inserción básica de imagen</h1>

<img />

<p>Deberías ver una foto de unos arándanos arriba.</p>
```

<!-- Código CSS compartido/de configuración -->

```css hidden live-sample___images-1 live-sample___images-2 live-sample___images-3 live-sample___images-1-finished live-sample___images-2-finished live-sample___images-3-finished
body {
  background-color: white;
  color: #333333;
  font:
    1em / 1.4 "Helvetica Neue",
    "Helvetica",
    "Arial",
    sans-serif;
  padding: 1em;
  margin: 0;
}

* {
  box-sizing: border-box;
}

img {
  border: 1px solid black;
}
```

El contenido actualizado debería verse así:

{{ EmbedLiveSample('images-1-finished', "100%", 460) }}

<details>
<summary>Haz clic aquí para ver la solución</summary>

Tu HTML terminado debería verse así:

```html-nolint live-sample___images-1-finished
<h1>Inserción básica de imagen</h1>

<img src="https://github.com/mdn/learning-area/blob/main/html/multimedia-and-embedding/tasks/images/blueberries.jpg?raw=true"
     alt="arándanos" width="400" height="273" />

<p>Deberías ver una foto de unos arándanos arriba.</p>
```

Calculamos el valor correcto de `height` con el cálculo 400 x 419/615.

</details>

## Imágenes 2

En esta tarea ya tienes una imagen con todas sus características, pero queremos que añadas una información sobre herramientas (_tooltip_) que aparezca al pasar el ratón por encima de la imagen. Deberías poner en ella información adecuada.

El punto de partida de la tarea se ve así:

{{ EmbedLiveSample('images-2', "100%", 600) }}

Este es el código de este punto de partida:

```html live-sample___images-2
<h1>Título básico de imagen</h1>

<img
  src="https://github.com/mdn/learning-area/blob/main/html/multimedia-and-embedding/tasks/images/larch.jpg?raw=true"
  alt="Varios árboles altos de hoja perenne llamados alerces" />
```

No incluimos el contenido terminado de esta tarea, porque se ve igual que el punto de partida.

<details>
<summary>Haz clic aquí para ver la solución</summary>

Tu HTML terminado debería verse así:

```html-nolint live-sample___images-2-finished
<h1>Título básico de imagen</h1>

<img
  src="https://github.com/mdn/learning-area/blob/main/html/multimedia-and-embedding/tasks/images/larch.jpg?raw=true"
  alt="Varios árboles altos de hoja perenne llamados alerces"
  title="Y ahora, el número 1: el alerce" />
```

</details>

## Imágenes 3

En esta tarea se te proporcionan una imagen con todas sus características y un texto de pie de imagen. Lo que tienes que hacer es añadir elementos que asocien la imagen con el pie de imagen.

El punto de partida de la tarea se ve así:

{{ EmbedLiveSample('images-3', "100%", 600) }}

Este es el código de este punto de partida:

```html live-sample___images-3
<h1>Imagen y pie de imagen</h1>

<img
  src="https://github.com/mdn/learning-area/blob/main/html/multimedia-and-embedding/tasks/images/firefox.png?raw=true"
  alt="Un zorro abstracto en llamas envolviendo una esfera azul"
  width="446"
  height="460" />
El logotipo de Firefox de 2019
```

```css hidden live-sample___images-3 live-sample___images-3-finished
figcaption {
  font-style: italic;
}
```

El contenido actualizado debería verse así:

{{ EmbedLiveSample('images-3-finished', "100%", 640) }}

<details>
<summary>Haz clic aquí para ver la solución</summary>

Tu HTML terminado debería verse así:

```html live-sample___images-3-finished
<h1>Imagen y pie de imagen</h1>

<figure>
  <img
    src="https://github.com/mdn/learning-area/blob/main/html/multimedia-and-embedding/tasks/images/firefox.png?raw=true"
    alt="Un zorro abstracto en llamas envolviendo una esfera azul"
    width="446"
    height="460" />
  <figcaption>El logotipo de Firefox de 2019</figcaption>
</figure>
```

</details>

{{PreviousMenuNext("Learn_web_development/Core/Structuring_content/HTML_images", "Learn_web_development/Core/Structuring_content/HTML_video_and_audio", "Learn_web_development/Core/Structuring_content")}}
