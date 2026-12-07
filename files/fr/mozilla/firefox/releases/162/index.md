---
title: Firefox 162 note de version pour les développeurs
short-title: Firefox 162
slug: Mozilla/Firefox/Releases/162
l10n:
  sourceCommit: 086dcd5dbb2fc733a1afc1f1b0f76d931a5f655f
---

Cet article présente les informations concernant les changements de Firefox 162 qui concernent les développeur·euse·s.
Firefox 162 est sorti le [8 décembre 2026 <sup>(angl.)</sup>](https://whattrainisitnow.com/release/?version=162).

## Changements pour les développeur·euse·s web

### HTML

- Les rôles ARIA `sectionheader` et `sectionfooter` sont désormais pris en charge. Ils identifient l'en-tête et le pied de page d'une section, distincts des rôles de repère au niveau de la page [`banner`](/fr/docs/Web/Accessibility/ARIA/Reference/Roles/banner_role) et [`contentinfo`](/fr/docs/Web/Accessibility/ARIA/Reference/Roles/contentinfo_role). ([bogue Firefox 1893684 <sup>(angl.)</sup>](https://bugzil.la/1893684))
- L'attribut [`headingoffset`](/fr/docs/Web/HTML/Reference/Global_attributes/headingoffset) est désormais activé par défaut, ce qui vous permet de décaler le niveau de titre calculé des titres dans un sous-arbre d'un montant défini. ([bogue Firefox 2044348 <sup>(angl.)</sup>](https://bugzil.la/2044348))

### CSS

- L'API [CSS Typed Object Model (CSS Typed OM)](/fr/docs/Web/API/CSS_Typed_OM_API) est désormais activée par défaut sur tous les canaux. Elle expose les valeurs des propriétés CSS sous forme d'objets JavaScript typés, accessibles avec {{DOMxRef("HTMLElement.attributeStyleMap")}} et {{DOMxRef("Element.computedStyleMap()")}}, et fournit des [fonctions de fabrique numériques CSS](/fr/docs/Web/API/CSS/factory_functions_static) telles que `CSS.px()` et `CSS.em()`. ([bogue Firefox 2089681 <sup>(angl.)</sup>](https://bugzil.la/2089681))
- La valeur `border-area` pour la propriété {{CSSxRef("background-clip")}} est désormais prise en charge. Elle découpe l'arrière-plan dans la zone à l'intérieur de la bordure de l'élément, y compris sous les zones de bordure transparentes. ([bogue Firefox 2093287 <sup>(angl.)</sup>](https://bugzil.la/2093287))

### JavaScript

- Les assertions de limite de tampon des expressions rationnelles (`\A` et `\z`) sont désormais prises en charge. `\A` correspond uniquement au début de la chaîne de caractères d'entrée et `\z` uniquement à la fin, quel que soit le drapeau `m` (multi-ligne) — contrairement à `^` et `$`, qui sont affectés par `m`. ([bogue Firefox 2059792 <sup>(angl.)</sup>](https://bugzil.la/2059792))
- Plusieurs éléments [`<script type="importmap">`](/fr/docs/Web/HTML/Reference/Elements/script/type/importmap) sont désormais pris en charge par défaut sur tous les canaux. Les cartes d'importation sont fusionnées dans l'ordre du document, les entrées ultérieures remplaçant les entrées précédentes pour le même spécificateur. ([bogue Firefox 2093267 <sup>(angl.)</sup>](https://bugzil.la/2093267))

### HTTP

- Les corps de requête en diffusion sont désormais pris en charge par défaut sur tous les canaux. Vous pouvez passer un {{DOMxRef("ReadableStream")}} comme `body` d'une {{DOMxRef("Request")}}, ce qui permet un téléchargement incrémentiel sans mettre en mémoire tampon l'intégralité de la charge utile au préalable. ([bogue Firefox 2089458 <sup>(angl.)</sup>](https://bugzil.la/2089458))

### APIs

#### DOM

- Les propriétés `document.parsed`, `document.contentLoaded` et `document.loaded` sont désormais prises en charge. Chacune retourne une promesse ({{JSxRef("Promise")}}) qui se résout lorsque le document a fini d'être analysé, lorsque `DOMContentLoaded` a été déclenché ou lorsque `load` a été déclenché, respectivement. ([bogue Firefox 2091511 <sup>(angl.)</sup>](https://bugzil.la/2091511))
- Les [transitions de vue](/fr/docs/Web/API/View_Transition_API) inter-documents sont désormais activées par défaut sur tous les canaux. Lorsque deux pages y adhèrent en déclarant {{CSSxRef("@view-transition")}} `{ navigation: auto; }` dans leur CSS, la navigation entre elles joue une animation de transition de vue. ([bogue Firefox 2088945 <sup>(angl.)</sup>](https://bugzil.la/2088945))
- Le [Web Push déclaratif](/fr/docs/Web/API/Push_API) est désormais pris en charge, permettant aux pages de s'abonner aux notifications push à l'aide d'un élément HTML `<link rel="push">`, sans nécessiter une étape d'enregistrement d'un service worker en JavaScript. ([bogue Firefox 1935325 <sup>(angl.)</sup>](https://bugzil.la/1935325))
- Les boutons 4 et 5 de la souris (les boutons précédent et suivant du navigateur présents sur de nombreuses souris) déclenchent désormais correctement les évènements {{DOMxRef("Element/mousedown_event", "mousedown")}}, {{DOMxRef("Element/mouseup_event", "mouseup")}}, et {{DOMxRef("Element/click_event", "click")}} sur les pages web. Ils sont signalés comme valeurs `3` et `4` de {{DOMxRef("MouseEvent.button", "button")}} dans les objets d'évènement de souris. ([bogue Firefox 2073171 <sup>(angl.)</sup>](https://bugzil.la/2073171))
- Les alias de format de clé `raw-secret` et `raw-public` sont désormais pris en charge dans [l'API Web Crypto](/fr/docs/Web/API/Web_Crypto_API). Ils peuvent être utilisés comme argument `format` de {{DOMxRef("SubtleCrypto.importKey()")}} et {{DOMxRef("SubtleCrypto.exportKey()")}}. ([bogue Firefox 2086697 <sup>(angl.)</sup>](https://bugzil.la/2086697))
- L'option de configuration `iceCandidatePoolSize` de {{DOMxRef("RTCPeerConnection")}} est désormais prise en charge. La définition de cette option sur une valeur non nulle entraîne le recueil préalable des candidats ICE avant l'établissement de la connexion entre pairs, réduisant la latence de configuration de l'appel. ([bogue Firefox 1529398 <sup>(angl.)</sup>](https://bugzil.la/1529398))

#### Média, WebRTC et Web Audio

- Les propriétés {{DOMxRef("RTCAudioSourceStats.audioLevel", "audioLevel")}}, {{DOMxRef("RTCAudioSourceStats.totalAudioEnergy", "totalAudioEnergy")}} et {{DOMxRef("RTCAudioSourceStats.totalSamplesDuration", "totalSamplesDuration")}} de {{DOMxRef("RTCAudioSourceStats")}} sont désormais prises en charge. Elles indiquent le volume et la durée de l'audio capturé depuis une piste locale et envoyé au moyen de {{DOMxRef("RTCPeerConnection")}}, afin que vous puissiez, par exemple, afficher un indicateur de niveau du microphone ou vérifier que l'audio est effectivement transmis. Vous les trouvez dans les statistiques `media-source` que {{DOMxRef("RTCPeerConnection.getStats()")}} retourne pour les pistes audio. ([bogue Firefox 1728364 <sup>(angl.)</sup>](https://bugzil.la/1728364))
- Les flux audio MP3 sont désormais pris en charge dans [les extensions de source média (MSE)](/fr/docs/Web/API/Media_Source_Extensions_API). Vous pouvez ajouter des données MP3 à {{DOMxRef("SourceBuffer")}} pour les utiliser avec {{DOMxRef("MediaSource")}}. ([bogue Firefox 1169485 <sup>(angl.)</sup>](https://bugzil.la/1169485))

#### Suppressions

- Certains attributs d'interface non standard de {{DOMxRef("Gamepad")}} qui n'étaient disponibles que dans Firefox sont désormais obsolètes et affichent un avertissement dans la console. ([bogue Firefox 2089662 <sup>(angl.)</sup>](https://bugzil.la/2089662))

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
