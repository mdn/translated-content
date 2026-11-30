---
title: "console : méthode statique timeLog()"
short-title: timeLog()
slug: Web/API/console/timeLog_static
l10n:
  sourceCommit: d0e6d8d712a33b9d3c7a9fb9a8ba85d4dd1b7002
---

{{APIRef("Console API")}}{{AvailableInWorkers}}

La méthode statique **`console.timeLog()`** affiche la valeur courante du chronomètre précédemment démarré par un appel à {{DOMxRef("console/time_static", "console.time()")}}.

## Syntaxe

```js-nolint
console.timeLog()
console.timeLog(label)
console.timeLog(label, val1)
console.timeLog(label, val1, /* …, */ valN)
```

### Paramètres

- `label` {{Optional_Inline}}
  - : Le nom du chronomètre dont on souhaite afficher la mesure dans la console. Si cet argument est absent, c'est le libellé «&nbsp;default&nbsp;» qui est utilisé.
- `valN` {{Optional_Inline}}
  - : Des valeurs additionnelles à afficher dans la console après la mesure temporelle.

### Valeur de retour

Aucune ({{JSxRef("undefined")}}).

## Description

La méthode `console.timeLog()` journalise la valeur courante d'un chronomètre.

La méthode peut recevoir le nom d'un chronomètre. Cela essaie de journaliser la valeur d'un chronomètre créé avec ce nom lors d'un appel précédent à {{DOMxRef("console/time_static", "console.time()")}}&nbsp;:

```js
console.time("réticulation des spleens");
reticulerLesSpleens();
console.timeLog("réticulation des spleens");
// réticulation des spleens : 650ms
```

Si le nom du chronomètre est omis, alors le chronomètre est nommé `"default"`&nbsp;:

```js
console.time();
reticulerLesSpleens();
console.timeLog();
// default : 780ms
```

```js
console.time("default");
reticulerLesSpleens();
console.timeLog();
// default : 780ms
```

Si aucun chronomètre correspondant n'existe, `console.timeLog()` affiche un avertissement comme suit&nbsp;:

```plain
Le minuteur « nom du chronomètre » n'existe pas.
```

Vous pouvez également fournir des valeurs supplémentaires, à afficher après la durée&nbsp;:

```js
console.time();
reticulerLesSpleens();
console.timeLog("default", "Bonjour", "le monde");
// default : 780ms Bonjour le monde
```

Voir [Chronomètres](/fr/docs/Web/API/console#chronomètres) dans la documentation pour plus de détails et d'exemples.

## Exemples

```js
console.time("temps de réponse");
alert("Cliquez pour continuer");
console.timeLog("temps de réponse");
alert("Faire un tas d'autres choses…");
console.timeEnd("temps de réponse");
```

Le résultat de l'exemple ci-dessus montre le temps mis par l'utilisateur·ice pour fermer la première boîte d'alerte, suivi du temps cumulé mis par l'utilisateur·ice pour fermer les deux alertes&nbsp;:

```plain
temps de réponse : 1287 ms
temps de réponse : 2808 ms - chronomètre arrêté
```

Notez que le nom du chronomètre s'affiche lorsque la valeur du chronomètre est journalisée avec `console.timeLog()` et de nouveau lorsqu'il est arrêté. De plus, l'appel à `console.timeEnd()` contient l'information supplémentaire, «&nbsp;chronomètre arrêté&nbsp;» pour qu'il soit évident que le chronomètre ne mesure plus le temps.

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- La méthode statique {{DOMxRef("console/time_static", "console.time()")}}
- Voir {{DOMxRef("console/timeEnd_static", "console.timeEnd()")}} pour des exemples supplémentaires
- [La documentation de Node.js pour `console.timeLog()` <sup>(angl.)</sup>](https://nodejs.org/docs/latest/api/console.html#consoletimeloglabel-data)
