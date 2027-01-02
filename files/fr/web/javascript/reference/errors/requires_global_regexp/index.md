---
title: "TypeError: matchAll/replaceAll must be called with a global RegExp"
slug: Web/JavaScript/Reference/Errors/Requires_global_RegExp
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;TypeError: matchAll/replaceAll must be called with a global RegExp&nbsp;» se produit lorsque la méthode {{JSxRef("String.prototype.matchAll()")}} ou {{JSxRef("String.prototype.replaceAll()")}} est utilisée avec un objet {{JSxRef("RegExp")}} qui n'a pas l'indicateur {{JSxRef("RegExp/global", "global")}} défini.

## Message

```plain
TypeError: String.prototype.matchAll called with a non-global RegExp argument (basé sur le moteur V8)
TypeError: String.prototype.replaceAll called with a non-global RegExp argument (basé sur le moteur V8)
TypeError: matchAll must be called with a global RegExp (Firefox)
TypeError: replaceAll must be called with a global RegExp (Firefox)
TypeError: String.prototype.matchAll argument must not be a non-global regular expression (Safari)
TypeError: String.prototype.replaceAll argument must not be a non-global regular expression (Safari)
```

## Type d'erreur

{{JSxRef("TypeError")}}.

## Quel est le problème ?

Les méthodes {{JSxRef("String.prototype.matchAll()")}} et {{JSxRef("String.prototype.replaceAll()")}} nécessitent un objet {{JSxRef("RegExp")}} avec l'indicateur {{JSxRef("RegExp/global", "global")}} défini. Cet indicateur indique que l'expression rationnelle peut correspondre à toutes les positions de la chaîne de caractères d'entrée, au lieu de s'arrêter à la première correspondance. Bien que l'indicateur `g` soit redondant lors de l'utilisation de ces méthodes (car ces méthodes effectuent toujours un remplacement global), il est néanmoins requis pour clarifier l'intention.

Il convient de noter que la validation de l'indicateur `g` est effectuée dans les méthodes `matchAll` et `replaceAll`. Si vous utilisez plutôt la méthode [`[Symbol.matchAll]()`](/fr/docs/Web/JavaScript/Reference/Global_Objects/RegExp/Symbol.matchAll) de `RegExp`, vous n'obtenez pas cette erreur, mais il n'y a qu'une seule correspondance.

## Exemples

### Cas invalides

```js example-bad
"abc".matchAll(/./); // TypeError
"abc".replaceAll(/./, "f"); // TypeError
```

### Cas valides

Si vous avez l'intention de faire une correspondance/un remplacement global&nbsp;: ajoutez soit l'indicateur `g`, soit construisez un nouvel objet `RegExp` avec l'indicateur `g`, si vous souhaitez conserver l'expression rationnelle originale inchangée.

```js example-good
[..."abc".matchAll(/./g)]; // [[ "a" ], [ "b" ], [ "c" ]]
"abc".replaceAll(/./g, "f"); // "fff"

const motifExistant = /./;
const nouveauMotif = new RegExp(
  motifExistant.source,
  `${motifExistant.flags}g`,
);
"abc".replaceAll(nouveauMotif, "f"); // "fff"
```

Si vous avez seulement l'intention de faire une correspondance/un remplacement unique&nbsp;: utilisez plutôt {{JSxRef("String.prototype.match()")}} ou {{JSxRef("String.prototype.replace()")}}. Vous pouvez également utiliser la méthode `[Symbol.matchAll]()` si vous voulez un itérateur comme celui retourné par `matchAll` qui ne contient qu'une seule correspondance, mais c'est très déroutant.

```js example-good
"abc".match(/./); // [ "a" ]
"abc".replace(/./, "f"); // "fbc"

[..././[Symbol.matchAll]("abc")]; // [[ "a" ]]
```

## Voir aussi

- La méthode {{JSxRef("String.prototype.matchAll()")}}
- La méthode {{JSxRef("String.prototype.replaceAll()")}}
- La propriété {{JSxRef("RegExp.prototype.global")}}
