---
title: "HTMLFontElement : propriété color"
short-title: color
slug: Web/API/HTMLFontElement/color
l10n:
  sourceCommit: ca6052779ddca9f6d99665f12c39aa2d85d85733
---

{{APIRef("HTML DOM")}}

La propriété obsolète **`color`** de l'interface {{DOMxRef("HTMLFontElement")}} est une chaîne de caractères qui reflète l'attribut HTML [`color`](/fr/docs/Web/HTML/Reference/Elements/font#color), contenant soit un nom de couleur, soit une couleur définie au format hexadécimal #RRVVBB.

Le format de la chaîne de caractères doit respecter l'une des micro-syntaxes HTML suivantes (voir {{CSSxRef("color_value", "&lt;color&gt;")}})&nbsp;:

| Micro-syntaxe            | Description                           | Exemples                  |
| ------------------------ | ------------------------------------- | ------------------------- |
| Nom de couleur valide    | _nameOfColor (insensible à la casse)_ | `Green`, `green`, `GREEN` |
| Chaîne hexadécimale      | _#RRVVBB_                             | `#008000`                 |
| RGB en valeurs décimales | _rgb(x x x) (x entre 0 et 255)_       | `rgb(0 128 0)`            |

## Valeur

Une chaîne de caractères.

Lorsqu'on lui assigne la valeur `null`, celle‑ci est convertie en chaîne de caractères vide (`""`), donc `elt.color = null` équivaut à `elt.color = ""`.

## Exemples

```js
// Supposons qu'il existe un élément <font id="f"> dans le HTML

const f = document.getElementById("f");
f.color = "green";
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- L'interface {{DOMxRef("HTMLFontElement")}} à laquelle elle appartient.
