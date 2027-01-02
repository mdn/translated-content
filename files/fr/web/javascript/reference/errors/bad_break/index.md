---
title: "SyntaxError: unlabeled break must be inside loop or switch"
slug: Web/JavaScript/Reference/Errors/Bad_break
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;unlabeled break must be inside loop or switch&nbsp;» se produit lorsqu'une instruction {{JSxRef("break")}} n'est pas à l'intérieur d'une boucle ou d'une instruction {{JSxRef("switch")}}.

## Message

```plain
SyntaxError: Illegal break statement (basé sur le moteur V8)
SyntaxError: unlabeled break must be inside loop or switch (Firefox)
SyntaxError: 'break' is only valid inside a switch or loop statement. (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

Les instructions {{JSxRef("break")}} peuvent être utilisées pour sortir d'une boucle ou d'une instruction `switch`, et les utiliser ailleurs constitue une erreur de syntaxe. Alternativement, vous pouvez fournir une [étiquette](/fr/docs/Web/JavaScript/Reference/Statements/label) à l'instruction `break` pour sortir de toute instruction portant cette étiquette — cependant, si l'étiquette ne fait pas référence à une instruction englobante, une autre erreur [<i lang="en">SyntaxError: label not found</i>](/fr/docs/Web/JavaScript/Reference/Errors/Label_not_found) est levée.

## Exemples

### `break` non syntaxique

`break` ne peut pas être utilisé en dehors d'un `switch` ou d'une boucle.

```js-nolint example-bad
let score = 0;

function incrementer() {
  if (score === 100)
    break; // SyntaxError: unlabeled break must be inside loop or switch
  }
  score++;
}
```

Peut-être qu'au lieu de `break`, vous souhaitez utiliser {{JSxRef("return")}} pour terminer prématurément une fonction.

```js example-good
let score = 0;

function incrementer() {
  if (score === 100) {
    return;
  }
  score++;
}
```

### Utiliser `break` dans les fonctions de rappel

`break` ne peut pas être utilisé dans les fonctions de rappel, même si la fonction de rappel est appelée depuis une boucle.

```js-nolint example-bad
let indiceContenu = 0;
const matrice = [
  [1, 2, 3],
  [4, 5, 6],
  [7, 8, 9],
];

while (indiceContenu < matrice.length) {
  matrice[indiceContenu].forEach((valeur) => {
    if (valeur === 5) {
      break; // SyntaxError: unlabeled break must be inside loop or switch
    }
  });
  indiceContenu++;
}
```

À la place, modifiez le code pour que le `break` soit utilisé en dehors de la fonction de rappel.

```js example-good
let indiceContenu = 0;
const matrice = [
  [1, 2, 3],
  [4, 5, 6],
  [7, 8, 9],
];

externe: while (indiceContenu < matrice.length) {
  for (const valeur of matrice[indiceContenu]) {
    if (valeur === 5) {
      break externe;
    }
  }
  indiceContenu++;
}
```

```js example-good
let indiceContenu = 0;
const matrice = [
  [1, 2, 3],
  [4, 5, 6],
  [7, 8, 9],
];

while (indiceContenu < matrice.length) {
  if (matrice[indiceContenu].includes(5)) {
    break;
  }
  indiceContenu++;
}
```

Il n'y a aucun moyen de terminer prématurément une boucle {{JSxRef("Array/forEach", "forEach()")}}. Vous pouvez utiliser {{JSxRef("Array/some", "some()")}} à la place, ou la convertir en une boucle {{JSxRef("Statements/for...of", "for...of")}}.

```js-nolint example-bad
tableau.forEach((valeur) => {
  if (valeur === 5) {
    break; // SyntaxError: unlabeled break must be inside loop or switch
  }
  // faire quelque chose avec valeur
});
```

```js example-good
tableau.some((valeur) => {
  if (valeur === 5) {
    return true;
  }
  // faire quelque chose avec valeur
  return false;
});
```

```js example-good
for (const valeur of tableau) {
  if (valeur === 5) {
    break;
  }
  // faire quelque chose avec valeur
}
```

## Voir aussi

- La déclaration {{JSxRef("break")}}
