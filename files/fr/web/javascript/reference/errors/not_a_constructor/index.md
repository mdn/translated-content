---
title: 'TypeError: "x" is not a constructor'
slug: Web/JavaScript/Reference/Errors/Not_a_constructor
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;is not a constructor&nbsp;» se produit lorsqu'il y a eu une tentative d'utiliser un objet ou une variable comme constructeur, mais que cet objet ou cette variable n'est pas un constructeur.

## Message

```plain
TypeError: x is not a constructor (basé sur le moteur V8 & Firefox & Safari)
```

## Type d'erreur

{{JSxRef("TypeError")}}.

## Quel est le problème ?

Il y a une tentative d'utiliser un objet ou une variable comme constructeur, mais cet objet ou cette variable n'est pas un constructeur. Consultez le [constructeur](/fr/docs/Glossary/Constructor) ou [l'opérateur `new`](/fr/docs/Web/JavaScript/Reference/Operators/new) pour obtenir plus d'informations sur ce qu'est un constructeur.

Il existe de nombreux objets natifs, comme {{JSxRef("String")}} ou {{JSxRef("Array")}}, qui peuvent être construits en utilisant `new`. Cependant, certains objets natifs ne le peuvent pas et leurs propriétés et méthodes sont statiques. Les objets intégrés standard de JavaScript suivants ne sont pas des constructeurs&nbsp;: {{JSxRef("Math")}}, {{JSxRef("JSON")}}, {{JSxRef("Symbol")}}, {{JSxRef("Reflect")}}, {{JSxRef("Intl")}}, {{JSxRef("Atomics")}}.

Les [fonctions génératrices](/fr/docs/Web/JavaScript/Reference/Statements/function*) ne peuvent pas non plus être utilisées comme constructeurs.

## Exemples

### Cas invalides

```js example-bad
const Voiture = 1;
new Voiture();
// TypeError: Voiture is not a constructor

new Math();
// TypeError: Math is not a constructor

new Symbol();
// TypeError: Symbol is not a constructor

function* f() {}
const obj = new f();
// TypeError: f is not a constructor
```

### Constructeur de voiture

Supposons que vous voulez créer un type d'objet pour les voitures. Vous voulez que ce type d'objet soit appelé `Voiture`, et vous voulez qu'il ait des propriétés pour la marque, le modèle et l'année.
Pour ce faire, vous écrivez la fonction suivante&nbsp;:

```js
function Voiture(marque, modele, annee) {
  this.marque = marque;
  this.modele = modele;
  this.annee = annee;
}
```

Maintenant, vous pouvez créer un objet appelé `maVoiture` comme suit&nbsp;:

```js
const maVoiture = new Voiture("Eagle", "Talon TSi", 1993);
```

### Dans les promesses

Lors du retour d'une promesse immédiatement résolue ou immédiatement rompue, vous n'avez pas besoin de créer un `new Promise(...)` et d'agir dessus. Utilisez plutôt les [méthodes statiques <sup>(angl.)</sup>](<https://en.wikipedia.org/wiki/Method_(computer_programming)#Static_methods>) {{JSxRef("Promise.resolve()")}} ou {{JSxRef("Promise.reject()")}}.

Ce n'est pas autorisé (le constructeur {{JSxRef("Promise/Promise", "Promise()")}} n'est pas appelé correctement) et cela lève une exception `TypeError: this is not a constructor`&nbsp;:

```js example-bad
function fn() {
  return new Promise.resolve(true);
}
```

Ceci est autorisé, mais inutilement long&nbsp;:

```js
function fn() {
  return new Promise((resolve, reject) => {
    resolve(true);
  });
}
```

Au lieu de cela, retournez la méthode statique&nbsp;:

```js example-good
function resolveAlways() {
  return Promise.resolve(true);
}

function rejectAlways() {
  return Promise.reject(new Error());
}
```

## Voir aussi

- L'entrée de glossaire {{Glossary("constructor")}}
- L'opérateur {{JSxRef("new")}}
