---
title: "SyntaxError: missing ] after element list"
slug: Web/JavaScript/Reference/Errors/Missing_bracket_after_list
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;missing ] after element list&nbsp;» se produit lorsqu'il y a une erreur dans la syntaxe de l'initialisation de tableau quelque part. Il manque probablement un crochet fermant (`]`) ou une virgule (`,`).

## Message

```plain
SyntaxError: missing ] after element list (Firefox)
SyntaxError: Unexpected token ';'. Expected either a closing ']' or a ',' following an array element. (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

Il y a une erreur dans la syntaxe de l'initialisation de tableau quelque part. Il manque probablement un crochet fermant (`]`) ou une virgule (`,`).

## Exemples

### Initialisation de tableau incomplète

```js-nolint example-bad
const liste = [1, 2,

const instruments = [
  "Ukulélé",
  "Guitare",
  "Piano",
};

const donnees = [{ toto: "truc" } { truc: "toto" }];
```

La forme correcte est&nbsp;:

```js example-good
const liste = [1, 2];

const instruments = ["Ukulélé", "Guitare", "Piano"];

const donnees = [{ toto: "truc" }, { truc: "toto" }];
```

## Voir aussi

- L'objet natif {{JSxRef("Array")}}
