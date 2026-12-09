---
title: "SyntaxError: identifier starts immediately after numeric literal"
slug: Web/JavaScript/Reference/Errors/Identifier_after_number
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;identifier starts immediately after numeric literal&nbsp;» se produit lorsqu'un identifiant commence par un chiffre. Les identifiants ne peuvent commencer que par une lettre, un tiret bas (`_`) ou un signe dollar (`$`).

## Message

```plain
SyntaxError: Invalid or unexpected token (basé sur le moteur V8)
SyntaxError: identifier starts immediately after numeric literal (Firefox)
SyntaxError: No identifiers allowed directly after numeric literal (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

Les noms qu'on donne aux variables, appelés {{Glossary("Identifier", "identifiants")}}, doivent respecter certaines règles, que votre code doit suivre&nbsp;!

Un identifiant JavaScript doit commencer par une lettre, un tiret bas (`_`) ou un signe dollar (`$`).
Il ne peut pas commencer par un chiffre&nbsp;! Seuls les caractères suivants peuvent être des chiffres (0-9).

## Exemples

### Noms de variables commençant par des littéraux numériques

Les noms de variables ne peuvent pas commencer par un chiffre en JavaScript. Le code suivant échoue&nbsp;:

```js-nolint example-bad
const 1vie = "toto";
// SyntaxError: identifier starts immediately after numeric literal

const toto = 1vie;
// SyntaxError: identifier starts immediately after numeric literal
```

Vous devez renommer votre variable pour éviter le chiffre initial.

```js example-good
const vie1 = "toto";
const toto = vie1;
```

En JavaScript, il existe une particularité syntaxique lors de l'appel de propriétés ou de méthodes sur des nombres. Si vous voulez appeler une méthode sur un entier, vous ne pouvez pas utiliser immédiatement un point après le nombre, car le point est interprété comme le début d'une fraction décimale, ce qui amène l'analyseur à voir le nom de la méthode comme un identifiant immédiatement après un littéral numérique. Pour éviter cela, vous devez soit entourer le nombre de parenthèses, soit utiliser un double point, où le premier point est un point décimal pour le littéral numérique et le second point est l'accesseur de propriété.

```js-nolint example-bad
alert(typeof 1.toString())
// SyntaxError: identifier starts immediately after numeric literal
```

Les façons correctes d'appeler des méthodes sur des nombres&nbsp;:

```js-nolint example-good
// Entourer le nombre de parenthèses
alert(typeof (1).toString());

// Ajouter un point supplémentaire pour le littéral numérique
alert(typeof 2..toString());

// Utiliser des crochets
alert(typeof 3["toString"]());
```

## Voir aussi

- [La grammaire lexicale](/fr/docs/Web/JavaScript/Reference/Lexical_grammar)
- Le guide [des types et de la grammaire](/fr/docs/Web/JavaScript/Guide/Grammar_and_types)
