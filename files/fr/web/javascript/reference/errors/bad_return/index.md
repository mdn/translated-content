---
title: "SyntaxError: return not in function"
slug: Web/JavaScript/Reference/Errors/Bad_return
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;return not in function&nbsp;» se produit lorsqu'une instruction {{JSxRef("return")}} est appelée en dehors d'une [fonction](/fr/docs/Web/JavaScript/Guide/Functions).

## Message

```plain
SyntaxError: Illegal return statement (basé sur le moteur V8)
SyntaxError: return not in function (Firefox)
SyntaxError: Return statements are only valid inside functions. (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

Une instruction {{JSxRef("return")}} est appelée en dehors d'une [fonction](/fr/docs/Web/JavaScript/Guide/Functions). Il est possible que des accolades sont manquantes quelque part. L'instruction `return` doit être dans une fonction, car elle termine l'exécution de la fonction et définit une valeur à retourner à l'appelant de la fonction.

## Exemples

### Accolades manquantes

```js-nolint example-bad
function applaudir(score) {
  if (score === 147)
    return "Maximum !";
  }
  if (score > 100) {
    return "Centaine !";
  }
}

// SyntaxError: return not in function
```

Les accolades semblent correctes à première vue, mais ce code manque une `{` après la première instruction `if`. La version correcte est&nbsp;:

```js example-good
function applaudir(score) {
  if (score === 147) {
    return "Maximum !";
  }
  if (score > 100) {
    return "Centaine !";
  }
}
```

## Voir aussi

- L'instruction {{JSxRef("return")}}
