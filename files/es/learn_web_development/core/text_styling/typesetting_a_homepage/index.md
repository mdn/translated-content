---
title: "Desafío: Diseñar la página de inicio de una escuela comunitaria"
short-title: "Desafío: Página de inicio de una escuela comunitaria"
slug: Learn_web_development/Core/Text_styling/Typesetting_a_homepage
l10n:
  sourceCommit: 3064cbe8212ea919874fb21120a89657afccba25
---

{{PreviousMenuNext("Learn_web_development/Core/Text_styling/Web_fonts", "Learn_web_development/Core/CSS_layout", "Learn_web_development/Core/Text_styling")}}

En este desafío, pondremos a prueba tu comprensión de las técnicas de estilo de texto que hemos visto a lo largo de este módulo, pidiéndote que diseñes el texto de la página de inicio de una escuela comunitaria. Es posible que te diviertas un poco en el camino.

## Punto de partida

Resolverás este desafío en tu entorno de desarrollo local; lo ideal es que veas el ejemplo en una ventana completa del navegador para asegurarte de que vas por buen camino.

1. Crea una nueva carpeta en tu computadora llamada `typesetting-challenge`.
2. Dentro de la carpeta, crea un archivo `index.html` y pega en él el siguiente contenido:

   ```html
   <!doctype html>
   <html lang="es">
     <head>
       <meta charset="utf-8" />
       <meta name="viewport" content="width=device-width" />
       <title>Escuela Comunitaria St Huxley's</title>
       <link href="style.css" type="text/css" rel="stylesheet" />
     </head>
     <body>
       <header>
         <h1>Escuela Comunitaria St Huxley's</h1>
       </header>

       <main>
         <section>
           <h2>Un mundo feliz</h2>

           <p>
             Ahí afuera hay un mundo nuevo. Nuestros hijos se enfrentan a
             situaciones cada vez más competitivas a medida que avanzan por las
             distintas etapas de su vida, con
             <a href="https://es.wikipedia.org/wiki/Examen">exámenes</a>,
             <a href="https://es.wikipedia.org/wiki/Empleo">empleos</a>,
             <a href="https://es.wikipedia.org/wiki/Carrera_profesional"
               >carreras</a
             >
             y otras decisiones de vida. Tener la mentalidad equivocada o tomar
             malas decisiones puede causar problemas en cualquier etapa.
           </p>

           <p>
             Como madres, padres o tutores preocupados, sin duda querrán darles
             a sus hijos el mejor comienzo posible en la vida, y han llegado al
             lugar indicado.
           </p>

           <h2>El mejor comienzo en la vida</h2>

           <p>
             En St Huxley's nos enorgullece no solo dar a nuestros estudiantes
             una educación de primera calidad, sino también la inteligencia
             <a href="https://es.wikipedia.org/wiki/Sociedad">social</a> y
             <a href="https://es.wikipedia.org/wiki/Emoci%C3%B3n">emocional</a>
             que necesitan para triunfar en el futuro. No solo destacamos en
             materias como genética, minería de datos y química, sino que
             también incluimos clases obligatorias de:
           </p>

           <ul>
             <li>Resiliencia emocional</li>
             <li>Pensamiento crítico</li>
             <li>Juicio</li>
             <li>Asertividad</li>
             <li>Concentración y determinación</li>
           </ul>

           <p>
             Si te interesa, no dudes en ponerte en contacto; nos encantará
             saber de ti:
           </p>

           <ol>
             <li>
               <a href="#">Llámanos</a> o <a href="#">escríbenos</a> para
               obtener más información.
             </li>
             <li>
               <a href="#">Pide un folleto</a>, que incluye un formulario de
               inscripción.
             </li>
             <li><a href="#">¡Agenda una visita</a>!</li>
           </ol>
         </section>

         <aside>
           <h2>Cursos destacados</h2>

           <ul>
             <li><a href="#">Ingeniería genética</a></li>
             <li><a href="#">Química orgánica</a></li>
             <li><a href="#">Farmacéutica</a></li>
             <li><a href="#">Ciencias del comportamiento</a></li>
             <li><a href="#">Bioquímica</a></li>
             <li><a href="#">Minería de datos</a></li>
             <li><a href="#">Seguridad informática</a></li>
             <li><a href="#">Bioinformática</a></li>
             <li><a href="#">Cibernética</a></li>
           </ul>

           <p><a href="#">Ver todos...</a></p>
         </aside>

         <nav>
           <ul>
             <li><a href="#">Inicio</a></li>
             <li><a href="#">Cómo llegar</a></li>
             <li><a href="#">Cursos</a></li>
             <li><a href="#">Personal</a></li>
             <li><a href="#">Medios</a></li>
             <li><a href="#">Folleto informativo</a></li>
           </ul>
         </nav>
       </main>

       <footer>
         <p>&copy; 2025 Escuela Comunitaria St Huxley's</p>
       </footer>
     </body>
   </html>
   ```

3. Dentro de la carpeta, crea un archivo `style.css` y pega en él el siguiente contenido:

   ```css
   /* Configuración general */

   * {
     box-sizing: border-box;
   }

   body {
     margin: 0 auto;
     padding: 0 20px;
     min-width: 980px;
     max-width: 1400px;
   }

   /* Diseño */

   main {
     display: grid;
     grid-template-columns: 5fr 2fr 2fr;
     gap: 40px;
     padding: 20px 0;
   }

   /* Encabezado y pie de página */

   header {
     border-bottom: 5px solid #aa6666;
   }

   footer {
     border-top: 5px solid #aa6666;
   }

   footer p {
     text-align: center;
   }
   ```

4. Descarga el icono [`external-link-52.png`](https://mdn.github.io/shared-assets/images/examples/external-link-52.png) y guárdalo en la carpeta, al mismo nivel que los archivos de código.

5. Guarda tus archivos y carga `index.html` en un navegador para empezar a probar.

## Resumen del proyecto

Se te ha proporcionado el HTML de la página de inicio de una escuela comunitaria imaginaria, además de un CSS que distribuye el contenido en tres columnas y le da algunos otros estilos básicos. Tienes que añadir reglas al final del archivo CSS para resolver los desafíos que se describen en las siguientes secciones.

### Aplicar fuentes a la página

1. Elige las fuentes de los encabezados y del cuerpo que vas a aplicar a la página:
   - Como se trata de una escuela, las fuentes deberían darle al sitio un aire bastante serio y confiable. Funcionaría bien una fuente serif para todo el texto del cuerpo, combinada con una fuente gruesa o slab para los encabezados.
   - Tú eliges si quieres usar un servicio de fuentes en línea, como Google Fonts, para acceder a las fuentes, o descargar los archivos de fuentes de forma local en tu proyecto. Elijas lo que elijas, haz que tus fuentes estén disponibles para tu página. Si eliges usar archivos de fuentes locales, usa un servicio adecuado para generar código `@font-face` a prueba de balas para ellas.
2. Aplica la fuente del cuerpo a toda la página y la fuente de los encabezados a tus encabezados.

### Estilo general del texto

1. Dale a tus encabezados y a otros tipos de elementos tamaños de fuente adecuados, definidos con una unidad relativa apropiada.
2. Dale a tu texto del cuerpo un `line-height` adecuado.
3. Centra en la página tu encabezado de nivel superior.
4. Quita el margen inferior de tus encabezados de segundo nivel.
5. Dale a tus encabezados y a tu texto del cuerpo algo de `letter-spacing` para que no se vean demasiado apretados y las letras respiren un poco.
6. Dale al primer párrafo después de cada encabezado del `<section>` un poco de sangría, por ejemplo `2rem`.

### Estilo de los enlaces

1. Dale a los estados normal, visitado, con foco y al pasar el ratón algunos colores que combinen con el color de las barras horizontales de la parte superior e inferior de la página.
2. Haz que los enlaces estén subrayados por defecto, pero que el subrayado desaparezca al pasar el ratón por encima o al darles el foco.
3. Quita el contorno de foco predeterminado de TODOS los enlaces de la página.
4. Haz que los enlaces _externos_ tengan el icono de enlace externo a su derecha, con un tamaño adecuado.

### Estilo de las listas

1. Asegúrate de que el espaciado de tus listas y de sus elementos combine bien con el estilo general de la página. Cada lista debe tener el mismo `line-height` y el mismo margen superior e inferior que los párrafos.
2. Dale a los elementos de tus listas viñetas adecuadas para el diseño de la página. Tú decides si eliges una imagen de viñeta personalizada o algo diferente.

### Estilo del menú de navegación

Dale estilo a tu menú de navegación para que armonice con la página. Esto lo dejamos en gran parte a tu criterio, pero aquí tienes algunos consejos y sugerencias:

1. Haz que los enlaces parezcan botones, tan anchos como la columna en la que están y lo bastante altos para que los elementos de navegación ocupen un espacio razonable.
2. Aplica al texto de los enlaces de navegación la misma fuente que aplicaste a tus encabezados.
3. Asegúrate de que el área de clic de cada enlace se amplíe para ocupar todo su elemento de lista padre.
4. Centra el texto dentro de cada enlace.
5. Pon el texto en mayúsculas (¡con CSS, no editando el HTML!).

## Pistas y consejos

- No necesitas editar el HTML para este ejercicio, salvo que sea necesario para aplicar las fuentes a la página.

## Ejemplo

La siguiente captura de pantalla muestra cómo se ve la página al principio:

![Captura de pantalla del estado inicial de la página. El encabezado superior dice "St Huxley's Community College" y el pie de página muestra un aviso de derechos de autor. Unas líneas rojas separan el encabezado y el pie de página del contenido. El contenido principal tiene tres columnas: una con el texto del cuerpo y dos con listas de enlaces. El texto se muestra con los estilos predeterminados del navegador](example-start.png)

Por otro lado, la siguiente captura de pantalla muestra un ejemplo de cómo podría verse el diseño terminado:

![Captura de pantalla del diseño terminado del desafío. El encabezado superior dice "St Huxley's Community College". Una línea roja separa el encabezado del contenido. El contenido principal tiene tres columnas: una con el texto del cuerpo, otra con una lista de enlaces y una barra de navegación vertical en la tercera columna. El texto se muestra con estilos adecuados](example-finished.png)

<details>
<summary>Haz clic aquí para ver una posible solución</summary>

Nuestro CSS terminado se ve así:

```css
/* Solución: Aplicar fuentes a la página */

@import "https://fonts.googleapis.com/css2?family=Bevan:ital@0;1&family=IBM+Plex+Serif:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;1,100;1,200;1,300;1,400;1,500;1,600;1,700&display=swap";

html {
  font-family: "IBM Plex Serif", serif;
}

h1,
h2 {
  font-family: "Bevan", serif;
}

/* Configuración general */

* {
  box-sizing: border-box;
}

body {
  margin: 0 auto;
  padding: 0 20px;
  min-width: 980px;
  max-width: 1400px;
}

/* Diseño */

main {
  display: grid;
  grid-template-columns: 5fr 2fr 2fr;
  gap: 40px;
  padding: 20px 0;
}

/* Encabezado y pie de página */

header {
  border-bottom: 5px solid #aa6666;
}

footer {
  border-top: 5px solid #aa6666;
}

footer p {
  text-align: center;
}

/* Solución: Estilo general del texto */

h1 {
  font-size: 3rem;
  text-align: center;
  letter-spacing: 3px;
}

h2 {
  font-size: 2rem;
  margin-bottom: 0;
  letter-spacing: 1px;
}

section h2 + p {
  text-indent: 2rem;
}

p,
li {
  line-height: 1.6;
  letter-spacing: 0.5px;
}

/* Solución: Estilo de los enlaces */

a {
  outline: none;
}

a[href*="http"] {
  padding-right: 16px;
  background: url("external-link-52.png") no-repeat right center;
  background-size: 14px 14px;
}

a:link,
a:visited {
  color: #aa6666;
}

a:focus,
a:hover {
  text-decoration: none;
  color: #773333;
}

/* Solución: Estilo de las listas */

ul,
ol {
  margin: 1rem 0;
}

ul {
  list-style-type: square;
}

ol {
  list-style-type: lower-roman;
}

/* Solución: Estilo del menú de navegación */

nav ul {
  padding-left: 0;
}

nav li {
  list-style-type: none;
  margin-bottom: 1rem;
}

nav li a {
  font-family: "Bevan", serif;
  text-decoration: none;
  display: inline-block;
  width: 100%;
  line-height: 3.5;
  text-transform: uppercase;
  text-align: center;
  letter-spacing: 1px;
  font-size: 1.3rem;
  font-weight: bold;
  border: 1px solid #aa6666;
}

nav li a:focus,
nav li a:hover {
  color: white;
  background: #aa6666;
}

nav li a:active {
  color: white;
  background: black;
}
```

</details>

{{PreviousMenuNext("Learn_web_development/Core/Text_styling/Web_fonts", "Learn_web_development/Core/CSS_layout", "Learn_web_development/Core/Text_styling")}}
