---
title: "Élément HTML `<style>` : l'élément d'information de style"
short-title: <style>
slug: Web/HTML/Reference/Elements/style
l10n:
  sourceCommit: b58d84c261b9cfa66d46a070ba205c53e18ee3e0
---

L'élément [HTML](/fr/docs/Web/HTML) **`<style>`** contient des informations de mise en forme pour un document ou une partie d'un document. Il contient du CSS, qui est appliqué au contenu du document contenant l'élément `<style>`.

{{InteractiveExample("Démonstration HTML&nbsp;: &lt;style&gt;", "tabbed-standard")}}

```html interactive-example
<style>
  p {
    color: #26b72b;
  }
  code {
    font-weight: bold;
  }
</style>

<p>
  Ce texte est vert. Les styles en incise priment sur le CSS inclus de façon
  externe.
</p>

<p style="color: blue">
  L'attribut <code>style</code> peut toutefois le remplacer.
</p>
```

```css interactive-example
p {
  color: red;
}
```

## Attributs

Cet élément inclut les [attributs universels](/fr/docs/Web/HTML/Reference/Global_attributes).

- `blocking`
  - : Cet attribut indique explicitement que certaines opérations doivent être bloquées lors de la récupération des sous-ressources critiques et de l'application de la feuille de style au document. Les feuilles de style importées avec {{CSSxRef("@import")}} sont généralement considérées comme des sous-ressources critiques, tandis que {{CSSxRef("background-image")}} et les polices ne le sont pas. Les opérations à bloquer doivent être une liste, séparée par des espaces, de jetons de blocage listés ci-dessous. Actuellement, il n'y a qu'un seul jeton&nbsp;:
    - `render`&nbsp;: Le rendu du contenu à l'écran est bloqué.

    > [!NOTE]
    > Seuls les éléments `style` dans le `<head>` du document peuvent éventuellement bloquer le rendu. Par défaut, un élément `style` dans le `<head>` bloque le rendu lorsque le navigateur le découvre lors de l'analyse. Si un tel élément `style` est ajouté dynamiquement avec un script, vous devez également définir `blocking = "render"` pour qu'il bloque le rendu.

- `media`
  - : Cet attribut est [une requête média](/fr/docs/Web/CSS/Guides/Media_queries/Using) qui indique le média auquel la mise en forme doit s'appliquer. Cet attribut est optionnel, la valeur par défaut est `all`.
- `nonce`
  - : Un _nombre unique_ (<i lang="en">nonce</i> en anglais) cryptographique utilisé pour inscrire les styles en incise sur une liste blanche pour la règle [`style-src`](/fr/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/style-src) de la CSP (_Content Security Policy_). Le serveur doit générer un nombre unique chaque fois qu'il transmet une règle de sécurité. Ce nombre unique ne doit pas pouvoir être deviné, car sinon, il devient trivial d'outrepasser la règle de sécurité.
- `title`
  - : Cet attribut indique un ensemble [de feuilles de style alternatif](/fr/docs/Web/HTML/Reference/Attributes/rel/alternate_stylesheet).

### Attributs obsolètes

- `type` {{Deprecated_Inline}}
  - : Cet attribut définit le langage de la feuille de style sous la forme d'un type MIME (le jeu de caractères ne doit pas être indiqué). Cet attribut est optionnel, la valeur par défaut est `text/css`.

## Notes d'utilisation

L'élément `<style>` est généralement inclus dans l'élément {{HTMLElement("head")}} du document. Il peut également être utilisé dans le [contenu des modèles](/fr/docs/Web/API/HTMLTemplateElement/content) d'un élément {{HTMLElement("template")}}, qui peut inclure n'importe quel élément. Dans le {{HTMLElement("body")}}, il peut être utilisé comme premier enfant de son élément parent (voir [Utiliser `<style>` dans le corps](#utiliser_style_dans_le_corps)).

Si vous incluez plusieurs éléments `<style>` et `<link>` dans votre document, ils sont appliqués au DOM dans l'ordre dans lequel ils sont inclus dans le document — assurez-vous de les inclure dans le bon ordre, pour éviter des problèmes de cascade inattendus.

De la même manière que les éléments `<link>`, les éléments `<style>` peuvent inclure des attributs `media` qui contiennent des [requêtes média](/fr/docs/Web/CSS/Guides/Media_queries), ce qui vous permet d'appliquer sélectivement des feuilles de style internes à votre document selon des caractéristiques du média comme la largeur de la zone d'affichage (<i lang="en">viewport</i> en anglais).

### Utiliser `<style>` dans le corps

Un élément `<style>` peut être utilisé là où un contenu de flux est attendu, comme dans le {{HTMLElement("body")}}, tant qu'il est le premier enfant de son élément parent et que sa feuille de style ne s'applique qu'à cet élément parent et à ses descendants&nbsp;:

- Chaque règle de style doit être à l'intérieur d'une règle {{CSSxRef("@scope")}} sans sélecteur racine de portée, comme `@scope { ... }` ou `@scope to (.x) { ... }`. Une telle règle `@scope` est limitée à l'élément parent de l'élément `<style>`. Elle peut elle-même être imbriquée à l'intérieur de règles telles que {{CSSxRef("@media")}}, {{CSSxRef("@supports")}}, {{CSSxRef("@container")}}, {{CSSxRef("@starting-style")}}, ou {{CSSxRef("@layer")}}.
- Une règle `@scope` avec un sélecteur racine de portée, comme `@scope (.card) { ... }`, doit également être imbriquée à l'intérieur d'une règle `@scope` sans sélecteur racine de portée.
- La feuille de style ne doit pas contenir de règles {{CSSxRef("@import")}}.

Les navigateurs appliquent tout élément `<style>` dans le corps, mais un élément qui ne suit pas ces règles est un HTML invalide. Les règles garantissent qu'un élément `<style>` dans le corps ne peut pas restyler le contenu que le navigateur peut déjà avoir rendu, autre que son élément parent.

Les règles @ telles que {{CSSxRef("@font-face")}}, {{CSSxRef("@keyframes")}}, et {{CSSxRef("@property")}} définissent des noms pour l'ensemble du document. Pour éviter de restyler du contenu qui peut déjà avoir été rendu, n'utilisez ces noms que dans l'élément parent de l'élément `<style>`, et choisissez des noms qui ne sont pas utilisés ailleurs dans le document.

## Exemples

### Une feuille de style simple

```html
<!doctype html>
<html lang="fr-FR">
  <head>
    <meta charset="UTF-8" />
    <style>
      p {
        color: red;
      }
    </style>
  </head>
  <body>
    <p>Je suis un paragraphe de présentation.</p>
  </body>
</html>
```

#### Résultat

{{EmbedLiveSample("Une feuille de style simple", "100%", 100)}}

### Utiliser `<style>` à l'intérieur de `<template>`

Un élément `<style>` peut également être placé à l'intérieur d'un élément {{HTMLElement("template")}}. Les styles restent inactifs jusqu'à ce que le contenu du template soit instancié et inséré dans le document.

```html
<template id="modele-carte">
  <style>
    .carte {
      border: 1px solid #cccccc;
      padding: 1rem;
      border-radius: 0.5rem;
    }
  </style>

  <div class="carte">Contenu du modèle</div>
</template>
```

### Utiliser plusieurs éléments `<style>`

Dans cet exemple, on utilise deux éléments `<style>`, on peut voir comment les déclarations en conflit sont gérées — c'est le deuxième élément qui a la priorité si les [spécificités](/fr/docs/Learn_web_development/Core/Styling_basics/Handling_conflicts#spécificité) sont égales, car les feuilles sont appliquées dans l'ordre.

```html
<!doctype html>
<html lang="fr-FR">
  <head>
    <meta charset="UTF-8" />
    <style>
      p {
        color: white;
        background-color: blue;
        padding: 5px;
        border: 1px solid black;
      }
    </style>
    <style>
      p {
        color: blue;
        background-color: yellow;
      }
    </style>
  </head>
  <body>
    <p>Je suis un paragraphe de présentation.</p>
  </body>
</html>
```

#### Résultat

{{EmbedLiveSample("Utiliser plusieurs éléments `<style>`", "100%", 100)}}

### Utiliser une requête média

Dans cet exemple (basé sur le précédent), on ajoute un attribut `media` sur le deuxième élément `<style>` afin que les règles correspondantes ne soient appliquées que si la largeur de la zone d"affichage (_viewport_) est inférieure à 500 pixels.

```html
<!doctype html>
<html lang="fr-FR">
  <head>
    <meta charset="UTF-8" />
    <style>
      p {
        color: white;
        background-color: blue;
        padding: 5px;
        border: 1px solid black;
      }
    </style>
    <style media="all and (max-width: 500px)">
      p {
        color: blue;
        background-color: yellow;
      }
    </style>
  </head>
  <body>
    <p>Je suis un paragraphe de présentation.</p>
  </body>
</html>
```

#### Résultat

{{EmbedLiveSample("Utiliser une requête média", "100%", 100)}}

### Styles à portée limitée dans le corps

Dans cet exemple, un élément `<style>` est le premier enfant d'un élément {{HTMLElement("aside")}}. Ses règles sont à l'intérieur d'une règle `@scope` sans sélecteur racine de portée, elles ne s'appliquent donc qu'au `<aside>` et à ses descendants.

```html
<aside>
  <style>
    @scope {
      :scope {
        background-color: lightyellow;
        padding: 0 1rem;
      }
      p {
        font-weight: bold;
      }
    }
  </style>
  <p>Saviez-vous ? Les pieuvres ont trois cœurs.</p>
</aside>
<p>Ce paragraphe n'est pas mis en forme, car il est en dehors de l'aparté.</p>
```

Ajouter une règle telle que `p { margin: 0; }` en dehors de la règle `@scope` rend le HTML invalide, car elle n'est pas limitée au `<aside>`.

#### Résultat

{{EmbedLiveSample("Styles à portée limitée dans le corps", "100%", 150)}}

## Résumé technique

<table class="properties">
  <tbody>
    <tr>
      <th>
        <a href="/fr/docs/Web/HTML/Guides/Content_categories"
          >Catégories de contenu</a
        >
      </th>
      <td>
        <a href="/fr/docs/Web/HTML/Guides/Content_categories#contenu_de_méta-données"
          >contenu de métadonnées</a
        >,
        <a href="/fr/docs/Web/HTML/Guides/Content_categories#contenu_de_flux"
          >contenu de flux</a
        >.
      </td>
    </tr>
    <tr>
      <th>Contenu autorisé</th>
      <td>
        Du contenu textuel correspondant à l'attribut
        <code>type</code> (c'est-à-dire <code>text/css</code>).
      </td>
    </tr>
    <tr>
      <th>Omission de balises</th>
      <td>Les deux balises doivent être présentes.</td>
    </tr>
    <tr>
      <th>Parents autorisés</th>
      <td>
        Tout élément qui accepte du
        <a href="/fr/docs/Web/HTML/Guides/Content_categories#contenu_de_méta-données"
          >contenu de métadonnées</a
        >. Tout élément qui accepte du
        <a href="/fr/docs/Web/HTML/Guides/Content_categories#contenu_de_flux"
          >contenu de flux</a
        >, comme premier enfant.
      </td>
    </tr>
    <tr>
      <th scope="row">Rôle ARIA implicite</th>
      <td>
        <a href="https://w3c.github.io/html-aria/#dfn-no-corresponding-role"
          >Pas de rôle correspondant <sup>(angl.)</sup></a
        >
      </td>
    </tr>
    <tr>
      <th scope="row">Rôles ARIA autorisés</th>
      <td>Aucun <code>role</code> autorisé</td>
    </tr>
    <tr>
      <th>Interface DOM</th>
      <td>{{DOMxRef("HTMLStyleElement")}}</td>
    </tr>
  </tbody>
</table>

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- L'élément {{HTMLElement("link")}} qui permet d'utiliser des feuilles de style externes à un document.
- [Feuilles de style alternatives](/fr/docs/Web/HTML/Reference/Attributes/rel/alternate_stylesheet)
