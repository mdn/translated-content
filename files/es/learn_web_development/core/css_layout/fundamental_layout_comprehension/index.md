---
title: "Desafío: Comprensión fundamental del diseño"
short-title: "Desafío: Diseño fundamental"
slug: Learn_web_development/Core/CSS_layout/Fundamental_Layout_Comprehension
l10n:
  sourceCommit: 1402df2877308c09ea2aa1460f1c97c634bd7624
---

{{PreviousMenuNext("Learn_web_development/Core/CSS_layout/Test_your_skills/Grid", "Learn_web_development/Core/CSS_layout/Responsive_Design", "Learn_web_development/Core/CSS_layout")}}

Este desafío pondrá a prueba tu conocimiento sobre las funciones de diseño que hemos cubierto hasta ahora en el módulo, es decir, flexbox, flotación, cuadrícula y posicionamiento. Al final, habrás desarrollado el diseño de una página web utilizando todas estas herramientas fundamentales.

## Punto de partida

Vamos a pedirte que resuelvas este desafío en tu entorno de desarrollo local; lo ideal es ver el ejemplo en una ventana completa del navegador para asegurarte de que las características de diseño funcionen como se espera.

1. Crea una nueva carpeta en tu computadora llamada `layout-challenge`.
2. Dentro de la carpeta, crea un archivo `index.html` y pega el siguiente contenido en él:

   ```html
   <!doctype html>
   <html lang="es">
     <head>
       <meta charset="utf-8" />
       <meta name="viewport" content="width=device-width, initial-scale=1" />
       <title>Tarea de diseño</title>
       <link href="style.css" rel="stylesheet" type="text/css" />
     </head>

     <body>
       <div class="logo">¡Mi sitio web emocionante!</div>

       <nav>
         <ul>
           <li><a href="">Inicio</a></li>
           <li><a href="">Blog</a></li>
           <li><a href="">Acerca de nosotros</a></li>
           <li><a href="">Nuestra historia</a></li>
           <li><a href="">Contacto</a></li>
         </ul>
       </nav>

       <main class="grid">
         <article>
           <h1>Una publicación de blog emocionante</h1>
           <img src="images/square6.jpg" alt="ejemplo" class="feature" />
           <p>
             Lorem ipsum dolor sit amet, consectetur adipiscing elit. Duis non
             justo at erat egestas porttitor vel nec tortor. Mauris in molestie
             ipsum. Vivamus diam elit, ornare ornare nisi vitae, ullamcorper
             pharetra ligula. In vel lacus quis nulla sollicitudin pellentesque.
           </p>

           <p>
             Nunc vitae eleifend odio, eget tincidunt sem. Cras et varius justo.
             Nulla sollicitudin quis urna vitae efficitur. Pellentesque
             hendrerit molestie arcu sit amet lacinia. Vivamus vulputate sed
             purus at eleifend. Phasellus malesuada sem vel libero hendrerit,
             sed finibus massa porta. Vestibulum luctus scelerisque libero, sit
             amet sagittis eros sollicitudin ac. Class aptent taciti sociosqu ad
             litora torquent per conubia nostra, per inceptos himenaeos.
           </p>

           <p>
             Phasellus tincidunt eros iaculis, feugiat mi at, eleifend mauris.
             Quisque porttitor lacus eu massa condimentum, eu tincidunt nisl
             consequat. Nunc egestas lacus dolor, id scelerisque ante tincidunt
             ac. In risus massa, sodales ac enim eu, iaculis eleifend lorem.
           </p>

           <p>
             Maecenas euismod condimentum enim, non rhoncus neque tempor ut.
             Vestibulum eget nisi ornare, vehicula felis id, aliquet nibh. Donec
             in mauris in diam aliquam commodo nec ac nunc. Aliquam nisl risus,
             eleifend a iaculis id, tempor vel tortor. Nam ullamcorper dictum
             tellus id rhoncus. Sed quis nulla in mi aliquam euismod nec eu
             metus.
           </p>

           <p>
             Nam orci nulla, convallis aliquet ante ut, lobortis hendrerit
             risus. Nulla malesuada porta turpis in consequat. Duis suscipit
             nulla a mauris pellentesque vehicula. Fusce euismod, mi malesuada
             venenatis vestibulum, metus erat faucibus dui, vel rutrum turpis
             nibh ut diam.
           </p>

           <p>
             Nam ornare et mauris eget tincidunt. Nam ornare et mauris eget
             tincidunt. Donec et ipsum a orci elementum commodo et ut ex.
             Vivamus porttitor sem in purus maximus, eu imperdiet felis
             lobortis.
           </p>

           <p>
             Pellentesque ullamcorper dolor ut ullamcorper convallis. Duis a
             orci aliquet, pretium neque ut, auctor purus. Proin viverra
             tincidunt nisi id fringilla. Maecenas interdum risus in ultricies
             finibus. Vestibulum volutpat tincidunt libero, a feugiat leo
             suscipit in. Sed eget lacus rutrum, semper ligula a, vestibulum
             ipsum. Mauris in odio fringilla, accumsan eros blandit, mattis
             odio. Ut viverra mollis augue, vitae ullamcorper velit hendrerit
             eu. Curabitur mi lacus, condimentum in auctor sed, ornare sed leo.
           </p>
         </article>

         <aside>
           <h2>Fotografía</h2>
           <ul class="photos">
             <li><img src="images/square1.jpg" alt="ejemplo" /></li>
             <li><img src="images/square2.jpg" alt="ejemplo" /></li>
             <li><img src="images/square3.jpg" alt="ejemplo" /></li>
             <li><img src="images/square4.jpg" alt="ejemplo" /></li>
             <li><img src="images/square5.jpg" alt="ejemplo" /></li>
           </ul>
         </aside>
       </main>
     </body>
   </html>
   ```

3. Dentro de la carpeta, crea un archivo `style.css` y pega el siguiente contenido en él:

   ```css
   * {
     box-sizing: border-box;
   }

   body {
     background-color: white;
     color: #333333;
     margin: 0;
     font: 1.2em / 1.6 sans-serif;
   }

   img {
     max-width: 100%;
     display: block;
     border: 1px solid black;
   }

   .logo {
     font-size: 200%;
     padding: 50px 20px;
     margin: 0 auto;
     max-width: 980px;
   }

   .grid {
     margin: 0 auto;
     max-width: 980px;
   }

   nav {
     background-color: black;
     padding: 0.5em;
   }

   nav ul {
     margin: 0;
     padding: 0;
     list-style: none;
   }

   nav a {
     color: white;
     text-decoration: none;
     padding: 0.5em 1em;
   }

   .photos {
     list-style: none;
     margin: 0;
     padding: 0;
   }

   .feature {
     width: 200px;
   }
   ```

4. Dentro de la carpeta, crea una subcarpeta llamada `images` y guarda en ella los siguientes archivos de imagen:
   - [`square1.jpg`](https://mdn.github.io/shared-assets/images/examples/learn/balloons/square1.jpg)
   - [`square2.jpg`](https://mdn.github.io/shared-assets/images/examples/learn/balloons/square2.jpg)
   - [`square3.jpg`](https://mdn.github.io/shared-assets/images/examples/learn/balloons/square3.jpg)
   - [`square4.jpg`](https://mdn.github.io/shared-assets/images/examples/learn/balloons/square4.jpg)
   - [`square5.jpg`](https://mdn.github.io/shared-assets/images/examples/learn/balloons/square5.jpg)
   - [`square6.jpg`](https://mdn.github.io/shared-assets/images/examples/learn/balloons/square6.jpg)
5. Guarda tus archivos y carga `index.html` en un navegador para empezar a probar. El punto de partida de la página tiene un estilo básico pero sin diseño, y debería verse algo como esto:

   ![Punto de partida de la tarea de diseño. Los elementos no están dispuestos de forma ordenada. Hay un título de sitio web, encima de una barra de navegación negra con 5 enlaces alineados a la izquierda, seguido del título de la publicación del blog y el contenido de la publicación. Entre el título del blog y el contenido del blog hay una foto que está alineada a la izquierda.](layout-task-start.png)

## Resumen del proyecto

Se te ha proporcionado HTML sin formato, CSS básico e imágenes. Ahora necesitas crear un diseño para la página.

Las tareas que debes lograr son:

1. Mostrar los elementos de navegación en una fila, con la misma cantidad de espacio entre los elementos y una cantidad menor de espacio en ambos extremos de la fila.
2. Dar estilo a la barra de navegación para que se desplace normalmente con el contenido y luego quede fija en la parte superior de la ventana gráfica cuando la alcance.
3. Hacer que la imagen con la clase `"feature"` dentro del artículo tenga texto ajustado a su alrededor hacia la derecha y la parte inferior, con una cantidad adecuada de espacio entre la imagen y el texto.
4. Mostrar los elementos {{htmlelement("article")}} y {{htmlelement("aside")}} como un diseño de dos columnas, donde el primero sea tres veces más ancho que el segundo. Las columnas deben tener un tamaño flexible para que, si la ventana del navegador se reduce, las columnas se vuelvan más estrechas. Incluye un espacio de 20 píxeles entre las dos columnas.
5. Las fotografías deben mostrarse como una cuadrícula de dos columnas del mismo tamaño y con un espacio de 5 píxeles entre las imágenes.

## Pistas y consejos

- No necesitarás editar el HTML para completar este desafío.
- Hay varias formas de lograr algunas de las tareas del resumen del proyecto, y a menudo no hay una única forma correcta o incorrecta de hacer las cosas. Prueba algunos enfoques diferentes y ve cuál funciona mejor. Toma notas mientras experimentas.

## Ejemplo

La siguiente captura de pantalla muestra un ejemplo de cómo debería verse el diseño terminado para la página:

![Sitio web de la tarea de diseño terminada. Los elementos están dispuestos de forma ordenada. Hay un título de sitio web, encima de una barra de navegación negra que contiene 5 enlaces espaciados uniformemente. Debajo de la barra de navegación, hay dos secciones. En el lado izquierdo hay una publicación de blog: un título de publicación de blog seguido del contenido de la publicación. El contenido del blog se ajusta alrededor de una foto que está alineada a la izquierda. En el lado derecho hay un título de 'fotografía' sobre un grupo de imágenes dispuestas en una cuadrícula de dos imágenes de ancho.](layout-task-complete.png)

<details>
<summary>Haz clic aquí para mostrar una posible solución</summary>

El CSS terminado se ve así:

```css
* {
  box-sizing: border-box;
}

body {
  background-color: white;
  color: #333333;
  margin: 0;
  font: 1.2em / 1.6 sans-serif;
}

img {
  max-width: 100%;
  display: block;
  border: 1px solid black;
}

.logo {
  font-size: 200%;
  padding: 50px 20px;
  margin: 0 auto;
  max-width: 980px;
}

.grid {
  margin: 0 auto;
  max-width: 980px;
  /* Solución: Mostrar <article> y <aside> como dos columnas flexibles,
  con <article> tres veces más ancho que <aside> y un espacio de 20px */
  display: grid;
  grid-template-columns: 3fr 1fr;
  gap: 20px;
}

nav {
  background-color: black;
  padding: 0.5em;
  /* Solución: Hacer que la barra de navegación se desplace normalmente
  con el contenido y luego quede fija en la parte superior de la ventana gráfica */
  top: 0;
  position: sticky;
}

nav ul {
  margin: 0;
  padding: 0;
  list-style: none;
  /* Solución: Mostrar los elementos de navegación en una fila con espacio
  igual entre ellos y menos espacio en los extremos */
  display: flex;
  justify-content: space-around;
}

nav a {
  color: white;
  text-decoration: none;
  padding: 0.5em 1em;
}

.photos {
  list-style: none;
  margin: 0;
  padding: 0;
  /* Solución: Mostrar las fotos en una cuadrícula de dos columnas iguales
  con un espacio de 5px */
  display: grid;
  gap: 5px;
  grid-template-columns: 1fr 1fr;
}

.feature {
  width: 200px;
  /* Solución: Ajustar el texto alrededor de la imagen "feature" a la derecha
  y abajo, con espacio adecuado entre la imagen y el texto */
  float: left;
  margin: 8px 30px 20px 0;
}
```

</details>

{{PreviousMenuNext("Learn_web_development/Core/CSS_layout/Test_your_skills/Grid", "Learn_web_development/Core/CSS_layout/Responsive_Design", "Learn_web_development/Core/CSS_layout")}}
