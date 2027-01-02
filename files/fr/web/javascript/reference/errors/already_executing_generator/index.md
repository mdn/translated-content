---
title: "TypeError: already executing generator"
slug: Web/JavaScript/Reference/Errors/Already_executing_generator
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;TypeError: already executing generator&nbsp;» se produit lorsqu'un [générateur](/fr/docs/Web/JavaScript/Reference/Global_Objects/Generator) est poursuivi en utilisant l'une de ses méthodes (comme {{JSxRef("Generator/next", "next()")}}) alors que le corps de la fonction génératrice est en cours d'exécution.

## Message

```plain
TypeError: Generator is already running (basé sur le moteur V8)
TypeError: already executing generator (Firefox)
TypeError: Generator is executing (Safari)
```

## Type d'erreur

{{JSxRef("TypeError")}}.

## Quel est le problème ?

Les méthodes d'un générateur, {{JSxRef("Generator/next", "next()")}}, {{JSxRef("Generator/return", "return()")}} et {{JSxRef("Generator/throw", "throw()")}}, sont destinées à poursuivre l'exécution d'une fonction génératrice lorsqu'elle est suspendue après une expression `yield` ou avant la première instruction. Si un appel à l'une de ces méthodes est effectué pendant l'exécution de la fonction génératrice, l'erreur est levée. Si vous souhaitez retourner ou lancer une exception dans la fonction génératrice, utilisez respectivement l'instruction {{JSxRef("Statements/return", "return")}} ou l'instruction {{JSxRef("Statements/throw", "throw")}}.

## Exemples

```js example-bad
let it;
function* obtenirNombres(temps) {
  if (temps <= 0) {
    it.throw(new Error("les temps doivent être supérieurs à 0"));
  }
  for (let i = 0; i < temps; i++) {
    yield i;
  }
}
it = obtenirNombres(3);
it.next();
```

```js example-good
let it;
function* obtenirNombres(temps) {
  if (temps <= 0) {
    throw new Error("les temps doivent être supérieurs à 0");
  }
  for (let i = 0; i < temps; i++) {
    yield i;
  }
}
it = obtenirNombres(3);
it.next(); // { value: 0, done: false }
```

## Voir aussi

- [Itérateurs et générateurs](/fr/docs/Web/JavaScript/Guide/Iterators_and_generators)
- [Protocoles d'itération](/fr/docs/Web/JavaScript/Reference/Iteration_protocols)
- La déclaration {{JSxRef("Statements/function*", "function*")}}
- L'objet natif {{JSxRef("Generator")}}
