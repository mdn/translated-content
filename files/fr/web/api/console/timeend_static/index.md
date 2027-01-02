---
title: "console : méthode statique timeEnd()"
short-title: timeEnd()
slug: Web/API/console/timeEnd_static
l10n:
  sourceCommit: e61741cfd9f4758eb36694246364ad58e1e8dc56
---

{{APIRef("Console API")}}{{AvailableInWorkers}}

La méthode statique **`console.timeEnd()`** arrête un chronomètre qui a démarré à l'aide de {{DOMxRef("console/time_static", "console.time()")}}.

Voir [Chronomètres](/fr/docs/Web/API/console#chronomètres) dans la documentation pour plus de détails et d'exemples.

## Syntaxe

```js-nolint
console.timeEnd()
console.timeEnd(label)
```

### Paramètres

- `label` {{Optional_Inline}}
  - : Une chaîne de caractères représentant le nom du chronomètre à arrêter. Une fois arrêté, le temps écoulé est automatiquement affiché dans la console avec une indication que le chronomètre est terminé. Si omis, le libellé «&nbsp;default&nbsp;» est utilisé.

### Valeur de retour

Aucune ({{JSxRef("undefined")}}).

## Description

Les outils de développement peuvent également inclure l'intervalle entre `console.time()` et `console.timeEnd()` dans un enregistrement de performance. Ce comportement de profilage est séparé de la sortie de la console et n'est pas défini par l'API Console. Pour des entrées de chronométrage standard accessibles à JavaScript, utilisez {{DOMxRef("Performance.mark", "performance.mark()")}} et {{DOMxRef("Performance.measure", "performance.measure()")}}.

## Exemples

```js
console.time("temps de réponse");
alert("Cliquez pour continuer");
console.timeLog("temps de réponse");
alert("Faire un tas d'autres choses…");
console.timeEnd("temps de réponse");
```

La sortie de l'exemple ci-dessus montre le temps pris par l'utilisateur·ice pour fermer la première boîte d'alerte, suivi du temps cumulé qu'il a fallu pour que l'utilisateur·ice ferme les deux alertes&nbsp;:

![Rendu d'un chronomètre dans la console Firefox](timer_output.png)

Notez que le nom du chronomètre est affiché lorsque la valeur du chronomètre est enregistrée à l'aide de `console.timeLog()` et à nouveau lorsqu'il est arrêté. De plus, l'appel à `console.timeEnd()` comporte l'information supplémentaire, «&nbsp;chronomètre arrêté&nbsp;» pour indiquer clairement que le chronomètre ne suit plus le temps.

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- Voir {{DOMxRef("console/timeLog_static", "console.timeLog()")}} pour plus d'exemples
- La méthode statique {{DOMxRef("console/time_static", "console.time()")}}
- La méthode statique {{DOMxRef("console/timeStamp_static", "console.timeStamp()")}}
- La méthode statique {{DOMxRef("Performance.mark", "performance.mark()")}}
- La méthode statique {{DOMxRef("Performance.measure", "performance.measure()")}}
- [La documentation de Microsoft Edge pour `console.timeEnd()` <sup>(angl.)</sup>](https://learn.microsoft.com/en-us/microsoft-edge/devtools/console/api#timeend)
- [La documentation de Node.js pour `console.timeEnd()` <sup>(angl.)</sup>](https://nodejs.org/docs/latest/api/console.html#consoletimeendlabel)
- [La documentation de Google Chrome pour `console.timeEnd()` <sup>(angl.)</sup>](https://developer.chrome.com/docs/devtools/console/api/#timeend)
