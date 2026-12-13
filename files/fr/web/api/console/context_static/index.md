---
title: "console : méthode statique context()"
short-title: context()
slug: Web/API/console/context_static
l10n:
  sourceCommit: 6c8fe847cba7ba4c85b003a21eb7e6d4005054e3
---

{{APIRef("Console API")}}{{Non-standard_Header}}{{AvailableInWorkers}}

La méthode statique **`console.context()`** crée un nouveau contexte de console&nbsp;: un objet possédant la plupart des mêmes méthodes que l'objet `console`, dont les messages sont associés à un label optionnel. Cela vous permet de regrouper et de filtrer les messages provenant de différentes parties de votre code.

## Syntaxe

```js-nolint
console.context()
console.context(label)
```

### Paramètres

- `label` {{Optional_Inline}}
  - : Une chaîne de caractères utilisée pour nommer le contexte. Les messages enregistrés par l'objet retourné sont associés à ce nom. Par défaut, `"anonymous"`.

### Valeur de retour

Un nouvel objet possédant la plupart des méthodes de l'objet `console`, telles que {{DOMxRef("console/log_static", "log()")}}, {{DOMxRef("console/warn_static", "warn()")}}, {{DOMxRef("console/count_static", "count()")}} et {{DOMxRef("console/time_static", "time()")}}. Il ne possède pas lui-même de méthode `context()`.

## Description

Chaque appel à `console.context()` retourne un nouveau contexte de console indépendant. Les messages enregistrés par un contexte portent son label, que les outils de développement peuvent utiliser pour identifier l'origine d'un message. Par exemple, dans les Chrome DevTools, vous pouvez taper `context:myLogger` dans la boîte de filtre pour n'afficher que les messages enregistrés par un contexte étiqueté `myLogger`.

Chaque contexte conserve son propre état pour les compteurs et les minuteries. Cela signifie que les étiquettes utilisées avec {{DOMxRef("console/count_static", "count()")}} et {{DOMxRef("console/time_static", "time()")}} dans un contexte n'affectent pas les mêmes étiquettes sur l'objet global `console` ou dans un autre contexte. Appeler {{DOMxRef("console/clear_static", "clear()")}} sur un contexte efface toujours toute la console.

Tout comme les méthodes de `console`, les méthodes d'un contexte de console n'utilisent pas la valeur de `this`, vous pouvez donc les passer comme fonctions non liées.

## Exemples

### Créer un journal nommé

```js
const journal = console.context("monJournal");
journal.log("Bonjour");
journal.info("le monde");
```

Les deux messages apparaissent dans la console comme des messages enregistrés avec `console.log()` et `console.info()`. Dans les Chrome DevTools, taper `context:monJournal` dans la boîte de filtre de la console n'affiche que ces deux messages.

### Les compteurs sont séparés pour chaque contexte

```js
const a = console.context("A");
const b = console.context("B");

console.count("touche"); // touche: 1
a.count("touche"); // touche: 1
a.count("touche"); // touche: 2
b.count("touche"); // touche: 1
console.count("touche"); // touche: 2
```

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- La méthode statique {{DOMxRef("console/count_static", "console.count()")}}
- La méthode statique {{DOMxRef("console/time_static", "console.time()")}}
- [Proposition pour définir `console.context()` <sup>(angl.)</sup>](https://github.com/whatwg/console/pull/244) dans la norme Console
