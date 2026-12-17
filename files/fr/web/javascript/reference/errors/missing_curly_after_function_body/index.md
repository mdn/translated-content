---
title: "SyntaxError: missing } after function body"
slug: Web/JavaScript/Reference/Errors/Missing_curly_after_function_body
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;missing } after function body&nbsp;» se produit lorsqu'il y a une erreur de syntaxe lors de la création d'une fonction quelque part. Vérifiez que toutes les accolades et parenthèses fermantes sont dans le bon ordre.

## Message

```plain
SyntaxError: missing } after function body (Firefox)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

Il y a une erreur de syntaxe près d'une création de fonction. Dans ce cas, il est préférable de vérifier que les parenthèses et accolades fermantes sont bien présentes et dans le bon ordre. Indenter et formater le code peut vous aider à vous y retrouver parmi les éventuels différents niveaux d'imbrication.

## Exemples

### Oubli d'une accolade fermante

Souvent, il y a une accolade manquante dans le code de votre fonction&nbsp;:

```js-nolint example-bad
function charge() {
  if (ensoleille) {
    utiliserPanneauSolaire();
  } else {
    faireUnePromenadeAVelo();
}
```

La forme correcte est&nbsp;:

```js example-good
function charge() {
  if (ensoleille) {
    utiliserPanneauSolaire();
  } else {
    faireUnePromenadeAVelo();
  }
}
```

Cela peut être plus obscur lors de l'utilisation de {{Glossary("IIFE", "IIFEs")}} ou d'autres constructions qui utilisent beaucoup de parenthèses et d'accolades, par exemple.

```js-nolint example-bad
(function () {
  if (Math.random() < 0.01) {
    faireQuelqueChose();
  }
)();
```

Souvent, indenter différemment ou vérifier l'indentation permet de repérer ces erreurs.

```js example-good
(function () {
  if (Math.random() < 0.01) {
    faireQuelqueChose();
  }
})();
```

## Voir aussi

- Le guide [des fonctions](/fr/docs/Web/JavaScript/Guide/Functions)
