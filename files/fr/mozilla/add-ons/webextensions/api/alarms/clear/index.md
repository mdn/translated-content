---
title: alarms.clear()
slug: Mozilla/Add-ons/WebExtensions/API/alarms/clear
---

Cette méthode supprime une alarme à partir du nom passé en argument. Il s'agit d'une fonction asynchrone qui retourne une promesse ({{JSxRef("Promise")}}).

## Syntaxe

```js
var clearAlarm = browser.alarms.clear(
  name, // string
);
```

### Paramètres

- `name` {{Optional_Inline}}
  - : `string`. Le nom de l'alarme à supprimer. Si le paramètre n'est pas fourni, c'est la chaîne de caractères vide "" qui est utilisée.

### Valeur de retour

Une promesse ({{JSxRef("Promise")}}) qui est tenue avec un booléen. Ce booléen vaut `true` si l'alarme a bien été effacée et `false` sinon.

## Exemples

```js
function onCleared(wasCleared) {
  console.log(wasCleared); // true/false
}

var clearAlarm = browser.alarms.clear("my-periodic-alarm");
clearAlarm.then(onCleared);
```

{{WebExtExamples}}

## Compatibilité des navigateurs

{{Compat}}

**Remerciements :**

Cette API est basée sur l'API Chromium [`chrome.alarms`](https://developer.chrome.com/docs/extensions/reference/api/alarms).
