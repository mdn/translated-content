---
title: import()
slug: Web/JavaScript/Reference/Operators/import
l10n:
  sourceCommit: 20093e6d064fe1a7efd57e70b99b4af9bb5fa970
---

La syntaxe **`import()`**, généralement appelée _import dynamique_, est une expression semblable à une fonction qui permet de [charger](/fr/docs/Web/JavaScript/Guide/Modules/Module_graph#charger_le_graphe) un module ECMAScript de manière asynchrone et dynamique dans un environnement qui peut ne pas être un module.

Contrairement à [son homologue en style déclaration](/fr/docs/Web/JavaScript/Reference/Statements/import), les imports dynamiques ne sont évalués que lorsque c'est nécessaire et permettent une plus grande flexibilité syntaxique.

## Syntaxe

```js-nolint
import(moduleName)
import(moduleName, options)
```

L'appel `import()` a une syntaxe qui ressemble à celle d'un appel de fonction, mais `import` est bien un mot-clé et pas une fonction. On ne peut pas créer de synonyme comme avec `const monImport = import`, cela lève une exception {{JSxRef("SyntaxError")}}.

Les [virgules finales](/fr/docs/Web/JavaScript/Reference/Trailing_commas) ne sont autorisées que si l'environnement d'exécution prend également en charge `options`. Consultez la [compatibilité des navigateurs](#compatibilité_des_navigateurs).

### Paramètres

- `moduleName`
  - : Une expression avec une [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 2 (assignment) ou supérieure. Sa valeur est convertie en une [chaîne de caractères](/fr/docs/Web/JavaScript/Reference/Global_Objects/String#conversion_en_chaîne_de_caractères) définissant le module à importer. La résolution du spécificateur est propre à l'hôte, mais suit toujours le même algorithme que les [déclarations `import` statiques](/fr/docs/Web/JavaScript/Reference/Statements/import).
- `options` {{Optional_Inline}}
  - : Une expression avec une [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 2 (assignment) ou supérieure. Elle est évaluée à `undefined` ou à un objet contenant des options d'import. La clé suivante est reconnue&nbsp;:
    - `with`
      - : Les [attributs d'import](/fr/docs/Web/JavaScript/Reference/Statements/import/with).

### Valeur de retour

Retourne une promesse qui&nbsp;:

- Si le module référencé est chargé et [évalué](/fr/docs/Web/JavaScript/Guide/Modules/Module_graph#évaluer_les_modules) avec succès, se complète en un [objet d'espace de noms de module](#objet_de_lespace_de_noms_du_module)&nbsp;: un objet contenant toutes les exportations de `moduleName`.
- Si la [conversion en chaîne de caractères](/fr/docs/Web/JavaScript/Reference/Global_Objects/String#conversion_en_chaîne_de_caractères) de `moduleName` échoue, rompt avec l'erreur levée.
- Si la [récupération](/fr/docs/Web/JavaScript/Guide/Modules/Module_graph#charger_le_graphe) du module échoue, rompt avec une erreur définie par l'hôte (Node utilise généralement `Error`, tandis que les navigateurs utilisent `TypeError`). Les causes courantes peuvent inclure&nbsp;:
  - Dans un système de modules basé sur le système de fichiers (Node.js, par exemple), si l'accès au système de fichiers échoue (permission refusée, fichier introuvable, etc.).
  - Dans un système de modules basé sur le web (navigateurs, par exemple), si la requête réseau échoue (non connecté à Internet, problème CORS, etc.) ou si une erreur HTTP se produit (404, 500, etc.).
- Si l'analyse ou le [liaison](/fr/docs/Web/JavaScript/Guide/Modules/Module_graph#lier_les_modules) échoue, rompt avec l'erreur correspondante, généralement une {{JSxRef("SyntaxError")}}.
- Si l'évaluation du module référencé ou de l'une de ses dépendances échoue, rompt avec l'erreur levée.

> [!NOTE]
> `import()` ne lève jamais d'erreur de manière synchrone.

## Description

La syntaxe de déclaration d'importation (`import quelqueChose from "quelquePart"`) est statique et fait du module importé une dépendance immédiate du module importateur. Les importations dynamiques permettent de contourner la rigidité syntaxique des déclarations d'importation et de charger un module de manière conditionnelle ou à la demande. Voici quelques raisons pour lesquelles vous pouvez avoir besoin d'utiliser l'importation dynamique&nbsp;:

- Lorsque l'importation statique ralentit considérablement le chargement de votre code ou augmente l'utilisation de la mémoire de votre programme, et qu'il est peu probable que vous ayez besoin du code que vous importez, ou que vous n'en avez pas besoin avant un moment ultérieur.
- Lorsque le module que vous importez n'existe pas au moment du chargement.
- Lorsque la chaîne de caractères du spécificateur d'importation doit être construite dynamiquement. (L'importation statique ne prend en charge que les spécificateurs statiques.)
- Lorsque le module importé a des effets secondaires, et que vous ne voulez pas de ces effets secondaires sauf si une certaine condition est vraie. (Il est recommandé de ne pas avoir d'effets secondaires dans un module, mais parfois vous ne pouvez pas contrôler cela dans vos dépendances de module.)
- Lorsque vous êtes dans un environnement non modulaire (par exemple, `eval` ou un fichier script).

N'utilisez l'importation dynamique que lorsque c'est nécessaire. La forme statique est préférable pour charger les dépendances initiales et peut bénéficier plus facilement des outils d'analyse statique et de {{Glossary("Tree_shaking", "l'élimination des codes morts")}}. Si votre seul objectif est de différer l'exécution du code chargé jusqu'à ce qu'il soit utilisé, envisagez d'utiliser [`import defer`](/fr/docs/Web/JavaScript/Reference/Statements/import/defer).

Si votre fichier n'est pas exécuté en tant que module (s'il est référencé dans un fichier HTML, la balise script doit avoir `type="module"`), vous ne pouvez pas utiliser les déclarations d'importation statiques. En revanche, la syntaxe d'importation dynamique asynchrone est disponible à la fois dans les scripts et les modules, vous permettant d'importer des modules dans des environnements non modulaires, sous réserve des restrictions du contexte d'exécution ci-dessous.

Le paramètre `options` permet différents types d'options d'importation. Par exemple, [les attributs d'importation](/fr/docs/Web/JavaScript/Reference/Statements/import/with)&nbsp;:

```js
import("./data.json", { with: { type: "json" } });
```

L'importation dynamique de modules n'est pas autorisée dans tous les contextes d'exécution.
Par exemple, `import()` peut être utilisé dans le fil d'exécution principal, un shared worker ou un dedicated worker, mais sa promesse est rejetée si elle est appelée dans un [service worker](/fr/docs/Web/API/Service_Worker_API) ou un [worklet](/fr/docs/Web/API/Worklet).

Les «&nbsp;modificateurs de phase&nbsp;» pour les déclarations `import` peuvent également être utilisés avec les importations dynamiques&nbsp;:

- [`import.defer()`](/fr/docs/Web/JavaScript/Reference/Operators/import/defer)
- [`import.source()`](/fr/docs/Web/JavaScript/Reference/Operators/import/source)

Chacune de ces syntaxes est considérée comme un type d'expression distinct.

### Objet de l'espace de noms du module

Un _objet d'espace de noms de module_ est un objet qui décrit toutes les exportations non ambiguës d'un module. Ses noms exportés sont fixes, mais leurs valeurs reflètent des liaisons dynamiques. Il est créé lorsque nécessaire, ce qui peut se produire lors du lien, avant que le module ne soit évalué. Il existe deux façons d'accéder à l'objet d'espace de noms de module d'un module&nbsp;: par une [importation d'espace de noms](/fr/docs/Web/JavaScript/Reference/Statements/import#importer_un_espace_de_noms) (`import * as name from moduleName`), ou avec la valeur de réalisation d'une importation dynamique.

L'objet d'espace de noms du module est un objet [scellé](/fr/docs/Web/JavaScript/Reference/Global_Objects/Object/isSealed) avec un [prototype `null`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Object#objets_avec_prototype_null). Cela signifie que toutes les clés de type chaîne de caractères de l'objet correspondent aux exportations du module et qu'il n'y a jamais de clés supplémentaires. Toutes les clés sont [énumérables](/fr/docs/Web/JavaScript/Guide/Enumerability_and_ownership_of_properties) dans l'ordre lexicographique (c'est-à-dire le comportement par défaut de {{JSxRef("Array/sort#description", "Array.prototype.sort()")}}), avec l'exportation par défaut disponible sous une clé appelée `default`. De plus, l'objet d'espace de noms du module possède une propriété [`[Symbol.toStringTag]`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Symbol/toStringTag) avec la valeur `"Module"`, utilisée dans {{JSxRef("Object.prototype.toString()")}}.

Les propriétés de type chaîne de caractères sont non configurables et modifiables lorsque vous utilisez {{JSxRef("Object.getOwnPropertyDescriptors()")}} pour obtenir leurs descripteurs. Cependant, elles sont effectivement en lecture seule, car vous ne pouvez pas réaffecter une propriété à une nouvelle valeur. Ce comportement reflète le fait que les importations statiques créent des «&nbsp;[liaisons dynamiques](/fr/docs/Web/JavaScript/Reference/Statements/import#les_valeurs_importées_ne_peuvent_être_modifiées_que_par_lexporteur)&nbsp;» — les valeurs peuvent être réaffectées par le module qui les exporte, mais pas par le module qui les importe. La possibilité de modifier les propriétés reflète la possibilité que les valeurs changent, car les propriétés non configurables et non modifiables doivent être constantes. Par exemple, vous pouvez réaffecter la valeur exportée d'une variable, et la nouvelle valeur peut être observée dans l'objet d'espace de noms du module.

Chaque spécificateur de module (normalisé) correspond à un objet d'espace de noms de module unique, donc ce qui suit est généralement vrai&nbsp;:

```js
import * as mod from "/mon-module.js";

import("/mon-module.js").then((mod2) => {
  console.log(mod === mod2); // true
});
```

Sauf dans un cas curieux&nbsp;: comme une promesse ne se complète jamais en une [semi-promesse](/fr/docs/Web/JavaScript/Reference/Global_Objects/Promise#semi-promesses), si le module `mon-module.js` exporte une fonction appelée `then()`, cette fonction est automatiquement appelée lorsque la promesse de l'importation dynamique est complétée, dans le cadre du processus de [résolution de promesse](/fr/docs/Web/JavaScript/Reference/Global_Objects/Promise/Promise#la_fonction_resolve).

```js
// -- mon-module.js --
export function then(resolve) {
  console.log("then() est appelé");
  resolve(1);
}
```

```js
// -- main.js --
import * as mod from "/mon-module.js";

import("/mon-module.js").then((mod2) => {
  // Journalise "then() est appelé"
  console.log(mod === mod2); // false
});
```

> [!WARNING]
> N'exportez pas une fonction appelée `then()` depuis un module. Cela fait en sorte que le module se comporte différemment lorsqu'il est importé dynamiquement par rapport à lorsqu'il est importé statiquement.

Ce cache agressif garantit qu'un morceau de code JavaScript n'est jamais exécuté plus d'une fois, même s'il est importé plusieurs fois. Les importations futures (en supposant un succès précédent dans le même environnement) ne donnent même pas lieu à des requêtes HTTP ou à un accès au disque. Si vous devez réimporter et réévaluer un module sans redémarrer l'ensemble de l'environnement JavaScript, une astuce possible consiste à utiliser un paramètre de requête unique dans le spécificateur de module. Cela fonctionne également dans les environnements non navigateurs qui prennent en charge les spécificateurs d'URL.

```js
import(`/mon-module.js?t=${Date.now()}`);
```

Notez que cela peut entraîner des fuites de mémoire dans une application à longue durée de vie, car le moteur ne peut pas collecter en toute sécurité les objets d'espace de noms de module. Actuellement, il n'existe aucun moyen de vider manuellement le cache des objets d'espace de noms de module.

Vous pouvez également utiliser [l'API Fetch](/fr/docs/Web/API/Fetch_API) pour récupérer le code source du module sous forme de texte, puis évaluer le module manuellement en fonction du type de module&nbsp;:

- Pour les modules JavaScript, vous pouvez importer dynamiquement le code source sous forme [d'URL `blob:`](/fr/docs/Web/API/URL/createObjectURL_static) dans les navigateurs, ou utiliser [`vm.Module` <sup>(angl.)</sup>](https://nodejs.org/docs/latest/api/vm.html#class-vmmodule) pour l'évaluer dans Node.js.
- Pour les modules JSON, vous pouvez analyser le code source en utilisant {{JSxRef("JSON.parse()")}}.
- Pour les modules CSS, vous pouvez créer un nouvel objet {{DOMxRef("CSSStyleSheet")}} et utiliser sa méthode [`replace()`](/fr/docs/Web/API/CSSStyleSheet/replace) pour le remplir avec le code source.

Cependant, cela n'est pas sémantiquement équivalent à l'importation dynamique, car les paramètres de l'agent utilisateur tels que [la destination de récupération](/fr/docs/Web/API/Request/destination), [CSP](/fr/docs/Web/HTTP/Guides/CSP), ou [résolution de module](/fr/docs/Web/JavaScript/Reference/Operators/import.meta/resolve) peuvent ne pas être appliqués correctement.

Un module est importé en trois étapes&nbsp;: le chargement (récupération et analyse du module et de ses dépendances), le lien (résolution des importations et préparation des liaisons), et l'évaluation (exécution du code analysé). Les échecs d'évaluation sont mis en cache, de sorte que les importations ultérieures du même module propagent l'erreur sans l'exécuter à nouveau. Le lien peut être réessayé, mais le même graphe d'enregistrements de modules JavaScript rencontre la même erreur de lien.

La mise en cache des échecs de chargement dépend de l'hôte et du type d'échec. Dans les navigateurs, la carte des modules est séparée du cache HTTP. La [spécification HTML <sup>(angl.)</sup>](https://html.spec.whatwg.org/multipage/webappapis.html#fetch-a-single-module-script) exige que les récupérations échouées, y compris les réponses d'erreur HTTP, soient supprimées de la carte des modules afin qu'une importation ultérieure puisse réessayer. Le cache HTTP peut toujours fournir une réponse d'erreur mise en cache. Les erreurs d'analyse, en revanche, sont conservées dans la carte des modules, de sorte que la réimportation du même module ne récupère pas le code source corrigé.

## Exemples

### Importer un module pour les effets de bord uniquement

```js
(async () => {
  if (qqcEstVrai) {
    // on importe un module pour les effets de bord
    await import("/modules/mon-module.js");
  }
})();
```

Si votre projet utilise des paquets qui exportent des modules ECMAScript, il est aussi possible de les importer pour les effets de bord uniquement. Cela exécute uniquement le code du paquet à partir du point d'entrée (et tous les fichiers qu'il importe à son tour).

### Importer les valeurs par défaut

Si vous décomposez l'objet namespace du module importé, vous devez renommer la clé `default`, car `default` est un mot réservé.

```js
(async () => {
  if (qqcEstVrai) {
    const {
      default: monDefaut,
      toto,
      truc,
    } = await import("/modules/mon-module.js");
  }
})();
```

### Réaliser un import à la demande en réponse à une action

Dans cet exemple, on montre comment charger une fonctionnalité sur la page en fonction d'une action de l'utilisateur·ice. Ici, il s'agit d'un clic sur un bouton qui déclenche l'appel à une fonction dans le module. Il ne s'agit pas de la seule façon d'implémenter cette fonctionnalité. L'appel `import()` prend également en charge `await`.

```js
const main = document.querySelector("main");
for (const link of document.querySelectorAll("nav > a")) {
  link.addEventListener("click", (e) => {
    e.preventDefault();

    import("/modules/mon-module.js")
      .then((module) => {
        module.loadPageInto(main);
      })
      .catch((err) => {
        main.textContent = err.message;
      });
  });
}
```

### Importer différents modules selon l'environnement

Pour des processus comme le rendu côté serveur, on doit avoir une logique conditionnelle selon que le code est exécuté côté serveur ou côté navigateur, car ils ont différentes variables globales ou modules (le navigateur a, par exemple, accès aux API web comme `document` et `navigator`, tandis que le serveur a accès au système de fichier du serveur). On peut réaliser cela avec un import dynamique conditionnel.

```js
let monModule;

if (typeof window === "undefined") {
  monModule = await import("module-utilise-cote-serveur");
} else {
  monModule = await import("module-utilise-cote-navigateur");
}
```

### Importer un module avec un nom qui n'est pas un littéral

Les imports dynamiques permettent d'utiliser n'importe quelle expression comme identifiant du module, et pas uniquement des littéraux de chaînes de caractères.

Ici, on charge 10 modules, `/modules/module-0.js`, `/modules/module-1.js`, etc., en parallèle et on appelle la fonction `load()` exportée par chacun de ces modules.

```js
Promise.all(
  Array.from({ length: 10 }).map(
    (_, index) => import(`/modules/module-${index}.js`),
  ),
).then((modules) => modules.forEach((module) => module.load()));
```

### Utiliser les attributs d'import avec l'import dynamique

Les [attributs d'import](/fr/docs/Web/JavaScript/Reference/Statements/import/with) sont acceptés comme second paramètre de la syntaxe `import()`.

```js
const donnee = await import("./donnee.json", {
  with: { type: "json" },
});
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- La déclaration {{JSxRef("Statements/import", "import")}}
