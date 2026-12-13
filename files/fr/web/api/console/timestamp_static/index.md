---
title: "console : méthode statique timeStamp()"
short-title: timeStamp()
slug: Web/API/console/timeStamp_static
l10n:
  sourceCommit: e61741cfd9f4758eb36694246364ad58e1e8dc56
---

{{APIRef("Console API")}}{{Non-standard_Header}}{{AvailableInWorkers}}

La méthode statique **`console.timeStamp()`** ajoute un marqueur à un enregistrement de performance dans les outils de développement qui le prennent en charge, tels que le [panneau Performance de Chrome <sup>(angl.)</sup>](https://developer.chrome.com/docs/devtools/performance/reference) et le [Profiler de Firefox <sup>(angl.)</sup>](https://profiler.firefox.com/). Cela permet de corréler un point dans votre code avec des évènements enregistrés tels que la mise en page et le rendu.

## Syntaxe

```js-nolint
console.timeStamp(label)
console.timeStamp(label, start, end, trackName, trackGroup, color, data)
```

### Paramètres

- `label` {{Optional_Inline}}
  - : Le libellé pour le marqueur d'horodatage.

- `start` {{Optional_Inline}} {{Experimental_Inline}}
  - : Une chaîne de caractères faisant référence à un libellé `timeStamp` précédemment défini ou un horodatage ({{DOMxRef("DOMHighResTimeStamp")}}) à utiliser comme heure de début.

- `end` {{Optional_Inline}} {{Experimental_Inline}}
  - : Une chaîne de caractères faisant référence à un libellé `timeStamp` précédemment défini ou un horodatage ({{DOMxRef("DOMHighResTimeStamp")}}) à utiliser comme heure de fin.

- `trackName` {{Optional_Inline}} {{Experimental_Inline}}
  - : Le nom de la piste personnalisée utilisée pour afficher les données d'horodatage.

- `trackGroup` {{Optional_Inline}} {{Experimental_Inline}}
  - : Le groupe de la piste personnalisée utilisée pour afficher les données d'horodatage.

- `color` {{Optional_Inline}} {{Experimental_Inline}}
  - : Une chaîne de caractères pour la couleur d'affichage de l'entrée. Doit être l'une des valeurs suivantes&nbsp;: `"primary"`, `"primary-light"`, `"primary-dark"`, `"secondary"`, `"secondary-light"`, `"secondary-dark"`, `"tertiary"`, `"tertiary-light"`, `"tertiary-dark"`, `"error"`.

- `data` {{Optional_Inline}} {{Experimental_Inline}}
  - : Un objet contenant des données supplémentaires à afficher. Les URL peuvent être automatiquement transformées en liens par certains navigateurs.

### Valeur de retour

Aucune ({{JSxRef("undefined")}}).

## Description

Pour voir le marqueur, démarrez un enregistrement des performances avant que l'appel ne se produise. L'enregistrement et l'affichage des marqueurs dépendent du navigateur et de son outil de profilage&nbsp;; la présence de `console.timeStamp()` ne garantit pas à elle seule un marqueur visible.

Cette méthode n'affiche pas le temps écoulé dans la console et ne crée pas de {{DOMxRef("PerformanceEntry")}}. Utilisez {{DOMxRef("console/time_static", "console.time()")}} et {{DOMxRef("console/timeEnd_static", "console.timeEnd()")}} pour les chronomètres de la console, ou {{DOMxRef("Performance.mark", "performance.mark()")}} et {{DOMxRef("Performance.measure", "performance.measure()")}} pour les entrées standard que votre application peut observer et lire.

## Exemples

### Utilisation simple

```js
console.timeStamp("marqueur 1");
```

### Utiliser l'API d'extensibilité pour fournir des détails plus riches à afficher

```js
// 1. Crée un évènement de durée avec les données détaillées
const debut = performance.now() - 150;
const fin = performance.now() - 20;

const donneeDuree = {
  tempsExecution: `${fin - debut}ms`,
  info: "Consultez cette URL : https://example.com pour plus d'informations.",
  mesures: {
    elements: 5,
    estEnCache: true,
  },
};

console.timeStamp(
  "Ma Tâche Chronométrée", // label
  debut, // startTime
  fin, // endTime
  "Tâches", // trackName
  "Mon Extension", // trackGroup
  "tertiary", // color
  donneeDuree, // data (object)
);

// 2. Crée un évènement instantané avec un lien profond pour une extension d'outils de développement
const donneeLien = {
  url: "ext://resource/123",
  description: "Voir la ressource 123",
  autresDetails: "Ces données apparaissent également dans le visualiseur JSON",
};

console.timeStamp(
  "Évènement avec Lien", // label
  performance.now(), // startTime (instant)
  undefined, // endTime (instant)
  "Tâches", // trackName
  "Mon Extension", // trackGroup
  "primary-light", // color
  donneeLien, // data (object)
);
```

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- La méthode statique {{DOMxRef("console/time_static", "console.time()")}}
- La méthode statique {{DOMxRef("console/timeLog_static", "console.timeLog()")}}
- La méthode statique {{DOMxRef("console/timeEnd_static", "console.timeEnd()")}}
- La méthode statique {{DOMxRef("performance/mark", "performance.mark()")}}
- La méthode statique {{DOMxRef("performance/measure", "performance.measure()")}}
- [L'API d'extensibilité des outils de développement de Chrome <sup>(angl.)</sup>](https://developer.chrome.com/docs/devtools/performance/extension#inject_your_data_with_consoletimestamp)
