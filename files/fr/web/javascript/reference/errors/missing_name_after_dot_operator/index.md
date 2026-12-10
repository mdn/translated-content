---
title: "SyntaxError: missing name after . operator"
slug: Web/JavaScript/Reference/Errors/Missing_name_after_dot_operator
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;missing name after . operator&nbsp;» se produit lorsqu'il y a un problème avec l'utilisation de l'opérateur point (`.`) pour [accéder aux propriétés](/fr/docs/Web/JavaScript/Reference/Operators/Property_accessors).

## Message

```plain
SyntaxError: missing name after . operator (Firefox)
SyntaxError: Unexpected token '['. Expected a property name after '.'. (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

L'opérateur point (`.`) est utilisé pour [accéder aux propriétés](/fr/docs/Web/JavaScript/Reference/Operators/Property_accessors).
Vous devez définir le nom de la propriété à laquelle vous souhaitez accéder.
Pour accéder à une propriété calculée, vous devez peut-être changer votre accès aux propriétés en utilisant des crochets au lieu du point. Cela vous permet de calculer une expression. Peut-être voulez-vous faire une concaténation à la place&nbsp;? Dans ce cas, un opérateur plus (`+`) est nécessaire. Veuillez consulter les exemples ci-dessous.

## Exemples

### Accéder à une propriété

[L'accesseur de propriété](/fr/docs/Web/JavaScript/Reference/Operators/Property_accessors) en JavaScript utilise soit le point (.) soit les crochets (`[]`), mais pas les deux. Les crochets permettent d'accéder à des propriétés calculées.

```js example-bad
const obj = { toto: { truc: "bidule", truc2: "bidule2" } };
const i = 2;

obj.[toto].[truc]
// SyntaxError: missing name after . operator

obj.toto."truc"+i;
// SyntaxError: missing name after . operator
```

Pour corriger ce fragment de code, vous devez accéder à l'objet de la manière suivante&nbsp;:

```js example-good
obj.toto.truc; // "bidule"
// ou autrement
obj["toto"]["truc"]; // "bidule"

// les propriétés calculées nécessitent des crochets
obj.toto["truc" + i]; // "bidule2"
// ou comme littéral de gabarit
obj.toto[`truc${i}`]; // "bidule2"
```

### Accéder à une propriété ou concaténer ?

Si vous venez d'un autre langage de programmation (comme {{Glossary("PHP")}}), il est également facile de confondre l'opérateur point (`.`) et l'opérateur de concaténation (`+`).

```js example-bad
console.log("Bonjour," . "le monde");

// SyntaxError: missing name after . operator
```

À la place, vous devez utiliser un signe plus pour la concaténation&nbsp;:

```js example-good
console.log("Bonjour," + "le monde");
```

## Voir aussi

- [Les accesseurs de propriété](/fr/docs/Web/JavaScript/Reference/Operators/Property_accessors)
