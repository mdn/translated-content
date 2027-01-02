---
title: "Attribut HTML : `elementtiming`"
short-title: elementtiming
slug: Web/HTML/Reference/Attributes/elementtiming
l10n:
  sourceCommit: b50ed7ac1c2ca21b4b5cfb594474a17da3f2e6c2
---

L'attribut **`elementtiming`** sert à indiquer qu'un élément doit être suivi par des objets {{DOMxRef("PerformanceObserver")}} utilisant le type `"element"`. Pour plus de détails, voir l'interface {{DOMxRef("PerformanceElementTiming")}}.

Cet attribut peut être appliqué aux éléments HTML {{HTMLElement("img")}}, {{SVGElement("image")}} à l'intérieur d'un {{SVGElement("svg")}}, aux images d'affiche des éléments {{HTMLElement("video")}}, aux éléments ayant une image d'arrière-plan ({{CSSxRef("background-image")}}), et aux éléments contenant des nœuds de texte, comme un paragraphe ({{HTMLElement("p")}}).

Dans le DOM, cet attribut est reflété par la propriété {{DOMxRef("Element.elementTiming")}}.

## Notes d'utilisation

La valeur donnée pour `elementtiming` devient un identifiant pour l'élément observé.

```html
<img alt="alt" src="img.jpg" elementtiming="étiquette pour l'élément" />
```

De bons candidats pour les éléments que vous voulez observer sont&nbsp;:

- L'image principale d'un article.
- Le titre d'un article de blog.
- Les images dans un carrousel pour un site d'achat.
- L'image de l'affiche de la vidéo principale d'une page.

## Exemples

```html
<img
  alt="Alt pour l'image principale d'un article de blog"
  src="my-massive-image.jpg"
  elementtiming="Image principale" />

<p elementtiming="important-text">Quelques informations importantes.</p>
```

## Voir aussi

- L'interface API {{DOMxRef("PerformanceElementTiming")}}
- La propriété API {{DOMxRef("Element.elementTiming")}}
