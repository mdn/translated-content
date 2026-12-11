---
title: 'TypeError: "x" is read-only'
slug: Web/JavaScript/Reference/Errors/Read-only
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript [en mode strict](/fr/docs/Web/JavaScript/Reference/Strict_mode) seulement «&nbsp;is read-only&nbsp;» se produit lorsqu'une variable globale ou une propriété d'objet à laquelle une valeur est affectée est une propriété en lecture seule.

## Message

```plain
TypeError: Cannot assign to read only property 'x' of #<Object> (basé sur le moteur V8)
TypeError: "x" is read-only (Firefox)
TypeError: Attempted to assign to readonly property. (Safari)
```

## Type d'erreur

{{JSxRef("TypeError")}} en [mode strict](/fr/docs/Web/JavaScript/Reference/Strict_mode) seulement.

## Quel est le problème ?

La variable globale ou la propriété de l'objet à laquelle on a tenté d'affecter une valeur est en lecture seule.
(Techniquement, il s'agit d'une [propriété de donnée en lecture seule](/fr/docs/Web/JavaScript/Reference/Global_Objects/Object/defineProperty#attribut_writable).)

Cette erreur ne se produit qu'avec [le mode strict](/fr/docs/Web/JavaScript/Reference/Strict_mode). En
mode non strict, l'affectation est ignorée silencieusement.

## Exemples

### Cas invalides

Les propriétés en lecture seule ne sont pas très courantes, mais elles peuvent être créées en utilisant {{JSxRef("Object.defineProperty()")}} ou {{JSxRef("Object.freeze()")}}.

```js example-bad
"use strict";
const obj = Object.freeze({ name: "Elsa", score: 157 });
obj.score = 0; // TypeError

("use strict");
Object.defineProperty(this, "LUNG_COUNT", { value: 2, writable: false });
LUNG_COUNT = 3; // TypeError

("use strict");
const tableauGele = Object.freeze([0, 1, 2]);
tableauGele[0]++; // TypeError
```

Il existe également quelques propriétés natives JavaScript en lecture seule. Peut-être avez-vous essayé de redéfinir une constante mathématique.

```js example-bad
"use strict";
Math.PI = 4; // TypeError
```

Désolé, vous ne pouvez pas faire ça.

La variable globale `undefined` est également en lecture seule. On ne peut donc pas faire disparaître la fameuse erreur «&nbsp;<i lang="en">undefined is not a function</i>&nbsp;» avec ce code&nbsp;:

```js example-bad
"use strict";
undefined = function () {}; // TypeError: "undefined" is read-only
```

### Cas valides

```js example-good
"use strict";
let obj = Object.freeze({ name: "Score", points: 157 });
obj = { name: obj.name, points: 0 }; // remplace l'objet par un nouvel objet fonctionne
```

## Voir aussi

- La méthode statique {{JSxRef("Object.defineProperty()")}}
- La méthode statique {{JSxRef("Object.freeze()")}}
