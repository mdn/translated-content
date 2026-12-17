---
title: Pseudoclase CSS `:state()`
short-title: :state()
slug: Web/CSS/Reference/Selectors/:state
l10n:
  sourceCommit: 28f5f3b9b463fa842fa686ccc73c9e1d9b06282b
---

La [pseudoclase](/es/docs/Web/CSS/Reference/Selectors/Pseudo-classes) de [CSS](/es/docs/Web/CSS) **`:state()`** selecciona los [elementos personalizados](/es/docs/Web/API/Web_components/Using_custom_elements) que tienen el estado personalizado especificado.

## Sintaxis

```css-nolint
:state(<custom identifier>) {
  /* ... */
}
```

### Parámetros

La pseudoclase `:state()` recibe como argumento un identificador personalizado que representa el estado del elemento personalizado que se quiere seleccionar.

## Descripción

Los elementos pueden cambiar de estado debido a la interacción del usuario y otros factores.
Por ejemplo, un elemento puede estar en el estado "hover" cuando el usuario pasa el puntero por encima, o un enlace puede estar en el estado "visited" después de que el usuario haga clic en él.
A los elementos que proporcionan los navegadores se les pueden aplicar estilos según estos estados mediante pseudoclases CSS como {{cssxref(":hover")}} y {{cssxref(":visited")}}.
Del mismo modo, los [elementos personalizados autónomos](/es/docs/Web/API/Web_components/Using_custom_elements#tipos_de_elementos_personalizados) (elementos personalizados que no derivan de elementos integrados) pueden exponer sus estados, lo que permite que las páginas que los usan les apliquen estilos mediante la pseudoclase `:state()` de CSS.

Los estados de un elemento personalizado se representan mediante valores de tipo cadena.
Estos valores se añaden a un objeto [`CustomStateSet`](/es/docs/Web/API/CustomStateSet) asociado al elemento o se eliminan de él.
La pseudoclase `:state()` de CSS selecciona un elemento cuando el identificador, pasado como argumento, está presente en el `CustomStateSet` del elemento.

La pseudoclase `:state()` también permite seleccionar estados personalizados dentro de la implementación de un elemento personalizado.
Para ello, se usa `:state()` dentro de la función de pseudoclase [`:host()`](/es/docs/Web/CSS/Reference/Selectors/:host_function), la cual selecciona un estado únicamente dentro del shadow DOM del propio elemento personalizado.

Además, el pseudoelemento [`::part()`](/es/docs/Web/CSS/Reference/Selectors/::part) seguido de la pseudoclase `:state()` permite seleccionar las [shadow parts](/es/docs/Web/CSS/Guides/Shadow_parts) de un elemento personalizado que están en un estado específico. (Las **shadow parts** son partes del shadow tree de un elemento personalizado que se exponen explícitamente a la página que lo contiene para que pueda darles estilo).

## Ejemplos

### Seleccionar un estado personalizado

Este CSS muestra cómo cambiar a `red` el borde del elemento personalizado autónomo `<labeled-checkbox>` cuando está en el estado "checked".

```css
labeled-checkbox {
  border: dashed red;
}
labeled-checkbox:state(checked) {
  border: solid;
}
```

Para ver este código funcionando en vivo, consulta el ejemplo [Seleccionar el estado personalizado de un elemento personalizado de casilla de verificación](/es/docs/Web/API/CustomStateSet) en la página de `CustomStateSet`.

### Seleccionar un estado personalizado en el shadow DOM de un elemento personalizado

En este ejemplo se muestra cómo usar la pseudoclase `:state()` dentro de la función de pseudoclase [`:host()`](/es/docs/Web/CSS/Reference/Selectors/:host_function) para seleccionar estados personalizados dentro de la implementación de un elemento personalizado.

El siguiente CSS inserta un `[x]` gris antes del elemento cuando este se encuentra en el estado "checked".

```css
:host(:state(checked))::before {
  content: "[x]";
}
```

Para ver este código funcionando en vivo, consulta el ejemplo [Seleccionar el estado personalizado de un elemento personalizado de casilla de verificación](/es/docs/Web/API/CustomStateSet) en la página de `CustomStateSet`.

### Seleccionar un estado personalizado en una shadow part

Este ejemplo muestra cómo usar la pseudoclase `:state()` para seleccionar las [shadow parts](/es/docs/Web/CSS/Guides/Shadow_parts) de un elemento personalizado.

Para definir una shadow part y ponerle nombre se usa el atributo [`part`](/es/docs/Web/HTML/Reference/Global_attributes/part).
Por ejemplo, imagina un elemento personalizado llamado `<question-box>` que usa un elemento personalizado `<labeled-checkbox>` como una shadow part llamada `checkbox`:

```js
shadowRoot.innerHTML = `<labeled-checkbox part='checkbox'>Sí</labeled-checkbox>`;
```

El siguiente código CSS muestra cómo usar el pseudoelemento [`::part()`](/es/docs/Web/CSS/Reference/Selectors/::part) para seleccionar la shadow part `'checkbox'`.
Después, muestra cómo usar el pseudoelemento `::part()` seguido de la pseudoclase `:state()` para seleccionar esa misma parte cuando se encuentra en el estado `checked`.

```css
question-box::part(checkbox) {
  color: red;
}

question-box::part(checkbox):state(checked) {
  color: green;
  outline: dashed 1px green;
}
```

Para ver este código funcionando en vivo, consulta el ejemplo [Seleccionar un estado personalizado en una shadow part de un elemento personalizado](/es/docs/Web/API/CustomStateSet) en la página de `CustomStateSet`.

## Especificaciones

{{Specifications}}

## Compatibilidad con navegadores

{{Compat}}

## Véase también

- [`CustomStateSet`](/es/docs/Web/API/CustomStateSet)
- [Pseudoclases](/es/docs/Web/CSS/Reference/Selectors/Pseudo-classes)
- [Aprender: Pseudoclases y pseudoelementos](/es/docs/Learn_web_development/Core/Styling_basics/Pseudo_classes_and_elements)
- [Estados personalizados y selectores CSS de la pseudoclase de estado personalizado](/es/docs/Web/API/Web_components/Using_custom_elements#estados_personalizados_y_selectores_css_de_la_pseudoclase_de_estado_personalizado) en [Usar elementos personalizados](/es/docs/Web/API/Web_components/Using_custom_elements)
