---
title: 'TypeError: setting getter-only property "x"'
slug: Web/JavaScript/Reference/Errors/Getter_only
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;setting getter-only property&nbsp;» qui ne se produit qu'en [mode strict](/fr/docs/Web/JavaScript/Reference/Strict_mode) se produit lorsqu'on tente d'attribuer une nouvelle valeur à une propriété pour laquelle seul un [accesseur](/fr/docs/Web/JavaScript/Reference/Functions/get) est défini, ou lorsqu'on tente de définir une [propriété d'accesseur privée](/fr/docs/Web/JavaScript/Reference/Classes/Private_elements) qui ne dispose de manière similaire que d'un accesseur.

## Message

```plain
TypeError: Cannot set property x of #<Object> which has only a getter (basé sur le moteur V8)
TypeError: '#x' was defined without a setter (basé sur le moteur V8)
TypeError: setting getter-only property "x" (Firefox)
TypeError: Attempted to assign to readonly property. (Safari)
TypeError: Trying to access an undefined private setter (Safari)
```

## Type d'erreur

{{JSxRef("TypeError")}} en [mode strict](/fr/docs/Web/JavaScript/Reference/Strict_mode) seulement.

## Quel est le problème ?

Il y a une tentative d'attribuer une nouvelle valeur à une propriété pour laquelle seul un [accesseur](/fr/docs/Web/JavaScript/Reference/Functions/get) est défini.
Alors que c'est ignoré silencieusement en mode non strict, cela déclenche une {{JSxRef("TypeError")}} en [mode strict](/fr/docs/Web/JavaScript/Reference/Strict_mode). Les classes sont toujours en mode strict, donc l'affectation à un élément privé ne disposant que d'un accesseur déclenche toujours cette erreur.

## Exemples

### Propriété sans mutateur

L'exemple ci-dessous montre comment définir un accesseur pour une propriété.
Il ne définit pas de [mutateur](/fr/docs/Web/JavaScript/Reference/Functions/set), donc une tentative de définir la propriété `temperature` à `30` déclenche une `TypeError`. Pour plus de détails, consultez aussi la page {{JSxRef("Object.defineProperty()")}}.

```js example-bad
"use strict";

function Archiver() {
  const temperature = null;
  Object.defineProperty(this, "temperature", {
    get() {
      console.log("accesseur !");
      return temperature;
    },
  });
}

const arc = new Archiver();
arc.temperature; // 'accesseur !'

arc.temperature = 30;
// TypeError: setting getter-only property "temperature"
```

Pour corriger cette erreur, vous devez soit supprimer la ligne `arc.temperature = 30`, qui tente de définir la propriété température, soit implémenter un [mutateur](/fr/docs/Web/JavaScript/Reference/Functions/set) pour celle-ci, par exemple comme ceci&nbsp;:

```js example-good
"use strict";

function Archiver() {
  let temperature = null;
  const archive = [];

  Object.defineProperty(this, "temperature", {
    get() {
      console.log("accesseur !");
      return temperature;
    },
    set(valeur) {
      temperature = valeur;
      archive.push({ val: temperature });
    },
  });

  this.obtenirArchive = function () {
    return archive;
  };
}

const arc = new Archiver();
arc.temperature; // 'accesseur !'
arc.temperature = 11;
arc.temperature = 13;
arc.obtenirArchive(); // [{ val: 11 }, { val: 13 }]
```

## Voir aussi

- La méthode statique {{JSxRef("Object.defineProperty()")}}
- La méthode statique {{JSxRef("Object.defineProperties()")}}
