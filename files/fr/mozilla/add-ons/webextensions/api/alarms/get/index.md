---
title: alarms.get()
slug: Mozilla/Add-ons/WebExtensions/API/alarms/get
---

Cette méthode permet d'obtenir une alarme en fonction de son nom. Cette fonction est une fonction asynchrone qui retourne une promesse ({{JSxRef("Promise")}}).

## Syntaxe

```js
var getAlarm = browser.alarms.get(
  name, // optional string
);
```

### Paramètres

- `name` {{Optional_Inline}}
  - : `string`. Le nom de l'alarme qu'on souhaite récupérer. La valeur par défaut, utilisée si aucun argument n'est fournie, est la chaîne de caractères vide (`""`).

### Valeur de retour

Une promesse ({{JSxRef("Promise")}}) qui est tenue avec un objet {{WebExtAPIRef('alarms.Alarm', "Alarm")}}. Cette valeur correspond à l'alarme dont le nom correspond au paramètre `name`. Si aucune alarme ne correspond, la valeur retournée est `undefined`.

## Exemples

```js
function gotAlarm(alarm) {
  if (alarm) {
    console.log(alarm.name);
  }
}

var getAlarm = browser.alarms.get("my-periodic-alarm");
getAlarm.then(gotAlarm);
```

{{WebExtExamples}}

## Compatibilité des navigateurs

{{Compat}}

> [!NOTE]
>
> Cette API est basée sur l'API Chromium [`chrome.alarms`](https://developer.chrome.com/docs/extensions/reference/api/alarms).
