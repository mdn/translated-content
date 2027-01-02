---
title: Enumerado
slug: Glossary/Enumerated
l10n:
  sourceCommit: 1d5f6ed5785d8a222ea9cfb0a4d9bd6c941e01d8
---

En informática, un tipo **enumerado** es un tipo de datos formado por un conjunto limitado de valores con nombre.

## Atributos enumerados de HTML

En HTML, los [atributos enumerados](https://html.spec.whatwg.org/multipage/common-microsyntaxes.html#enumerated-attribute) son atributos con un conjunto limitado y predefinido de valores de texto. Por ejemplo, el atributo global [`dir`](/es/docs/Web/HTML/Reference/Global_attributes/dir) de HTML tiene tres valores válidos: `ltr`, `rtl` y `auto`. Al igual que ocurre con los nombres de las etiquetas HTML, los atributos enumerados de HTML y sus valores no distinguen entre mayúsculas y minúsculas, por lo que `LTR`, `RTL` y `AUTO` también funcionarán. La propiedad reflejada en IDL, {{domxref("HTMLElement.dir")}}, también se puede establecer con un valor escrito indistintamente en mayúsculas o minúsculas, pero siempre devolverá el formato canónico del valor definido en la especificación (en este ejemplo, los valores en minúsculas). Consulta [Reflexión de atributos](/es/docs/Web/API/Document_Object_Model/Reflected_attributes) para obtener más información.

Cada atributo enumerado tiene un valor predeterminado para cuando el atributo está presente sin valor (falta el valor) y otro valor predeterminado para cuando se le asigna un valor no válido. A diferencia de los {{Glossary("Boolean/HTML", "atributos booleanos")}} de HTML —que siempre son verdaderos cuando el atributo está presente, tanto si el valor está presente, se ha omitido o no es válido—, en los atributos enumerados de HTML el valor predeterminado para un valor omitido puede ser distinto del valor predeterminado para los valores no válidos. Por ejemplo, el atributo global [`contenteditable`](/es/docs/Web/HTML/Reference/Global_attributes/contenteditable) de HTML tiene dos palabras clave válidas: `true` y `false`. Si el atributo está presente pero no se establece ningún valor, el valor es `true`. Si se establece un valor, pero no es válido, como `contenteditable="contenteditable"`, el valor se corresponde con un tercer estado, `inherit`.

## Atributos enumerados de ARIA

Los estados y propiedades de ARIA, al formar parte de HTML, también tienen atributos enumerados. Si un atributo ARIA incluye tanto el valor `true` como el valor `false` en su lista de valores enumerados, por lo general trata un atributo omitido como `false` y un valor no válido como `true`, mientras que el valor predeterminado para la cadena vacía o el valor omitido depende del atributo.

Por ejemplo, el atributo `aria-current` acepta una lista limitada de valores que incluye `page`, `step`, `location`, `date`, `time`, `true` y `false`. En este caso, si el atributo no está presente, su valor es una cadena vacía, está presente sin valor o se establece en `aria-current="false"`, el atributo se considera falso y no se expone al usuario. Cualquier cadena no vacía que no esté en la lista de valores enumerados se trata como si se hubiera establecido `aria-current="true"`.

## Propiedades enumerables de JavaScript

En JavaScript, las propiedades enumerables son aquellas cuyo indicador interno de enumerabilidad está establecido en true, que es el valor predeterminado de las propiedades creadas mediante una asignación simple o un inicializador de propiedad. La mayoría de los mecanismos de iteración (como los bucles [`for...in`](/es/docs/Web/JavaScript/Reference/Statements/for...in) y [`Object.keys`](/es/docs/Web/JavaScript/Reference/Global_Objects/Object/keys)) solo recorren las claves enumerables.

## Véase también

- {{Glossary("Boolean", "Booleano")}}
- [Tipos de datos y estructuras de datos de JavaScript](/es/docs/Web/JavaScript/Guide/Data_structures)
- [Atributos enumerados](https://html.spec.whatwg.org/multipage/common-microsyntaxes.html#enumerated-attribute) en el Estándar HTML
- [Reflexión de atributos](/es/docs/Web/API/Document_Object_Model/Reflected_attributes)
