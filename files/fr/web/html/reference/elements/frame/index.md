---
title: "Élément HTML `<frame>` : l'élément de cadre"
short-title: <frame>
slug: Web/HTML/Reference/Elements/frame
l10n:
  sourceCommit: ca6052779ddca9f6d99665f12c39aa2d85d85733
---

L'élément [HTML](/fr/docs/Web/HTML) **`<frame>`** définit une zone particulière dans laquelle un autre document HTML est affiché. Une `<frame>` (un «&nbsp;cadre&nbsp;» en français) doit être utilisée dans un élément {{HTMLElement("frameset")}}.

Utiliser l'élément `<frame>` est déconseillé en raison de certains inconvénients tels que des problèmes de performance et un manque d'accessibilité pour les personnes utilisant des lecteurs d'écran. Utilisez plutôt l'élément {{HTMLElement("iframe")}}.

## Attributs

Cet élément inclut les [attributs universels](/fr/docs/Web/HTML/Reference/Global_attributes).

- `src` {{Deprecated_Inline}} {{Non-standard_Inline}}
  - : Cet attribut indique le document qui doit être affiché dans le cadre.
- `name` {{Deprecated_Inline}} {{Non-standard_Inline}}
  - : Cet attribut sert à nommer les cadres. Sans nommage, tous les liens sont ouverts dans le cadre où ils se trouvent. Voir [`target`](/fr/docs/Web/HTML/Reference/Elements/a#target) pour plus d'informations.
- `noresize` {{Deprecated_Inline}} {{Non-standard_Inline}}
  - : Cet attribut empêche aux utilisateur·ice·s de redimensionner les cadres.
- `scrolling` {{Deprecated_Inline}} {{Non-standard_Inline}}
  - : Cet attribut définit l'existence des barres de défilement. Si cet attribut n'est pas utilisé, le navigateur mettre une barre de défilement si nécessaire. Il y a deux options&nbsp;: `"yes"` pour afficher les barres de défilement même quand ce n'est pas nécessaire, et `"no"` pour ne pas afficher les barres de défilement même quand c'est nécessaire.
- `marginheight` {{Deprecated_Inline}} {{Non-standard_Inline}}
  - : Cet attribut définit la hauteur des marges entre les cadres.
- `marginwidth` {{Deprecated_Inline}} {{Non-standard_Inline}}
  - : Cet attribut définit la largeur des marges entre les cadres.
- `frameborder` {{Deprecated_Inline}} {{Non-standard_Inline}}
  - : Cet attribut permet de mettre des bordures à le cadre.

## Exemple

### Un document frameset

Un document frameset possède un élément {{HTMLElement("frameset")}} au lieu d'un élément {{HTMLElement("body")}}. Les éléments `<frame>` sont placés à l'intérieur du `<frameset>`.

```html
<!doctype html>
<html lang="fr">
  <head>
    <!-- Métadonnées du document -->
  </head>
  <frameset cols="400, 500">
    <frame
      src="https://developer.mozilla.org/fr/docs/Web/HTML/Reference/Elements/iframe" />
    <frame
      src="https://developer.mozilla.org/fr/docs/Web/HTML/Reference/Elements/frame" />
  </frameset>
</html>
```

Si vous souhaitez intégrer une autre page HTML dans le {{HTMLElement("body")}} d'un document, utilisez un élément {{HTMLElement("iframe")}}.

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- L'élément {{HTMLElement("frameset")}}
- L'élément {{HTMLElement("iframe")}}
