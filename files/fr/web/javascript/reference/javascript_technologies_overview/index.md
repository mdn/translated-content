---
title: Aperçu des technologies JavaScript
slug: Web/JavaScript/Reference/JavaScript_technologies_overview
l10n:
  sourceCommit: 2a563c927890794b513523649ccfbbe48d336465
---

Alors que [HTML](/fr/docs/Web/HTML) définit la structure et le contenu d'une page web et que [CSS](/fr/docs/Web/CSS) en règle le formatage et l'apparence, [JavaScript](/fr/docs/Web/JavaScript) ajoute de l'interactivité à une page web et crée des applications web riches.

Cependant, le terme générique «&nbsp;JavaScript&nbsp;» tel qu'il est compris dans le contexte d'un navigateur web contient plusieurs éléments très différents. L'un d'eux est le langage de base (ECMAScript), un autre est la collection des [API Web](/fr/docs/Web/API), y compris le <abbr lang="en">DOM</abbr> (<i lang="en">Document Object Model</i> pour Modèle d'Objet du Document).

## JavaScript, le langage de base (ECMAScript)

Le langage de base de JavaScript est normalisé par le comité ECMA TC39 sous le nom de langage ECMAScript. «&nbsp;ECMAScript&nbsp;» est le terme désignant la norme du langage, mais «&nbsp;ECMAScript&nbsp;» et «&nbsp;JavaScript&nbsp;» peuvent être utilisés de manière interchangeable.

Ce langage de base est également utilisé dans des environnements non-navigateurs, par exemple dans [Node.js <sup>(angl.)</sup>](https://nodejs.org/).

### Qu'est-ce qui relève du champ d'application d'ECMAScript ?

Parmi d'autres choses, ECMAScript définit&nbsp;:

- La syntaxe du langage (règles d'analyse, mots-clés, contrôle de flux, initialisation des littéraux d'objet, …)
- Les mécanismes de gestion des erreurs ({{JSxRef("Statements/throw", "throw")}}, {{JSxRef("Statements/try...catch", "try...catch")}}, possibilité de créer des types {{JSxRef("Error")}} définis par l'utilisateur·ice)
- Les types (booléen, nombre, chaîne de caractères, fonction, objet, …)
- Un mécanisme d'héritage basé sur les prototypes
- Les objets et fonctions intégrés, y compris {{JSxRef("JSON")}}, {{JSxRef("Math")}}, les méthodes {{JSxRef("Array")}}, {{JSxRef("parseInt")}}, {{JSxRef("decodeURI")}}, etc.
- [Le mode strict](/fr/docs/Web/JavaScript/Reference/Strict_mode)
- Un [système de modules](/fr/docs/Web/JavaScript/Guide/Modules)
- Le modèle de mémoire de base

### Processus de normalisation

Les éditions ECMAScript sont approuvées et publiées en tant que norme par l'Assemblée générale de l'ECMA sur une base annuelle. Tout le développement est public sur [l'organisation GitHub Ecma TC39 <sup>(angl.)</sup>](https://github.com/tc39), qui héberge les propositions, le texte officiel de la spécification et les notes de réunion.

Avant la 6<sup>e</sup> édition d'ECMAScript (connue sous le nom d'ES6), les spécifications étaient publiées tous les quelques années et sont couramment désignées par leurs numéros de version majeurs — ES3, ES5, etc. Après ES6, la spécification est nommée selon l'année de publication — ES2017, ES2018, etc. ES6 est synonyme d'ES2015. _ESNext_ est un nom dynamique qui fait référence à la prochaine version au moment de la rédaction. Les fonctionnalités d'ESNext sont plus correctement appelées propositions, car, par définition, la spécification n'a pas encore été finalisée.

Le dernier instantané d'ECMA-262 approuvé par le comité est disponible en format PDF et HTML sur la [page de la spécification du langage ECMA-262 <sup>(angl.)</sup>](https://ecma-international.org/publications-and-standards/standards/ecma-262/) d'Ecma International. ECMA-262 et ECMA-402 sont continuellement maintenus et mis à jour par les rédacteur·ice·s de la spécification&nbsp;; le site Web de TC39 héberge les dernières versions à jour de [ECMA-262 <sup>(angl.)</sup>](https://tc39.es/ecma262/) et [ECMA-402 <sup>(angl.)</sup>](https://tc39.es/ecma402/).

Les nouvelles fonctionnalités du langage, y compris l'introduction de nouvelles syntaxes et API ainsi que la révision des comportements existants, sont discutées sous forme de propositions. Chaque proposition passe par un [processus par étapes <sup>(angl.)</sup>](https://tc39.es/process-document/), et est généralement implémentée par les moteurs JavaScript au stade 3 ou au stade 4, et donc disponible pour le public.

Voir [l'article Wikipedia sur ECMAScript <sup>(angl.)</sup>](https://en.wikipedia.org/wiki/ECMAScript) pour plus d'informations sur l'histoire d'ECMAScript.

### L'API d'internationalisation

La [spécification de l'API d'internationalisation ECMAScript <sup>(angl.)</sup>](https://402.ecma-international.org/1.0/) est un ajout à la spécification du langage ECMAScript, également normalisée par Ecma TC39. L'API d'internationalisation fournit le classement (comparaison de chaînes de caractères), le formatage des nombres et le formatage des dates et heures pour les applications JavaScript, permettant aux applications de choisir la langue et d'adapter les fonctionnalités à leurs besoins. La norme initiale a été approuvée en décembre 2012&nbsp;; le statut des implémentations dans les navigateurs est suivi dans la documentation de l'objet {{JSxRef("Intl")}}. La spécification d'internationalisation est de nos jours également ratifiée sur une base annuelle et les navigateurs améliorent constamment leur implémentation.

### Ressources associées

Il existe différentes manières de participer ou simplement de suivre les travaux en cours sur la spécification du langage ECMAScript, la spécification de l'API d'internationalisation ECMAScript et les ressources associées&nbsp;:

- [Le dépôt de la spécification du langage ECMAScript <sup>(angl.)</sup>](https://github.com/tc39/ecma262)
- [Le dépôt de la spécification de l'API d'internationalisation ECMAScript <sup>(angl.)</sup>](https://github.com/tc39/ecma402)
- [Le dépôt des propositions ECMAScript <sup>(angl.)</sup>](https://github.com/tc39/proposals)
- [Le dépôt de la suite de tests de conformité ECMAScript <sup>(angl.)</sup>](https://github.com/tc39/test262)
- [Les notes des réunions TC39 <sup>(angl.)</sup>](https://github.com/tc39/notes)
- [Discussion sur la spécification ECMAScript&nbsp;; liste de diffusion actuelle <sup>(angl.)</sup>](https://es.discourse.group/)
- [Discussion sur la spécification ECMAScript&nbsp;; archives historiques de la liste de diffusion (jusqu'en mars 2021) <sup>(angl.)</sup>](https://esdiscuss.org/)

## Les API DOM

### WebIDL

La [spécification WebIDL <sup>(angl.)</sup>](https://webidl.spec.whatwg.org/) fournit le lien entre les technologies DOM et ECMAScript.

### Le cœur du DOM

Le modèle d'objet de document (<abbr title="Document Object Model" lang="en">DOM</abbr>) est une convention **indépendante de la plateforme et du langage** pour représenter et interagir avec des objets dans des documents HTML, XHTML et XML. Les objets dans **l'arbre DOM** peuvent être adressés et manipulés en utilisant des méthodes sur les objets. De nos jours, la spécification [DOM core <sup>(angl.)</sup>](https://dom.spec.whatwg.org/) est maintenue par {{Glossary("WHATWG")}} (remplaçant la version {{Glossary("W3C")}}). Elle définit des interfaces indépendantes du langage qui abstraient les documents HTML et XML en tant qu'objets, et définit également des mécanismes pour manipuler cette abstraction. Cela inclut&nbsp;: {{DOMxRef("Node")}}, {{DOMxRef("Element")}}, {{DOMxRef("DocumentFragment")}}, {{DOMxRef("Document")}}, {{DOMxRef("DOMImplementation")}}, {{DOMxRef("Event")}}, {{DOMxRef("EventTarget")}}, et plus encore.

Du point de vue d'ECMAScript, les objets définis dans la spécification DOM sont appelés «&nbsp;objets hôtes&nbsp;».

### HTML DOM

Le [HTML <sup>(angl.)</sup>](https://html.spec.whatwg.org/multipage/), le langage de balisage du Web, est défini en termes de DOM. Superposé aux concepts abstraits définis dans DOM Core, HTML définit également la _signification_ des éléments. Le DOM HTML inclut des API telles que {{DOMxRef("Document.body")}} et les interfaces des éléments HTML.

La spécification HTML définit également des restrictions sur les documents&nbsp;; par exemple, elle exige que tous les enfants d'un élément {{HTMLElement("ul")}}, qui représente une liste non ordonnée, soient des éléments {{HTMLElement("li")}}, car ceux-ci représentent des éléments de liste. En général, elle interdit également l'utilisation d'éléments et d'attributs qui ne sont pas définis dans une norme.

Vous cherchez l'objet {{DOMxRef("Document")}}, l'objet {{DOMxRef("Window")}} et les autres éléments du DOM&nbsp;? Lisez la [documentation du DOM](/fr/docs/Web/API/Document_Object_Model).

## Autres API notables

- Les fonctions {{DOMxRef("Window.setTimeout", "setTimeout()")}} et {{DOMxRef("Window.setInterval", "setInterval()")}} ont été définies pour la première fois sur l'interface {{DOMxRef("Window")}} dans la norme HTML.
- [XMLHttpRequest <sup>(angl.)</sup>](https://xhr.spec.whatwg.org/) permet d'envoyer des requêtes HTTP asynchrones.
- [L'API Fetch <sup>(angl.)</sup>](https://fetch.spec.whatwg.org/) fournit une abstraction plus ergonomique pour les requêtes réseau.
- Le [CSS Object Model <sup>(angl.)</sup>](https://drafts.csswg.org/cssom/) abstrait les règles CSS en tant qu'objets.
- Les [WebWorkers <sup>(angl.)</sup>](https://html.spec.whatwg.org/multipage/workers.html) permettent le calcul parallèle.
- Les [WebSockets <sup>(angl.)</sup>](https://html.spec.whatwg.org/multipage/#network) permettent une communication bidirectionnelle de bas niveau.
- [Le contexte canvas 2D <sup>(angl.)</sup>](https://html.spec.whatwg.org/multipage//#2dcontext) est une API de dessin pour {{HTMLElement("canvas")}}.
- [L'interface WebAssembly <sup>(angl.)</sup>](https://webassembly.github.io/spec/js-api/) fournit des utilitaires pour la communication entre le code JavaScript et les modules [WebAssembly](/fr/docs/WebAssembly).

Les environnements qui ne sont pas des navigateurs (comme Node.js) n'ont souvent pas d'API DOM — parce qu'ils n'interagissent pas avec un document — mais ils implémentent généralement encore de nombreuses API web, telles que {{DOMxRef("Window.fetch", "fetch()")}} et {{DOMxRef("Window.setTimeout", "setTimeout()")}}.

## Implémentations de JavaScript

Les moteurs JavaScript utilisés dans les navigateurs web actuels incluent&nbsp;:

- Mozilla utilise [SpiderMonkey <sup>(angl.)</sup>](https://spidermonkey.dev/) dans Firefox, Servo et Flow. Hors navigateur, MongoDB, CouchDB et d'autres logiciels l'utilisent également. Brendan Eich a créé le tout premier moteur JavaScript chez Netscape.
- Google utilise [V8 <sup>(angl.)</sup>](https://v8.dev/) dans Chrome et les navigateurs basés sur Chromium, comme Opera, Edge et Brave. Hors navigateur, vous retrouvez également V8 dans [Node.js <sup>(angl.)</sup>](https://nodejs.org/), [Deno <sup>(angl.)</sup>](https://deno.com/), [Electron <sup>(angl.)</sup>](https://www.electronjs.org/) et d'autres logiciels.
- Apple utilise [JavaScriptCore <sup>(angl.)</sup>](https://docs.webkit.org/Deep%20Dive/JSC/JavaScriptCore.html), aussi appelé SquirrelFish ou Nitro, dans Safari et les autres navigateurs basés sur WebKit. Hors navigateur, Apple utilise aussi [Bun <sup>(angl.)</sup>](https://bun.com/).
- [Ladybird <sup>(angl.)</sup>](https://ladybird.org/) utilise [LibJS <sup>(angl.)</sup>](https://serenityos.github.io/libjs-website/).

Les anciens navigateurs utilisaient notamment les moteurs JavaScript suivants&nbsp;:

- [Carakan <sup>(angl.)</sup>](<https://en.wikipedia.org/wiki/Presto_(browser_engine)#ECMAScript_engines>) fonctionnait dans Opera avant que ce navigateur ne repose sur Chromium.
- Microsoft utilisait [Chakra <sup>(angl.)</sup>](<https://en.wikipedia.org/wiki/Chakra_(JScript_engine)>) dans Internet Explorer. Pour éviter les problèmes de marque, Microsoft appelait officiellement «&nbsp;JScript&nbsp;» le langage implémenté par ce moteur. Les anciennes versions d'Edge utilisaient un autre moteur JavaScript, lui aussi appelé [Chakra <sup>(angl.)</sup>](<https://en.wikipedia.org/wiki/Chakra_(JavaScript_engine)>), avant qu'Edge ne repose sur Chromium.

Parmi les moteurs JavaScript conçus spécialement pour des usages hors navigateur, vous trouvez&nbsp;:

- [Engine262 <sup>(angl.)</sup>](https://engine262.js.org/), écrit en JavaScript, sert essentiellement d'implémentation de référence du langage.
- Meta optimise [Hermes <sup>(angl.)</sup>](https://github.com/meta/hermes) pour [React Native <sup>(angl.)</sup>](https://reactnative.dev/docs/hermes).
- Mozilla écrit [Rhino <sup>(angl.)</sup>](<https://en.wikipedia.org/wiki/Rhino_(JavaScript_engine)>) en Java.
- Oracle écrit [GraalJS <sup>(angl.)</sup>](https://www.graalvm.org/) en Java et le construit sur GraalVM.
- [Moddable XS <sup>(angl.)</sup>](https://www.moddable.com/) vise les objets connectés et les systèmes embarqués.
- [QuickJS <sup>(angl.)</sup>](https://bellard.org/quickjs/) vise la petite taille et la légèreté.

Les moteurs JavaScript exposent une API publique que les développeur·euse·s d'applications peuvent utiliser pour intégrer JavaScript à leurs logiciels. Les navigateurs web constituent de loin l'environnement hôte le plus courant pour JavaScript. Ils utilisent généralement cette API publique pour créer des **objets hôtes** qui représentent le [DOM <sup>(angl.)</sup>](https://dom.spec.whatwg.org/) dans JavaScript.

JavaScript sert également couramment de langage de script côté serveur (web). Un serveur web JavaScript expose des objets hôtes qui représentent des objets de requête et de réponse HTTP. Un programme JavaScript peut ensuite manipuler ces objets pour générer dynamiquement des pages web. [Node.js <sup>(angl.)</sup>](https://nodejs.org/) en est un exemple courant.

## Interpréteurs

Un interpréteur JavaScript permet de tester rapidement des extraits de code JavaScript sans avoir à recharger une page web. Ils sont extrêmement utiles pour développer et déboguer du code.

### Interpréteurs JavaScript autonomes

Les interpréteurs JavaScript suivants sont des environnements autonomes, comme Perl ou Python.

- [Node.js <sup>(angl.)</sup>](https://nodejs.org/) — Un environnement d'exécution JavaScript basé sur V8.
- [Bun <sup>(angl.)</sup>](https://bun.com/) — Un environnement d'exécution JavaScript basé sur JavaScriptCore.

### Interpréteurs JavaScript basés sur le navigateur

Les interpréteurs JavaScript suivants exécutent le code avec le moteur JavaScript du navigateur.

- Firefox dispose d'une [console JavaScript native <sup>(angl.)</sup>](https://firefox-source-docs.mozilla.org/devtools-user/web_console/the_command_line_interpreter/index.html), qui prend en charge l'édition sur plusieurs lignes.
- [Babel REPL <sup>(angl.)</sup>](https://babeljs.io/repl) — Un [REPL <sup>(angl.)</sup>](https://en.wikipedia.org/wiki/REPL) basé sur le navigateur pour expérimenter avec le JavaScript futur.
- [Le terrain d'essai TypeScript <sup>(angl.)</sup>](https://www.typescriptlang.org/play/) — Un terrain de jeu basé sur le navigateur pour expérimenter à la fois avec les nouvelles fonctionnalités JavaScript (avec le compilateur tsc) et la syntaxe TypeScript.

## Outils et ressources

Outils utiles pour écrire et déboguer votre code JavaScript.

- [Les outils de développement Firefox <sup>(angl.)</sup>](https://firefox-source-docs.mozilla.org/devtools-user/index.html)
  - : [La console Web <sup>(angl.)</sup>](https://firefox-source-docs.mozilla.org/devtools-user/web_console/index.html), [le profilage JavaScript <sup>(angl.)</sup>](https://firefox-source-docs.mozilla.org/devtools-user/performance/index.html), [le débogueur <sup>(angl.)</sup>](https://firefox-source-docs.mozilla.org/devtools-user/debugger/index.html), et plus encore.
- [Apprendre JavaScript <sup>(angl.)</sup>](https://learnjavascript.online/)
  - : Une excellente ressource pour les développeur·euse·s web en herbe — Apprenez JavaScript dans un environnement interactif, avec de courtes leçons et des tests interactifs, guidés par une évaluation automatisée. Les 40 premières leçons sont gratuites, et le cours complet est disponible pour un petit paiement unique.
- [TogetherJS <sup>(angl.)</sup>](https://togetherjs.com/)
  - : Collaborez facilement. En ajoutant TogetherJS à votre site, vos utilisateur·ice·s peuvent s'entraider sur un site web en temps réel&nbsp;!
- [Stack Overflow <sup>(angl.)</sup>](https://stackoverflow.com/questions/tagged/javascript)
  - : Questions Stack Overflow étiquetées «&nbsp;JavaScript&nbsp;».
- [JSFiddle <sup>(angl.)</sup>](https://jsfiddle.net/)
  - : Éditez JavaScript, CSS et HTML et obtenez des résultats en direct. Utilisez des ressources externes et collaborez avec votre équipe en ligne.
- [Plunker <sup>(angl.)</sup>](https://plnkr.co/)
  - : Plunker est une communauté en ligne pour créer, collaborer et partager vos idées de développement web. Éditez vos fichiers JavaScript, CSS et HTML et obtenez des résultats en direct ainsi que la structure des fichiers.
- [JS Bin <sup>(angl.)</sup>](https://jsbin.com/)
  - : JS Bin est un outil de débogage de développement web collaboratif en source ouverte.
- [CodePen <sup>(angl.)</sup>](https://codepen.io/)
  - : CodePen est un autre outil de développement web collaboratif utilisé comme terrain de jeu pour obtenir des résultats en direct.
- [StackBlitz <sup>(angl.)</sup>](https://stackblitz.com/)
  - : StackBlitz est un autre outil en ligne de terrain de jeu/débogage, qui peut héberger et déployer des applications full-stack utilisant React, Angular, etc.
- [RunJS <sup>(angl.)</sup>](https://runjs.app/)
  - : RunJS est un outil de terrain de jeu/carnet de notes pour le bureau, qui fournit des résultats en direct et un accès aux API Node et Browser.
