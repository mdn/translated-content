---
title: Firefox 162 note de version pour les développeurs
short-title: Firefox 162
slug: Mozilla/Firefox/Releases/162
l10n:
  sourceCommit: ceea3c00342c29bffcbf6e57a966715db85138c3
---

Cet article présente les informations concernant les changements de Firefox 162 qui concernent les développeur·euse·s.
Firefox 162 est sorti le [8 décembre 2026 <sup>(angl.)</sup>](https://whattrainisitnow.com/release/?version=162).

## Changements pour les développeur·euse·s web

### Accessibilité

- Les rôles ARIA [`sectionheader`](/fr/docs/Web/Accessibility/ARIA/Reference/Roles/sectionheader_role) et [`sectionfooter`](/fr/docs/Web/Accessibility/ARIA/Reference/Roles/sectionfooter_role) sont désormais pris en charge. Ils identifient l'en-tête et le pied de page d'une section, distincts des rôles de repère au niveau de la page [`banner`](/fr/docs/Web/Accessibility/ARIA/Reference/Roles/banner_role) et [`contentinfo`](/fr/docs/Web/Accessibility/ARIA/Reference/Roles/contentinfo_role). Un élément {{HTMLElement("header")}} ou {{HTMLElement("footer")}} imbriqué dans un élément `<article>`, `<aside>`, `<main>`, `<nav>` ou `<section>` a désormais le rôle `sectionheader` ou `sectionfooter`, au lieu de `generic`. ([bogue Firefox 1893684 <sup>(angl.)</sup>](https://bugzil.la/1893684)).

### HTML

- Les attributs universels [`headingoffset`](/fr/docs/Web/HTML/Reference/Global_attributes/headingoffset) et [`headingreset`](/fr/docs/Web/HTML/Reference/Global_attributes/headingreset) sont désormais pris en charge, ainsi que les propriétés correspondantes {{DOMxRef("HTMLElement.headingOffset")}} et {{DOMxRef("HTMLElement.headingReset")}}. L'attribut `headingoffset` augmente le niveau de titre calculé des titres à l'intérieur d'un élément. Par exemple, si une carte réutilisable utilise un `<h1>` pour son titre, mettre la carte à l'intérieur de `<section headingoffset="1">` fait du titre un titre de niveau 2, sans modifier le balisage de la carte. L'attribut `headingreset` empêche les décalages des éléments ancêtres de s'appliquer aux titres à l'intérieur de l'élément sur lequel il est défini. ([bogue Firefox 2044348 <sup>(angl.)</sup>](https://bugzil.la/2044348))
- L'attribut `blocking="render"` des éléments {{HTMLElement("link",,"blocking")}}, {{HTMLElement("script",,"blocking")}} et {{HTMLElement("style",,"blocking")}} est désormais pris en charge.
  Cela vous permet de {{Glossary("Render blocking", "bloquer le rendu")}} de la page jusqu'à ce que la feuille de style marquée soit chargée ou que le script ait été exécuté, afin que la page n'apparaisse pas d'abord sans mise en forme ou incomplète.
  Vous pouvez également utiliser [`<link rel="expect">`](/fr/docs/Web/HTML/Reference/Attributes/rel#expect) avec `blocking="render"` pour bloquer le rendu jusqu'à ce qu'un élément particulier du document ait été analysé.
  ([bogue Firefox 2088945 <sup>(angl.)</sup>](https://bugzil.la/2088945)).
- Un document peut maintenant contenir plus d'un élément [`<script type="importmap">`](/fr/docs/Web/HTML/Reference/Elements/script/type/importmap). Firefox [fusionne plusieurs tableaux associatifs d'importation](/fr/docs/Web/HTML/Reference/Elements/script/type/importmap#fusion_de_plusieurs_tableaux_associatifs_dimport) en une seule carte au fur et à mesure de leur enregistrement. Par conséquent, vous n'avez plus besoin de déclarer toutes les correspondances de modules à l'avance dans une seule carte d'importation. ([bogue Firefox 2093267 <sup>(angl.)</sup>](https://bugzil.la/2093267)).

### CSS

- L'API [de modèle d'objet typé CSS (CSS Typed OM)](/fr/docs/Web/API/CSS_Typed_OM_API) est désormais activée par défaut sur tous les canaux. Elle expose les valeurs des propriétés CSS sous forme d'objets JavaScript typés, accessibles avec {{DOMxRef("HTMLElement.attributeStyleMap")}} et {{DOMxRef("Element.computedStyleMap()")}}, et fournit des [fonctions de fabrique numériques CSS](/fr/docs/Web/API/CSS/factory_functions_static) telles que `CSS.px()` et `CSS.em()`. ([bogue Firefox 2089681 <sup>(angl.)</sup>](https://bugzil.la/2089681))
- La valeur `border-area` pour la propriété {{CSSxRef("background-clip")}} est désormais prise en charge. Elle découpe l'arrière-plan à la zone à l'intérieur de la bordure de l'élément, y compris sous les zones de bordure transparentes. ([bogue Firefox 2093287 <sup>(angl.)</sup>](https://bugzil.la/2093287))
- Les pseudo-classes {{CSSxRef(":heading")}} et {{CSSxRef(":heading_function", ":heading()")}} sont désormais prises en charge. `:heading` correspond à tous les éléments de titre (`<h1>` à `<h6>`), et `:heading()` correspond aux éléments de titre dont le niveau figure dans une liste d'entiers séparés par des virgules, telle que `:heading(2, 3)`. `:heading()` utilise le niveau de titre calculé, il prend donc en compte les attributs [`headingoffset`](/fr/docs/Web/HTML/Reference/Global_attributes/headingoffset) et [`headingreset`](/fr/docs/Web/HTML/Reference/Global_attributes/headingreset). ([bogue Firefox 2044348 <sup>(angl.)</sup>](https://bugzil.la/2044348))

### JavaScript

- Les [assertions de limite de tampon `\A`, `\z` et `\Z`](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Buffer_boundary_assertion) sont désormais prises en charge dans les expressions rationnelles avec le indicateur `u` ou `v`. `\A` correspond au début de l'ensemble de la chaîne de caractères et `\z` correspond à sa fin, même lorsque le indicateur [`m`](/fr/docs/Web/JavaScript/Reference/Global_Objects/RegExp/multiline) fait correspondre `^` et `$` aux limites de ligne. `\Z` correspond à la fin de la chaîne de caractères comme `\z`, et correspond également avant un saut de ligne à la fin de la chaîne de caractères. ([bogue Firefox 2059792 <sup>(angl.)</sup>](https://bugzil.la/2059792)).

### HTTP

- Les corps de requête peuvent désormais être transmis en continu, ce qui permet aux applications web d'envoyer des données de manière incrémentielle en utilisant un {{DOMxRef("ReadableStream")}} (sans mettre en mémoire tampon l'intégralité du corps au préalable). Le `ReadableStream` peut être passé comme [`body`](/fr/docs/Web/API/RequestInit#body) d'un appel {{DOMxRef("Window.fetch()", "fetch()")}} ou d'un {{DOMxRef("Request")}}, avec l'option [`duplex`](/fr/docs/Web/API/RequestInit#duplex) définie sur `"half"`. Les téléchargements en continu nécessitent une connexion HTTP/2 ou HTTP/3. Les propriétés {{DOMxRef("Request.body")}} et {{DOMxRef("Request.duplex")}} sont également désormais prises en charge. ([bogue Firefox 2089458 <sup>(angl.)</sup>](https://bugzil.la/2089458))

### APIs

- Les alias de format de clé [`raw-secret`](/fr/docs/Web/API/SubtleCrypto/importKey#raw_secret) et [`raw-public`](/fr/docs/Web/API/SubtleCrypto/importKey#raw_public) sont désormais pris en charge dans [l'API Web Crypto](/fr/docs/Web/API/Web_Crypto_API). Ils peuvent être utilisés comme argument `format` de {{DOMxRef("SubtleCrypto.importKey()")}}, {{DOMxRef("SubtleCrypto.exportKey()")}}, {{DOMxRef("SubtleCrypto.wrapKey()")}}, et {{DOMxRef("SubtleCrypto.unwrapKey()")}}. ([bogue Firefox 2086697 <sup>(angl.)</sup>](https://bugzil.la/2086697)).

#### DOM

- [Les transitions de vue inter-documents](/fr/docs/Web/API/View_Transition_API/Using#basic_mpa_view_transition) sont désormais prises en charge, en utilisant la règle @-view-transition.
  Elles animent le changement entre deux pages de même origine lorsque l'utilisateur·ice navigue de l'une à l'autre dans une application multi-page.
  Le descripteur `types` de la règle @-view-transition peut définir [les types de transition de vue](/fr/docs/Web/API/View_Transition_API/Using_types#utiliser_les_types_avec_les_transitions_de_vue_inter-documents_avec_la_transition_de_vue), ce qui permet d'appliquer différentes animations à différents types de navigation.
  La transition peut être personnalisée avec JavaScript en utilisant les évènements {{DOMxRef("Window.pageswap_event", "pageswap")}} et {{DOMxRef("Window.pagereveal_event", "pagereveal")}}, et la règle @-view-transition peut être inspectée à l'aide de l'interface {{DOMxRef("CSSViewTransitionRule")}}.
  ([bogue Firefox 2088945 <sup>(angl.)</sup>](https://bugzil.la/2088945)).
- La fonctionnalité Declarative Web Push est désormais prise en charge dans le cadre de [l'API Push](/fr/docs/Web/API/Push_API). Les messages push envoyés au format déclaratif sont affichés directement sous forme de notifications, sans faire intervenir de service worker. L'URL {{DOMxRef("Notification.navigate", "navigate")}} de la notification est ouverte lorsque l'utilisateur·ice clique dessus. Les abonnements push peuvent désormais également être gérés sans enregistrement de service worker, avec l'objet {{DOMxRef("PushManager")}} retourné par `window.pushManager`. ([bogue Firefox 1935325 <sup>(angl.)</sup>](https://bugzil.la/1935325))
- Les boutons 4 et 5 de la souris (typiquement les boutons _Précédent_ et _Suivant_ du navigateur, si présents) déclenchent désormais les évènements {{DOMxRef("Element/mousedown_event", "mousedown")}}, {{DOMxRef("Element/mouseup_event", "mouseup")}}, et {{DOMxRef("Element/auxclick_event", "auxclick")}} sur le bureau, avec la propriété {{DOMxRef("MouseEvent.button")}} définie sur `3` et `4`, respectivement. Appeler {{DOMxRef("Event.preventDefault()", "preventDefault()")}} sur l'évènement `mouseup` (mais pas `auxclick`) empêche la navigation arrière ou avant, vous permettant ainsi d'utiliser les boutons pour vos propres actions. ([bogue Firefox 2073171 <sup>(angl.)</sup>](https://bugzil.la/2073171), [bogue Firefox 2094975 <sup>(angl.)</sup>](https://bugzil.la/2094975))

#### Média, WebRTC et Web Audio

- Les propriétés {{DOMxRef("RTCAudioSourceStats.audioLevel", "audioLevel")}}, {{DOMxRef("RTCAudioSourceStats.totalAudioEnergy", "totalAudioEnergy")}} et {{DOMxRef("RTCAudioSourceStats.totalSamplesDuration", "totalSamplesDuration")}} de {{DOMxRef("RTCAudioSourceStats")}} sont désormais prises en charge. Elles indiquent le volume et la durée de l'audio capturé depuis une piste locale et envoyé au moyen de {{DOMxRef("RTCPeerConnection")}}, afin que vous puissiez, par exemple, afficher un indicateur de niveau du microphone ou vérifier que l'audio est effectivement transmis. Vous les trouvez dans les statistiques `media-source` que {{DOMxRef("RTCPeerConnection.getStats()")}} retourne pour les pistes audio. ([bogue Firefox 1728364 <sup>(angl.)</sup>](https://bugzil.la/1728364))
- Les flux audio MP3 sont désormais pris en charge dans [les extensions de source média (MSE)](/fr/docs/Web/API/Media_Source_Extensions_API). Vous pouvez ajouter des données MP3 à {{DOMxRef("SourceBuffer")}} pour les utiliser avec {{DOMxRef("MediaSource")}}. ([bogue Firefox 1169485 <sup>(angl.)</sup>](https://bugzil.la/1169485))
- L'option `iceCandidatePoolSize` de {{DOMxRef("RTCPeerConnection.RTCPeerConnection", "RTCPeerConnection()")}} et de {{DOMxRef("RTCPeerConnection.setConfiguration()")}} est désormais prise en charge. Elle permet de recueillir les candidats ICE à l'avance, avant l'appel à {{DOMxRef("RTCPeerConnection.setLocalDescription()")}}, afin que la connexion puisse être établie plus rapidement. ([bogue Firefox 1529398 <sup>(angl.)</sup>](https://bugzil.la/1529398))

#### Suppressions

- Les propriétés non standard {{DOMxRef("Gamepad.hand", "hand")}}, {{DOMxRef("Gamepad.hapticActuators", "hapticActuators")}} et {{DOMxRef("Gamepad.pose", "pose")}} de l'interface {{DOMxRef("Gamepad")}} sont désormais obsolètes, et leur utilisation affiche un avertissement dans la console. Ces propriétés ne sont prises en charge que dans Firefox et devraient être supprimées dans une future version. ([bogue Firefox 2089662 <sup>(angl.)</sup>](https://bugzil.la/2089662) et [bogue Firefox 2091012 <sup>(angl.)</sup>](https://bugzil.la/2091012))

### Conformité WebDriver (WebDriver BiDi, Marionette)

#### WebDriver BiDi

- La correspondance des capacités pour la commande `session.new` est désormais implémentée. Firefox vérifie les capacités `browserName`, `browserVersion` et `platformName` par rapport au navigateur en cours d'exécution, puis retourne une erreur `session not created` en cas de non-correspondance. ([bogue Firefox 1836288 <sup>(angl.)</sup>](https://bugzil.la/1836288)).

#### Marionette

- Correction des préférences `marionette.navigate-after-click.enabled` et `marionette.navigate-after-click.timeout`, qui n'avaient auparavant aucun effet. Vous pouvez désormais les utiliser pour désactiver l'attente d'une éventuelle navigation après un clic sur un élément, ou pour modifier sa durée. ([bogue Firefox 2086148 <sup>(angl.)</sup>](https://bugzil.la/2086148)).

## Changements pour les développeur·euse·s d'extensions

- {{WebExtAPIRef("omnibox.setDefaultSuggestion")}} retourne désormais une promesse ({{JSxRef("Promise")}}). Auparavant, la méthode retournait `undefined`. Cette modification assure la compatibilité avec Chrome. ([bogue Firefox 2090052 <sup>(angl.)</sup>](https://bugzil.la/2090052))

## Fonctionnalités web expérimentales

Ces fonctionnalités sont disponibles dans Firefox 162 mais sont désactivées par défaut.
Pour les tester, recherchez la préférence appropriée dans la page `about:config` et définissez-la sur `true`.
Vous pouvez en trouver d'autres sur la page [Fonctionnalités expérimentales](/fr/docs/Mozilla/Firefox/Experimental_features).

- **La fonction CSS `ident()`** (`layout.css.ident-function.enabled`)&nbsp;: La fonction CSS `ident()` accepte un argument de type chaîne de caractères et le retourne en tant qu'identifiant CSS, permettant la construction dynamique d'identifiants en CSS. ([bogue Firefox 2088337 <sup>(angl.)</sup>](https://bugzil.la/2088337))
- **La fonction CSS `inherit()`** (`layout.css.inherit-function.enabled`)&nbsp;: La fonction CSS `inherit()` prend la valeur héritée d'une propriété CSS et permet des modifications optionnelles, rendant possible la dérivation de valeurs calculées à partir de la valeur héritée. ([bogue Firefox 2091710 <sup>(angl.)</sup>](https://bugzil.la/2091710))
- **La fonction CSS `random-item()`** (`layout.css.random-item.enabled`)&nbsp;: La fonction CSS {{CSSxRef("random-item")}} sélectionne une valeur au hasard dans une liste de valeurs, et l'utilise dans une valeur de propriété. ([bogue Firefox 2092915 <sup>(angl.)</sup>](https://bugzil.la/2092915))
- **Blocage des cookies pour les URL `file:`** (Nightly uniquement)&nbsp;: Une nouvelle préférence bloque les cookies pour les URL `file:`, empêchant les fichiers HTML locaux de définir ou de lire des cookies. ([bogue Firefox 2094146 <sup>(angl.)</sup>](https://bugzil.la/2094146))
- **Promesses de chargement de document** (`dom.document.load_promises.enabled`)&nbsp;: Les propriétés `document.parsed`, `document.contentLoaded` et `document.loaded` sont désormais prises en charge. Chacune retourne une promesse ({{JSxRef("Promise")}}) qui se résout lorsque le document a fini d'être analysé, lorsque `DOMContentLoaded` est déclenché, ou lorsque le document et ses sous-ressources ont fini de se charger, respectivement. ([bogue Firefox 2091511 <sup>(angl.)</sup>](https://bugzil.la/2091511)).
