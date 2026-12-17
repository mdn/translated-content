---
title: "SyntaxError: missing : after property id"
slug: Web/JavaScript/Reference/Errors/Missing_colon_after_property_id
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;missing : after property id&nbsp;» se produit lorsqu'on crée des objets en utilisant la syntaxe [de l'initialisation d'objet](/fr/docs/Web/JavaScript/Reference/Operators/Object_initializer).
Un deux-points (`:`) sépare les clés et les valeurs des propriétés de l'objet. D'une manière ou d'une autre, ce deux-points est manquant ou mal placé.

## Message

```plain
SyntaxError: Invalid shorthand property initializer (basé sur le moteur V8)
SyntaxError: missing : after property id (Firefox)
SyntaxError: Unexpected token '='. Expected a ':' following the property name 'x'. (Safari)
SyntaxError: Unexpected token '+'. Expected an identifier as property name. (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

Lors de la création d'objets avec la syntaxe [de l'initialisation d'objet](/fr/docs/Web/JavaScript/Reference/Operators/Object_initializer), un deux-points (`:`) sépare les clés et les valeurs des propriétés de l'objet.

```js
const obj = { clePropriete: "valeur" };
```

## Exemples

### Deux-points et signe égal

Ce code échoue, car le signe égal ne peut pas être utilisé de cette manière dans cette syntaxe d'initialisation d'objet.

```js-nolint example-bad
const obj = { clePropriete = "valeur" };
// SyntaxError: missing : after property id
```

La bonne manière est d'utiliser un deux-points, ou d'utiliser des crochets pour assigner une nouvelle propriété après que l'objet a déjà été créé.

```js example-good
const obj = { clePropriete: "valeur" };
```

Ou d'une autre manière&nbsp;:

```js
const obj = {};
obj.clePropriete = "valeur";
```

### Propriétés calculées

Si vous créez une clé de propriété à partir d'une expression, vous devez utiliser des crochets.
Sinon, le nom de la propriété ne peut pas être calculé&nbsp;:

```js-nolint example-bad
const obj = { "tr"+"uc": "toto" };
// SyntaxError: missing : after property id
```

Mettez l'expression entre crochets `[]`&nbsp;:

```js example-good
const obj = { ["tr" + "uc"]: "toto" };
```

## Voir aussi

- [Initialisation d'objet](/fr/docs/Web/JavaScript/Reference/Operators/Object_initializer)
