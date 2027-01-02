---
title: Formularios web
slug: Learn_web_development/Extensions/Forms
l10n:
  sourceCommit: 76936e1d9ff271ac59307a0f858d0d7b57f3866a
---

{{NextMenu("Learn_web_development/Extensions/Forms/Your_first_form", "Learn_web_development/Extensions")}}

Este módulo ofrece una serie de artículos que te ayudarán a dominar los conocimientos esenciales de los formularios web. Los formularios web son una herramienta muy poderosa para interactuar con los usuarios: lo más común es usarlos para recopilar datos de los usuarios o para permitirles controlar una interfaz de usuario. Sin embargo, por razones históricas y técnicas, no siempre es obvio cómo aprovecharlos al máximo. En los artículos que se enumeran a continuación, cubriremos todos los aspectos esenciales de los formularios web, como el marcado de su estructura HTML, el estilo de los controles de formulario, la validación de los datos del formulario y el envío de los datos al servidor.

## Prerrequisitos

Antes de empezar este módulo, deberías completar al menos nuestra [Introducción a HTML](/es/docs/Learn_web_development/Core/Structuring_content). En ese punto, los [Tutoriales introductorios](#tutoriales_introductorios) te resultarán fáciles de entender y también podrás aprovechar nuestro tutorial de [Controles de formulario nativos básicos](/es/docs/Learn_web_development/Extensions/Forms/Basic_native_form_controls).

Sin embargo, dominar los formularios requiere algo más que conocimientos de HTML: también necesitas aprender algunas técnicas específicas para dar estilo a los controles de formulario, y hace falta algo de conocimiento de _scripting_ para manejar cosas como la validación y la creación de controles de formulario personalizados. Por eso, antes de revisar las demás secciones que se enumeran a continuación, te recomendamos que primero aprendas algo de [CSS](/es/docs/Learn_web_development/Core/Styling_basics) y de [JavaScript](/es/docs/Learn_web_development/Core/Scripting).

Lo anterior es un buen indicio de por qué pusimos los formularios web en su propio módulo independiente, en lugar de intentar repartirlos entre las áreas de HTML, CSS y JavaScript: los elementos de formulario son más complejos que la mayoría de los demás elementos HTML y, además, requieren una estrecha combinación con técnicas de CSS y JavaScript para sacarles el máximo provecho.

> [!NOTE]
> Si estás trabajando en una computadora, una tableta u otro dispositivo en el que no puedes crear archivos, puedes probar el código en un editor en línea como [CodePen](https://codepen.io/) o [JSFiddle](https://jsfiddle.net/).

## Tutoriales introductorios

- [Tu primer formulario](/es/docs/Learn_web_development/Extensions/Forms/Your_first_form)
  - : El primer artículo de nuestra serie te ofrece tu primera experiencia creando un formulario web: diseñar un formulario sencillo, implementarlo con los elementos HTML adecuados, añadirle un estilo muy sencillo con CSS y ver cómo se envían los datos a un servidor.
- [Cómo estructurar un formulario web](/es/docs/Learn_web_development/Extensions/Forms/How_to_structure_a_web_form)
  - : Con lo básico ya cubierto, veremos con más detalle los elementos que se usan para dar estructura y significado a las distintas partes de un formulario.

## Los distintos controles de formulario

- [Controles de formulario nativos básicos](/es/docs/Learn_web_development/Extensions/Forms/Basic_native_form_controls)
  - : Empezamos esta sección viendo en detalle la funcionalidad de los tipos originales de {{htmlelement("input")}} de HTML y las opciones disponibles para recopilar distintos tipos de datos.
- [Tipos de input de HTML5](/es/docs/Learn_web_development/Extensions/Forms/HTML5_input_types)
  - : Aquí seguimos profundizando en el elemento `<input>`, con los tipos de input adicionales que llegaron con HTML5 y los distintos controles de interfaz y mejoras en la recopilación de datos que ofrecen. Además, veremos el elemento {{htmlelement('output')}}.
- [Otros controles de formulario](/es/docs/Learn_web_development/Extensions/Forms/Other_form_controls)
  - : A continuación, revisamos todos los controles de formulario que no son `<input>` y las herramientas asociadas, como {{htmlelement('select')}}, {{htmlelement('textarea')}}, {{htmlelement('meter')}} y {{htmlelement('progress')}}.

## Tutoriales de estilo de formularios

- [Dar estilo a formularios web](/es/docs/Learn_web_development/Extensions/Forms/Styling_web_forms)
  - : Este artículo ofrece una introducción al estilo de formularios con CSS, con todos los fundamentos que podrías necesitar para tareas de estilo básicas.
- [Estilo avanzado de formularios](/es/docs/Learn_web_development/Extensions/Forms/Advanced_form_styling)
  - : Aquí vemos algunas técnicas de estilo de formularios más avanzadas, necesarias para trabajar con los elementos de formulario a los que es más difícil dar estilo.
- [Elementos select personalizables](/es/docs/Learn_web_development/Extensions/Forms/Customizable_select)
  - : Este artículo explica cómo combinar funciones modernas y específicas de HTML y CSS para crear elementos `<select>` totalmente personalizados. Esto incluye el control total del estilo del botón del select, la lista desplegable, el icono de flecha, la marca de la opción seleccionada y cada elemento `<option>` individual.
- [Cuadros de lista select personalizables](/es/docs/Learn_web_development/Extensions/Forms/Customizable_select_listboxes)
  - : Este artículo continúa el anterior y explica cómo dar estilo a los elementos `<select>` personalizables de tipo cuadro de lista.
- [Pseudoclases de UI](/es/docs/Learn_web_development/Extensions/Forms/UI_pseudo-classes)
  - : Una introducción a las pseudoclases de interfaz de usuario, que permiten seleccionar los controles de formulario HTML según su estado actual.

## Validar y enviar los datos del formulario

- [Validación de formularios en el lado del cliente](/es/docs/Learn_web_development/Extensions/Forms/Form_validation)
  - : Enviar datos no es suficiente: también tenemos que asegurarnos de que los datos que los usuarios introducen en los formularios tengan el formato correcto para procesarlos con éxito y de que no rompan nuestras aplicaciones. También queremos ayudar a nuestros usuarios a rellenar correctamente nuestros formularios y a no frustrarse al usar nuestras aplicaciones. La validación de formularios nos ayuda a alcanzar estos objetivos; este artículo te explica lo que necesitas saber.
- [Enviar los datos de un formulario](/es/docs/Learn_web_development/Extensions/Forms/Sending_and_retrieving_form_data)
  - : Este artículo explica qué ocurre cuando un usuario envía un formulario: ¿a dónde van los datos y cómo los manejamos cuando llegan? También vemos algunos de los problemas de seguridad asociados al envío de datos de formularios.

## Tutoriales adicionales

Los siguientes artículos no forman parte de la ruta de aprendizaje, pero te resultarán interesantes y útiles cuando domines las técnicas anteriores y quieras saber más.

- [Cómo crear controles de formulario personalizados](/es/docs/Learn_web_development/Extensions/Forms/How_to_build_custom_form_controls)
  - : Te encontrarás con casos en los que los _widgets_ nativos de formulario simplemente no ofrecen lo que necesitas, por ejemplo, por su estilo o su funcionalidad. En esos casos, puede que tengas que construir tu propio _widget_ de formulario con HTML puro. Este artículo explica cómo hacerlo y qué aspectos debes tener en cuenta, con un caso práctico.
- [Enviar formularios con JavaScript](/es/docs/Learn_web_development/Extensions/Forms/Sending_forms_through_JavaScript)
  - : Este artículo explica cómo usar un formulario para armar una solicitud HTTP y enviarla con JavaScript personalizado, en lugar del envío estándar de formularios. También explica por qué querrías hacerlo y qué implica. (Véase también [Usar objetos FormData](/es/docs/Web/API/XMLHttpRequest_API/Using_FormData_Objects)).
- [Formularios HTML en navegadores antiguos](/es/docs/Learn_web_development/Extensions/Forms/HTML_forms_in_legacy_browsers)
  - : Este artículo ofrece consejos y trucos para hacer más llevadero el trabajo si alguna vez necesitas que tus formularios HTML funcionen en navegadores antiguos.
- [Métodos y controles de entrada de usuario](/es/docs/Learn_web_development/Extensions/Forms/User_input_methods)
  - : Este artículo muestra las distintas formas en que los usuarios interactúan con los formularios y otros contenidos web, y ofrece recomendaciones para gestionar la entrada de usuario, ejemplos reales y enlaces a más información.

## Véase también

- [Referencia de elementos de formulario HTML](/es/docs/Web/HTML/Reference/Elements#formularios)
- [Referencia de tipos de \<input> de HTML](/es/docs/Web/HTML/Reference/Elements/input)
- [Referencia de atributos HTML](/es/docs/Web/HTML/Reference/Attributes)

{{NextMenu("Learn_web_development/Extensions/Forms/Your_first_form", "Learn_web_development/Extensions")}}
