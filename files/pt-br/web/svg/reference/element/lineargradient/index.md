---
title: linearGradient
slug: Web/SVG/Reference/Element/linearGradient
original_slug: Web/SVG/Element/linearGradient
---

{{SVGRef}}

O elemento `linearGradient` permite que os autores definam gradientes lineares para preenchimento (fill) ou contornos (stroke) de elementos gráficos.

## Usage context

{{svginfo}}

## Exemplo

O exemplo abaixo preenche um retângulo com um gradiente que vai do azul ao verde, da esquerda para a direita.

```html
<svg xmlns="http://www.w3.org/2000/svg" width="240" height="64">
  <defs>
    <linearGradient id="gradiente">
      <stop offset="0%" stop-color="blue" />
      <stop offset="100%" stop-color="green" />
    </linearGradient>
  </defs>
  <rect width="240" height="64" fill="url(#gradiente)" />
</svg>
```

{{EmbedLiveSample('Exemplo', 90, '100%')}}

## Atributos

### Atributos globais

- [Atributos centrais](/pt-BR/docs/Web/SVG/Reference/Attribute#core) »
- [Atributos de apresentação](/pt-BR/docs/Web/SVG/Reference/Attribute#presentation) »
- [Atributos Xlink](/pt-BR/docs/Web/SVG/Reference/Attribute#xlink) »
- {{ SVGAttr("class") }}
- {{ SVGAttr("style") }}
- {{ SVGAttr("externalResourcesRequired") }}

### Atributos específicos

- {{ SVGAttr("gradientUnits") }}
- {{ SVGAttr("gradientTransform") }}
- {{ SVGAttr("x1") }}
- {{ SVGAttr("y1") }}
- {{ SVGAttr("x2") }}
- {{ SVGAttr("y2") }}
- {{ SVGAttr("spreadMethod") }}
- {{ SVGAttr("xlink:href") }}

## Interface DOM

Este elemento implementa a interface [`SVGLinearGradientElement`](/pt-BR/docs/DOM/SVGLinearGradientElement).

## Compatibilidade com navegadores

{{Compat}}

## Veja também

- {{ SVGElement("radialGradient") }}
- {{ SVGElement("stop") }}
