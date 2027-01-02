---
title: "Élément HTML `<geolocation>` : l'élément de géolocalisation"
short-title: <geolocation>
slug: Web/HTML/Reference/Elements/geolocation
l10n:
  sourceCommit: bc2f6d4665ee18bf7d2b6eba69b29a92f7245894
---

{{SeeCompatTable}}

L'élément [HTML](/fr/docs/Web/HTML) **`<geolocation>`** crée un contrôle interactif permettant à l'utilisateur·ice de partager ses données de localisation avec la page.

Il fournit&nbsp;:

- Une interface utilisateur intuitive définie par le navigateur.
- Un processus pour gérer les autorisations nécessaires à la fonctionnalité `geolocation`.
- Des fonctionnalités d'API pour accéder aux données de localisation et réagir à la réception des données de localisation et aux changements d'autorisation.

## Attributs

Cet élément inclut les [attributs universels](/fr/docs/Web/HTML/Reference/Global_attributes).

- `autolocate` {{Experimental_Inline}}
  - : Un attribut booléen qui, lorsqu'il est défini sur `true`, définit que le navigateur doit immédiatement récupérer les données de localisation lorsque l'élément `<geolocation>` est rendu, à condition que l'autorisation ait été accordée précédemment. Si défini sur `false`, les données de localisation ne sont pas récupérées tant que l'utilisateur·ice n'active pas le contrôle. Valeur par défaut `false`.

    Si l'autorisation n'a pas été accordée précédemment, cet attribut n'a aucun effet.

- `watch` {{Experimental_Inline}}
  - : Un attribut booléen qui, lorsqu'il est défini sur `true`, définit que le navigateur doit récupérer les données de localisation chaque fois que la position de l'appareil de l'utilisateur·ice change. Si défini sur `false`, les données de localisation ne sont récupérées qu'une seule fois. Valeur par défaut `false`.

## Description

Le élément `<geolocation>` fournit un contrôle déclaratif défini par le navigateur pour partager les données de localisation. Dans Chrome, par exemple, le bouton affiche une icône «&nbsp;épingle de carte&nbsp;» et un texte intuitif («&nbsp;Use location&nbsp;» dans le contenu en anglais). Il s'agit d'un [élément de permission](/fr/docs/Web/HTML/Guides/Permission_elements).

Il permet également une gestion intuitive des autorisations de l'utilisateur·ice.
Par exemple, dans Chrome, si l'utilisateur·ice a précédemment refusé l'autorisation d'accéder aux données de localisation, ou a fermé la boîte de dialogue d'autorisation sans faire de choix, il·elle peut appuyer de nouveau sur le bouton pour mettre à jour son choix.
Dans les cas où l'utilisateur·ice a précédemment refusé l'autorisation, les dialogues ultérieurs l'informent qu'il·elle n'a pas autorisé le partage des données de localisation, et lui demandent s'il·elle souhaite continuer à refuser ou à autoriser.

L'interface API DOM de l'élément, {{DOMxRef("HTMLGeolocationElement")}}, fournit des fonctionnalités pour accéder aux données de position retournées, au statut d'autorisation actuel et aux erreurs si la récupération des données a échoué, réduisant la quantité de logique JavaScript à écrire. Elle propose également des évènements permettant d'exécuter du code en réponse à la réception de données de localisation, aux changements du statut d'autorisation et aux interactions de l'utilisateur·ice avec la boîte de dialogue d'autorisation.

> [!NOTE]
> Pour des raisons de performance, un maximum de trois éléments `<geolocation>` est autorisé sur une même page. Si ce quota est dépassé, toutes les instances `<geolocation>` ont leur fonctionnalité désactivée.

Voir notre guide sur les [éléments de permission](/fr/docs/Web/HTML/Guides/Permission_elements) pour plus d'informations sur les fonctionnalités que `<geolocation>` partage avec les autres éléments de permission, telles que la définition de la langue du bouton, l'inclusion de contenu de repli, la validation et le mécanisme de blocage, les restrictions de style et les fonctionnalités d'accessibilité.

### Relation avec l'API de géolocalisation

[L'API Geolocation](/fr/docs/Web/API/Geolocation_API) propose une alternative plus ancienne pour la gestion des données de localisation. Cette API présente certaines limites que l'élément `<geolocation>` vise à résoudre, notamment le fait que l'interface utilisateur et la logique sous-jacente pour demander les données doivent être implémentées depuis zéro à chaque fois, et que la gestion des autorisations peut être peu intuitive.

L'élément `<geolocation>` utilise en arrière-plan des fonctionnalités de l'API de géolocalisation. Par défaut, le navigateur demande les données de localisation une fois, comme si la méthode {{DOMxRef("Geolocation.getCurrentPosition()")}} est appelée. Cependant, si l'attribut `watch` est défini sur `true`, le navigateur met à jour les données chaque fois que la position de l'appareil change, comme si {{DOMxRef("Geolocation.watchPosition()")}} est appelée.

Si les données sont récupérées avec succès, elles sont disponibles dans la propriété {{DOMxRef("HTMLGeolocationElement.position")}}, qui contient un objet {{DOMxRef("GeolocationPosition")}}. Si la récupération échoue, les informations d'erreur sont disponibles dans la propriété {{DOMxRef("HTMLGeolocationElement.error")}}, qui contient un objet {{DOMxRef("GeolocationPositionError")}}.

## Exemples

### Exemple simple d'utilisation

Cet exemple utilise l'élément `<geolocation>` pour récupérer votre position actuelle, qui est affichée sous le bouton dans un élément {{HTMLElement("p")}}. L'exemple utilise également un bouton `<button>` classique comme solution de repli pour récupérer les données de localisation dans les navigateurs qui ne prennent pas en charge `<geolocation>`.

#### HTML

Nous incluons un élément `<geolocation>` avec un bouton `<button>` de repli imbriqué à l'intérieur, qui est affiché dans les navigateurs ne prenant pas en charge `<geolocation>`. Nous incluons également un élément `<p>` pour afficher les données de localisation et les erreurs.

```html
<geolocation>
  <button id="fallback">Utiliser la localisation</button>
</geolocation>
<p id="output"></p>
```

#### JavaScript

Dans notre script, nous commençons par récupérer une référence à l'élément `<p>` de sortie. Nous détectons ensuite si l'élément `<geolocation>` est pris en charge en testant `typeof HTMLGeolocationElement === "function"`&nbsp;:

- Si l'élément est pris en charge, nous récupérons d'abord une référence à l'élément `<geolocation>` puis nous ajoutons un écouteur d'évènement {{DOMxRef("HTMLGeolocationElement.location_event", "location")}}.
  Lorsque le bouton est pressé et que les données sont récupérées, l'écouteur affiche les coordonnées (latitude, longitude) dans l'élément `<p>` de sortie (récupérées avec la propriété {{DOMxRef("HTMLGeolocationElement.position", "position")}}), ou un message d'erreur si la récupération des données a échoué (récupéré avec la propriété {{DOMxRef("HTMLGeolocationElement.error", "error")}}).
- Si l'élément n'est pas pris en charge, nous récupérons une référence au bouton `<button>` de repli et nous récupérons et affichons les mêmes données, sauf que cette fois nous utilisons un écouteur d'évènement `click` sur le bouton, et un appel à {{DOMxRef("Geolocation.getCurrentPosition()")}} pour récupérer les données.

```js
const outputElem = document.querySelector("#output");

if (typeof HTMLGeolocationElement === "function") {
  const geo = document.querySelector("geolocation");
  geo.addEventListener("location", () => {
    if (geo.position) {
      outputElem.textContent += `(${geo.position.coords.latitude},${geo.position.coords.longitude}), `;
    } else if (geo.error) {
      outputElem.textContent += `${geo.error.message}, `;
    }
  });
} else {
  const fallback = document.querySelector("#fallback");
  fallback.addEventListener("click", () => {
    navigator.geolocation.getCurrentPosition(
      (position) => {
        outputElem.textContent += `(${position.coords.latitude}, ${position.coords.longitude}), `;
      },
      (error) => {
        outputElem.textContent += `${error.message}, `;
      },
    );
  });
}
```

#### Résultat

Voir ce code [en fonctionnement <sup>(angl.)</sup>](https://mdn.github.io/dom-examples/geolocation-element/basic-example/) ([code source <sup>(angl.)</sup>](https://github.com/mdn/dom-examples/tree/main/geolocation-element/basic-example)). Vous pouvez aussi trouver une version de cet exemple qui inclut l'attribut `watch` sur l'élément `<geolocation>` et qui récupère donc les données de localisation à chaque changement de position de l'appareil de l'utilisateur·ice (voir [en fonctionnement <sup>(angl.)</sup>](https://mdn.github.io/dom-examples/geolocation-element/basic-watch-example/), et le [code source <sup>(angl.)</sup>](https://github.com/mdn/dom-examples/tree/main/geolocation-element/basic-watch-example)).

Essayez d'afficher les démonstrations dans un navigateur pris en charge et dans un navigateur non pris en charge si possible, et notez la différence dans le flux du dialogue d'autorisation lorsque vous choisissez d'autoriser ou de refuser la permission d'utiliser `geolocation`.

Pour un guide détaillé d'un exemple plus complet qui utilise les données de localisation pour créer une carte de votre zone locale, consultez la page de référence {{DOMxRef("HTMLGeolocationElement")}}.

## Résumé technique

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">
        <a href="/fr/docs/Web/HTML/Guides/Content_categories"
          >Catégories de contenu</a
        >
      </th>
      <td>
        <a href="/fr/docs/Web/HTML/Guides/Content_categories#contenu_de_flux"
          >Contenu de flux</a
        >,
        <a href="/fr/docs/Web/HTML/Guides/Content_categories#contenu_phrasé"
          >Contenu phrasé</a
        >, contenu interactif, contenu tangible.
      </td>
    </tr>
    <tr>
      <th scope="row">Contenu autorisé</th>
      <td>Tout contenu de repli transparent approprié.</td>
    </tr>
    <tr>
      <th scope="row">Omission de balises</th>
      <td>Aucune, les balises d'ouverture et de fermeture sont obligatoires.</td>
    </tr>
    <tr>
      <th scope="row">Parents autorisés</th>
      <td>Tout élément qui accepte du contenu phrasé.</td>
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
      <td>
        <a href="/fr/docs/Web/Accessibility/ARIA/Reference/Roles/button_role"><code>button</code></a>
      </td>
    </tr>
    <tr>
      <th scope="row">Interface DOM</th>
      <td>{{DOMxRef("HTMLGeolocationElement")}}</td>
    </tr>
  </tbody>
</table>

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- L'interface API {{DOMxRef("HTMLGeolocationElement")}}
- La [politique de permissions](/fr/docs/Web/HTTP/Guides/Permissions_Policy) {{HTTPHeader("Permissions-Policy/geolocation", "geolocation")}}
- [L'API Geolocation](/fr/docs/Web/API/Geolocation_API)
- [L'API Permissions](/fr/docs/Web/API/Permissions_API)
- [Présentation de l'élément HTML `<geolocation>` <sup>(angl.)</sup>](https://developer.chrome.com/blog/geolocation-html-element) sur developer.chrome.com (2026)
