---
title: "SyntaxError: functions cannot be labelled"
slug: Web/JavaScript/Reference/Errors/Function_label
l10n:
  sourceCommit: 65692fd4d256d5647749b7c7005dcf53d425a533
---

L'exception JavaScript «&nbsp;functions cannot be labelled&nbsp;» se produit lorsqu'une déclaration de {{JSxRef("Statements/function", "function")}} possède une [étiquette](/fr/docs/Web/JavaScript/Reference/Statements/label) avant elle.

## Message

```plain
SyntaxError: In non-strict mode code, functions can only be declared at top level, inside a block, or as the body of an if statement. (basé sur le moteur V8)
SyntaxError: In strict mode code, functions can only be declared at top level or inside a block. (basé sur le moteur V8)
SyntaxError: Generators can only be declared at the top level or inside a block. (basé sur le moteur V8)
SyntaxError: Async functions can only be declared at the top level or inside a block. (basé sur le moteur V8)

SyntaxError: functions can only be labelled inside blocks (Firefox)
SyntaxError: functions cannot be labelled (Firefox)
SyntaxError: generator functions cannot be labelled (Firefox)
SyntaxError: async function declarations can't appear in single-statement context (Firefox)

SyntaxError: Unexpected keyword 'function'. Function declarations are only allowed inside block statements or at the top level of a program. (Safari)
SyntaxError: Function declarations are only allowed inside blocks or switch statements in strict mode. (Safari)
SyntaxError: Unexpected token '*'. Cannot use generator function declaration in single-statement context. (Safari)
SyntaxError: Unexpected keyword 'function'. Cannot use async function declaration in single-statement context. (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

Les déclarations de fonctions ne sont jamais censées avoir une étiquette, car les étiquettes ne doivent s'appliquer qu'aux instructions, et non aux déclarations. Il n'y a aucun moyen de réellement sauter à cette étiquette. Cependant, en raison de certaines règles de syntaxe héritées de JavaScript, la condition d'erreur est un peu plus compliquée qu'il ne le faut&nbsp;:

- En [mode strict](/fr/docs/Web/JavaScript/Reference/Strict_mode), les déclarations de fonctions ne sont jamais autorisées à avoir une étiquette.
- En mode non strict, les déclarations de fonctions sont autorisées à avoir une étiquette, mais pas lorsque la fonction est la seule instruction d'une instruction `if` (ce qui est lui-même une fonctionnalité obsolète).
- Les fonctions asynchrones, les fonctions génératrices et les fonctions génératrices asynchrones ne sont jamais autorisées à avoir une étiquette.

Le message d'erreur peut indiquer quelque chose comme «&nbsp;emplacement invalide pour qu'une déclaration de fonction apparaisse&nbsp;», car lorsque l'analyseur voit une étiquette, il s'attend à ce qu'une instruction suive, et une déclaration de fonction n'est pas une instruction. Cela dépend de la perspective de l'erreur, à savoir si une étiquette ne peut pas être suivie d'une fonction, ou si une fonction ne peut pas être précédée d'une étiquette.

## Exemples

### Littéral d'objet mal interprété

Bien qu'il soit possible que vous vous attendiez réellement à ce que l'étiquette fasse _quelque chose_ du genre d'être une cible de saut, généralement vous n'aviez pas l'intention qu'elle soit une étiquette. Le cas le plus courant est que vous voulez en fait qu'elle soit une clé de propriété dans un littéral d'objet&nbsp;:

```js-nolint example-bad
const creerObj = () => {
  salutation: function salutation() { // SyntaxError: functions cannot be labelled
    console.log("Bonjour");
  }
};
```

Ici, `{...}` n'est en fait pas un littéral d'objet, mais est plutôt le corps de bloc de la [fonction fléchée](/fr/docs/Web/JavaScript/Reference/Functions/Arrow_functions), donc `salutation:` devient une étiquette. Pour corriger cela, vous devez entourer le littéral d'objet de parenthèses&nbsp;:

```js-nolint example-good
const creerObj = () => ({
  salutation: function salutation() {
    console.log("Bonjour");
  },
});
```

Vous pouvez également vouloir utiliser la [syntaxe des méthodes](/fr/docs/Web/JavaScript/Reference/Functions/Method_definitions) pour les littéraux d'objet, ce qui évite ce piège&nbsp;:

```js example-good
const creerObj = () => ({
  salutation() {
    console.log("Bonjour");
  },
});
```

## Voir aussi

- [L'instruction étiquetée](/fr/docs/Web/JavaScript/Reference/Statements/label)
- La déclaration {{JSxRef("Statements/function", "function")}}
- [Le mode strict](/fr/docs/Web/JavaScript/Reference/Strict_mode)
- [Les fonctionnalités obsolètes et dépréciées](/fr/docs/Web/JavaScript/Reference/Deprecated_and_obsolete_features)
