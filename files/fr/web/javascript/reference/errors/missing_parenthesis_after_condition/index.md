---
title: "SyntaxError: missing ) after condition"
slug: Web/JavaScript/Reference/Errors/Missing_parenthesis_after_condition
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;missing ) after condition&nbsp;» se produit lorsqu'il y a une erreur dans la manière dont une condition {{JSxRef("Statements/if...else", "if")}} est écrite. Elle doit apparaître entre parenthèses après le mot-clé `if`.

## Message

```plain
SyntaxError: missing ) after condition (Firefox)
SyntaxError: Unexpected token '{'. Expected ')' to end an 'if' condition. (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

C'est une erreur dans la manière dont une condition {{JSxRef("Statements/if...else", "if")}} est écrite. Dans tout langage de programmation, le code doit prendre des décisions et exécuter des actions en fonction des différentes entrées. L'instruction `if` exécute une instruction si une condition définie est vraie. En JavaScript, cette condition doit apparaître entre parenthèses après le mot-clé `if`, comme ceci&nbsp;:

```js
if (condition) {
  // faire quelque chose si la condition est vraie
}
```

## Exemples

### Parenthèse manquante

Il s'agit peut-être simplement d'une coquille et il suffit alors de vérifier attentivement toutes les parenthèses dans votre code.

```js example-bad
if (3 > Math.PI {
  console.log("Pardon ?");
}

// SyntaxError: missing ) after condition
```

Pour corriger ce fragment de code, on ajoute une parenthèse pour fermer la condition.

```js example-good
if (3 > Math.PI) {
  console.log("Pardon ?");
}
```

### Mot-clé `is` mal utilisé

Si vous avez l'habitude d'utiliser un autre langage de programmation, il est également facile d'ajouter des mots-clés qui n'ont pas le même sens ou qui n'ont aucun sens en JavaScript.

```js-nolint example-bad
if (done is true) {
 console.log("nous avons fini !");
}

// SyntaxError: missing ) after condition
```

À la place, vous devez utiliser un [opérateur de comparaison](/fr/docs/Web/JavaScript/Reference/Operators) correct.
Par exemple&nbsp;:

```js
if (done === true) {
  console.log("nous avons fini !");
}
```

Ou mieux encore&nbsp;:

```js example-good
if (done) {
  console.log("nous avons fini !");
}
```

## Voir aussi

- L'instruction {{JSxRef("Statements/if...else", "if...else")}}
- [Les opérateurs relationnels](/fr/docs/Web/JavaScript/Reference/Operators#opérateurs_relationnels)
- [Apprendre&nbsp;: Prendre des décisions dans votre code — les structures conditionnelles](/fr/docs/Learn_web_development/Core/Scripting/Conditionals)
