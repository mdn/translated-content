---
title: "console : méthode statique time()"
short-title: time()
slug: Web/API/console/time_static
l10n:
  sourceCommit: e61741cfd9f4758eb36694246364ad58e1e8dc56
---

{{APIRef("Console API")}}{{AvailableInWorkers}}

La méthode statique **`console.time()`** démarre un chronomètre qui permet de mesurer la durée d'une opération. Chaque chronomètre peut être identifié avec un nom donné et on peut avoir jusqu'à 10 000 chronomètres simultanés sur une même page. Lorsqu'on appelle {{DOMxRef("console/timeEnd_static", "console.timeEnd()")}} avec le même nom, la durée associée depuis le démarrage du chronomètre correspondant s'affiche dans la console (exprimée en millisecondes).

Voir [Chronomètres](/fr/docs/Web/API/console#chronomètres) dans la documentation {{DOMxRef("console")}} pour plus de détails et d'exemples.

## Syntaxe

```js-nolint
console.time()
console.time(label)
```

### Paramètres

- `label` {{Optional_Inline}}
  - : Une chaîne de caractères représentant le nom à donner au nouveau chronomètre. Cela permet d'identifier le chronomètre&nbsp;; utilisez le même nom lors de l'appel à {{DOMxRef("console/timeEnd_static", "console.timeEnd()")}} pour arrêter le chronomètre et obtenir le temps écoulé affiché dans la console. Si omis, le libellé «&nbsp;default&nbsp;» est utilisé.

### Valeur de retour

Aucune ({{JSxRef("undefined")}}).

## Description

Les outils de développement peuvent également inclure l'intervalle entre `console.time()` et `console.timeEnd()` dans un enregistrement de performance. Ce comportement de profilage est séparé de la sortie de la console et n'est pas défini par l'API Console. Pour des entrées de chronométrage standard accessibles à JavaScript, utilisez {{DOMxRef("Performance.mark", "performance.mark()")}} et {{DOMxRef("Performance.measure", "performance.measure()")}}.

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- Voir {{DOMxRef("console/timeLog_static", "console.timeLog()")}} et {{DOMxRef("console/timeEnd_static", "console.timeEnd()")}} pour des exemples
- La méthode statique {{DOMxRef("console/timeStamp_static", "console.timeStamp()")}}
- La méthode statique {{DOMxRef("Performance.mark", "performance.mark()")}}
- La méthode statique {{DOMxRef("Performance.measure", "performance.measure()")}}
- [La documentation de Microsoft Edge pour `console.time()` <sup>(angl.)</sup>](https://learn.microsoft.com/en-us/microsoft-edge/devtools/console/api#time)
- [La documentation de Node.js pour `console.time()` <sup>(angl.)</sup>](https://nodejs.org/docs/latest/api/console.html#consoletimelabel)
- [La documentation de Google Chrome pour `console.time()` <sup>(angl.)</sup>](https://developer.chrome.com/docs/devtools/console/api/#time)
