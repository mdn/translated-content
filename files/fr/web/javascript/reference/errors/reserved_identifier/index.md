---
title: 'SyntaxError: "x" is a reserved identifier'
slug: Web/JavaScript/Reference/Errors/Reserved_identifier
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;_variable_ is a reserved identifier&nbsp;» se produit lorsque des [mots-clés réservés](/fr/docs/Web/JavaScript/Reference/Lexical_grammar#mots-clés) sont utilisés comme identifiants.

## Message

```plain
SyntaxError: Unexpected reserved word (basé sur le moteur V8)
SyntaxError: implements is a reserved identifier (Firefox)
SyntaxError: Cannot use the reserved word 'implements' as a variable name. (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

Les [mots-clés réservés](/fr/docs/Web/JavaScript/Reference/Lexical_grammar#mots-clés) lèvent une exception lorsque vous les utilisez comme identifiants. JavaScript réserve ces mots-clés en mode strict et en mode laxiste&nbsp;:

- `enum`

Ce qui suit n'est réservé que lorsqu'il se trouve dans du code en mode strict&nbsp;:

- `implements`
- `interface`
- {{JSxRef("let")}}
- `package`
- `private`
- `protected`
- `public`
- `static`

## Exemples

### Mots-clés réservés en modes strict et non-strict

L'identifiant `enum` est généralement réservé.

```js-nolint example-bad
const enum = { RED: 0, GREEN: 1, BLUE: 2 };
// SyntaxError: enum is a reserved identifier
```

Dans le code en mode strict, d'autres identifiants sont réservés.

```js-nolint example-bad
"use strict";
const package = ["patates", "riz", "frites"];
// SyntaxError: package is a reserved identifier
```

Vous devez renommer ces variables.

```js example-good
const enumCouleurs = { RED: 0, GREEN: 1, BLUE: 2 };
const liste = ["patates", "riz", "frites"];
```

### Mettre à jour les anciens navigateurs

Si vous utilisez un ancien navigateur qui n'implémente pas encore {{JSxRef("let")}} ou {{JSxRef("Statements/class", "class")}}, par exemple, vous devez mettre à jour vers une version plus récente du navigateur qui prend en charge ces nouvelles fonctionnalités du langage.

```js
"use strict";
class DocArchiver {}

// SyntaxError: class is a reserved identifier
// (lève une exception dans les anciens navigateurs uniquement,
// par exemple Firefox 44 et les versions antérieures)
```

## Voir aussi

- [La grammaire lexicale](/fr/docs/Web/JavaScript/Reference/Lexical_grammar)
