---
title: "SyntaxError: continue must be inside loop"
slug: Web/JavaScript/Reference/Errors/Bad_continue
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;continue must be inside loop&nbsp;» se produit lorsqu'une instruction {{JSxRef("continue")}} n'est pas à l'intérieur d'une boucle.

## Message

```plain
SyntaxError: Illegal continue statement: no surrounding iteration statement (basé sur le moteur V8)
SyntaxError: Illegal continue statement: 'label' does not denote an iteration statement (basé sur le moteur V8)
SyntaxError: continue must be inside loop (Firefox)
SyntaxError: 'continue' is only valid inside a loop statement. (Safari)
SyntaxError: Cannot continue to the label 'label' as it is not targeting a loop. (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

Les instructions {{JSxRef("continue")}} peuvent être utilisées pour continuer une boucle, et les utiliser ailleurs constitue une erreur de syntaxe. Alternativement, vous pouvez fournir une [étiquette](/fr/docs/Web/JavaScript/Reference/Statements/label) à l'instruction `continue` pour continuer toute boucle portant cette étiquette — cependant, si l'étiquette ne fait pas référence à une instruction englobante, une autre erreur [<i lang="en">SyntaxError: label not found</i>](/fr/docs/Web/JavaScript/Reference/Errors/Label_not_found) est levée, et si l'étiquette fait référence à une instruction qui n'est pas une boucle, une erreur de syntaxe est toujours levée.

## Exemples

### Utiliser `continue` dans les fonctions de rappel

Si vous souhaitez passer à l'itération suivante dans une boucle {{JSxRef("Array/forEach", "forEach()")}}, utilisez {{JSxRef("return")}} à la place, ou convertissez-la en une boucle {{JSxRef("for...of")}}.

```js-nolint example-bad
tableau.forEach((valeur) => {
  if (valeur === 5) {
    continue; // SyntaxError: continue must be inside loop
  }
  // faire quelque chose avec valeur
});
```

```js example-good
tableau.forEach((valeur) => {
  if (valeur === 5) {
    return;
  }
  // faire quelque chose avec valeur
});
```

```js example-good
for (const valeur of tableau) {
  if (valeur === 5) {
    continue;
  }
  // faire quelque chose avec valeur
}
```

## Voir aussi

- L'instruction {{JSxRef("continue")}}
