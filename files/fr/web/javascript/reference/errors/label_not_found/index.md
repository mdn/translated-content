---
title: "SyntaxError: label not found"
slug: Web/JavaScript/Reference/Errors/Label_not_found
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;label not found&nbsp;» se produit lorsqu'une instruction {{JSxRef("Statements/break", "break")}} ou {{JSxRef("Statements/continue", "continue")}} fait référence à une étiquette qui n'existe sur aucune instruction contenant l'instruction `break` ou `continue`.

## Message

```plain
SyntaxError: Undefined label 'label' (basé sur le moteur V8)
SyntaxError: label not found (Firefox)
SyntaxError: Cannot use the undeclared label 'label'. (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

En JavaScript, les [étiquettes](/fr/docs/Web/JavaScript/Reference/Statements/label) sont très limitées&nbsp;: vous ne pouvez les utiliser qu'avec les instructions {{JSxRef("Statements/break", "break")}} et {{JSxRef("Statements/continue", "continue")}}, et vous ne pouvez sauter vers elles qu'à partir d'une instruction contenue dans l'instruction étiquetée. Vous ne pouvez pas sauter vers cette étiquette depuis n'importe où dans le programme.

## Exemples

### Saut syntaxiquement incorrect

Vous ne pouvez pas utiliser les étiquettes comme `goto`.

```js-nolint example-bad
start: console.log("Bonjour, le monde !");
console.log("Faites-le encore");
break start;
```

À la place, vous pouvez uniquement utiliser les étiquettes pour améliorer la sémantique normale des instructions `break` et `continue`.

```js example-good
start: {
  console.log("Bonjour, le monde !");
  if (Math.random() > 0.5) {
    break start;
  }
  console.log("Je suis peut-être journalisé");
}
```

## Voir aussi

- [Instruction étiquetée](/fr/docs/Web/JavaScript/Reference/Statements/label)
