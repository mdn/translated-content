---
title: "Warning: unreachable code after return statement"
slug: Web/JavaScript/Reference/Errors/Stmt_after_return
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'avertissement JavaScript «&nbsp;unreachable code after return statement&nbsp;» se produit lorsqu'une expression est utilisée après une instruction {{JSxRef("return")}}, ou lorsqu'une instruction `return` sans point-virgule est utilisée mais qu'une expression suit directement.

## Message

```
Warning: unreachable code after return statement (Firefox)
```

## Type d'erreur

Avertissement.

## Quel est le problème ?

Du code inaccessible après une instruction de retour peut se produire dans les situations suivantes&nbsp;:

- Lorsqu'une expression est utilisée après une instruction {{JSxRef("return")}}, ou
- lorsqu'une instruction de retour sans point-virgule est utilisée mais qu'une expression suit directement.

Lorsqu'une expression existe après une instruction `return` valide, un avertissement est donné pour indiquer que le code après l'instruction `return` est inaccessible, ce qui signifie qu'il ne peut jamais être exécuté.

Pourquoi dois-je mettre des points-virgules après les instructions `return`&nbsp;? Dans le cas des instructions `return` sans point-virgule, il peut être difficile de savoir si le·la développeur·euse a l'intention de retourner l'expression sur la ligne suivante, ou d'arrêter l'exécution et de retourner. L'avertissement indique qu'il y a une ambiguïté dans la façon dont l'instruction `return` est écrite.

Les avertissements ne sont pas affichés pour les instructions `return` sans point-virgule si ces instructions les suivent&nbsp;:

- {{JSxRef("throw")}}
- {{JSxRef("break")}}
- {{JSxRef("var")}}
- {{JSxRef("Statements/function", "function")}}

## Exemples

### Cas invalides

```js-nolint example-bad
function f() {
  let x = 3;
  x += 4;
  return x;   // return sort immédiatement de la fonction
  x -= 3;     // alors cette ligne n'est jamais exécutée ; elle est inaccessible
}

function g() {
  return     // ceci est traité comme `return;`
    3 + 4;   // donc la fonction retourne, et cette ligne n'est jamais atteinte
}
```

### Cas valides

```js-nolint example-good
function f() {
  let x = 3;
  x += 4;
  x -= 3;
  return x; // OK : le return est après toutes les autres instructions
}

function g() {
  return 3 + 4 // OK : un return sans point-virgule avec une expression sur la même ligne
}
```

## Voir aussi

- [Insertion automatique de point-virgule](/fr/docs/Web/JavaScript/Reference/Lexical_grammar#insertion_automatique_de_points-virgule)
