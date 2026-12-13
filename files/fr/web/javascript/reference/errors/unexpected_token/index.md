---
title: "SyntaxError: Unexpected token"
slug: Web/JavaScript/Reference/Errors/Unexpected_token
l10n:
  sourceCommit: 1474534461893381d54c502e655f334b5568e597
---

L'exception JavaScript «&nbsp;unexpected token&nbsp;» se produit lorsque l'analyseur ne voit pas un jeton qu'il reconnaît à la position donnée, donc il ne peut pas comprendre la structure du programme. Cela peut être une simple faute de frappe.

## Message

```plain
SyntaxError: Unexpected token ';' (basé sur le moteur V8)
SyntaxError: Unexpected identifier 'x' (basé sur le moteur V8)
SyntaxError: Unexpected number (basé sur le moteur V8)
SyntaxError: Unexpected string (basé sur le moteur V8)
SyntaxError: Unexpected regular expression (basé sur le moteur V8)
SyntaxError: Unexpected template string (basé sur le moteur V8)

SyntaxError: unexpected token: identifier (Firefox)
SyntaxError: expected expression, got "x" (Firefox)
SyntaxError: expected property name, got "x" (Firefox)
SyntaxError: expected target, got "x" (Firefox)
SyntaxError: expected meta, got "x" (Firefox)
SyntaxError: expected rest argument name, got "x" (Firefox)
SyntaxError: expected closing parenthesis, got "x" (Firefox)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

Un élément syntaxique spécifique est attendu, mais autre chose a été fourni. Cela peut être une simple faute de frappe.

## Exemples

### Expression attendue

Par exemple, lors du chaînage d'expressions, les virgules finales ne sont pas autorisées.

```js-nolint example-bad
for (let i = 0; i < 5,; ++i) {
  console.log(i);
}
// Uncaught SyntaxError: expected expression, got ';'
```

La correction consiste à omettre la virgule ou à ajouter une autre expression&nbsp;:

```js example-good
for (let i = 0; i < 5; ++i) {
  console.log(i);
}
```

### Parenthèses manquantes

Parfois, vous oubliez des parenthèses autour des instructions `if`&nbsp;:

```js-nolint example-bad
function round(n, upperBound, lowerBound) {
if (n > upperBound) || (n < lowerBound) { // Parenthèse manquante ici !
    throw new Error(`Number ${n} is more than ${upperBound} or less than ${lowerBound}`);
  } else if (n < (upperBound + lowerBound) / 2) {
    return lowerBound;
  } else {
    return upperBound;
  }
} // SyntaxError: expected expression, got '||'
```

Les parenthèses peuvent sembler correctes au premier abord, mais notez comment le `||` se trouve à l'extérieur des parenthèses. La correction consiste à mettre des parenthèses autour du `||`&nbsp;:

```js-nolint example-good
function round(n, upperBound, lowerBound) {
  if ((n > upperBound) || (n < lowerBound)) {
    throw new Error(
      `Le nombre ${n} est plus grand que ${upperBound} ou moins grand que ${lowerBound}`,
    );
  } else if (n < (upperBound + lowerBound) / 2) {
    return lowerBound;
  } else {
    return upperBound;
  }
}
```

### Une erreur de structure plus haut a perturbé le sens

Parfois, l'erreur est causée par des problèmes de structure qui ne se trouvent pas directement à l'emplacement de l'erreur, vous devez donc chercher autour pour détecter d'éventuelles erreurs. Par exemple, vous avez l'intention de déclarer une méthode d'un objet, mais vous l'avez déclarée comme une propriété à la place&nbsp;:

```js-nolint example-bad
const MonComposant = {
  mounted: {
    document.getElementById("app").classList.add("loaded");
  }
}
```

Le `.` après `document` est inattendu, car JavaScript analyse les `{}` comme un littéral d'objet au lieu d'un corps de fonction, donc il s'attend à un `:`. Le problème est résolu en déclarant `mounted` comme une fonction.

```js-nolint example-good
const MonComposant = {
  mounted() {
    document.getElementById("app").classList.add("loaded");
  }
}
```

## Voir aussi

- L'objet natif {{JSxRef("SyntaxError")}}
