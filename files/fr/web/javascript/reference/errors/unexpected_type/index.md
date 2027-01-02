---
title: 'TypeError: "x" is (not) "y"'
slug: Web/JavaScript/Reference/Errors/Unexpected_type
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;_x_ is (not) _y_&nbsp;» se produit lorsqu'un type inattendu est rencontré. Le plus souvent, il s'agit de valeurs {{JSxRef("undefined")}} ou {{JSxRef("null")}} inattendues.

## Message

```plain
TypeError: Cannot read properties of undefined (reading 'x') (basé sur le moteur V8)
TypeError: "x" is undefined (Firefox)
TypeError: "undefined" is not an object (Firefox)
TypeError: undefined is not an object (evaluating 'obj.x') (Safari)

TypeError: "x" is not a symbol (basé sur le moteur V8 & Firefox)
TypeError: Symbol.keyFor requires that the first argument be a symbol (Safari)
```

## Type d'erreur

{{JSxRef("TypeError")}}.

## Quel est le problème ?

Un type inattendu a été rencontré. Cela se produit la plupart du temps avec les valeurs {{JSxRef("undefined")}} ou {{JSxRef("null")}}.

De plus, certaines méthodes, comme {{JSxRef("Object.create()")}} ou {{JSxRef("Symbol.keyFor()")}}, nécessitent un type spécifique, qui doit être fourni.

## Exemples

### Cas invalides

Vous ne pouvez pas invoquer une méthode sur une variable `undefined` ou `null`.

```js example-bad
const toto = undefined;
toto.substring(1); // TypeError: toto is undefined

const toto2 = null;
toto2.substring(1); // TypeError: toto2 is null
```

Certaines méthodes peuvent nécessiter un type spécifique.

```js example-bad
const toto = {};
Symbol.keyFor(toto); // TypeError: toto is not a symbol

const toto2 = "bar";
Object.create(toto2); // TypeError: "toto2" is not an object or null
```

### Corriger le problème

Pour corriger les erreurs liées aux valeurs `undefined` ou `null`, vous pouvez d'abord tester si la valeur est `undefined` ou `null`.

```js example-good
if (toto !== undefined && toto !== null) {
  // Maintenant, nous savons que toto est défini, nous pouvons continuer en toute sécurité.
}
```

Ou, si vous êtes sûr que `toto` n'est pas une autre valeur {{Glossary("Falsy", "équivalente à faux")}} comme `""` ou `0`, ou si le filtrage de ces cas n'est pas un problème, vous pouvez simplement tester sa véracité.

```js example-good
if (toto) {
  // Maintenant, nous savons que toto est équivalent à vrai, il n'est donc pas nécessairement null/undefined.
}
```

## Voir aussi

- La valeur {{JSxRef("undefined")}}
- La valeur {{JSxRef("null")}}
