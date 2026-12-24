---
title: break
slug: Web/JavaScript/Reference/Statements/break
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'instruction **`break`** permet de terminer la boucle en cours ou l'instruction {{JSxRef("switch")}} en cours et de passer le contrôle du programme à l'instruction suivant l'instruction terminée. Elle peut également être utilisée pour passer au-delà d'une [instruction étiquetée](/fr/docs/Web/JavaScript/Reference/Statements/label) lorsqu'elle est utilisée à l'intérieur de cette instruction étiquetée.

{{InteractiveExample("Démonstration JavaScript&nbsp;: l'instruction break")}}

```js interactive-example
let i = 0;

while (i < 6) {
  if (i === 3) {
    break;
  }
  i += 1;
}

console.log(i);
// Résultat attendu : 3
```

## Syntaxe

```js-nolint
break;
break label;
```

- `label` {{Optional_Inline}}
  - : L'identifiant associé à l'étiquette de l'instruction à interrompre. Si l'instruction `break` n'est pas imbriquée dans une boucle ou une instruction {{JSxRef("switch")}}, alors l'identifiant de l'étiquette est requis.

## Description

Lorsque l'instruction `break;` est rencontrée, le programme sort de l'instruction `switch` ou de la boucle la plus interne et continue l'exécution de l'instruction suivante.

Lorsque l'instruction `break label;` est rencontrée, le programme sort de l'instruction étiquetée avec `label` et continue l'exécution de l'instruction suivante. L'instruction `break` doit être imbriquée au sein de l'étiquette référencée. L'instruction étiquetée peut correspondre à n'importe quelle instruction (souvent un {{JSxRef("Statements/block", "bloc", "", 1)}} d'instructions)&nbsp;; il n'est pas nécessaire qu'il s'agisse d'une autre boucle.

Une instruction `break`, suivie ou non d'une étiquette, ne peut pas être utilisée au niveau supérieur d'un script, d'un module, du corps d'une fonction ou d'un [bloc d'initialisation statique](/fr/docs/Web/JavaScript/Reference/Classes/Static_initialization_blocks), même lorsque la fonction ou la classe est elle-même contenue dans une boucle.

## Exemples

### `break` dans une boucle `while`

La fonction suivante contient une instruction `break` qui termine la boucle {{JSxRef("while")}} lorsque `i` vaut 3, puis retourne la valeur `3 * x`.

```js
function testBreak(x) {
  let i = 0;

  while (i < 6) {
    if (i === 3) {
      break;
    }
    i += 1;
  }

  return i * x;
}
```

### `break` dans une instruction `switch`

Le code suivant contient une instruction `break` qui termine l'instruction {{JSxRef("switch")}} lorsqu'un cas est rencontré et que le code correspondant a été exécuté.

```js
const nourriture = "sushi";

switch (nourriture) {
  case "sushi":
    console.log("Le sushi est à l'origine du Japon.");
    break;
  case "pizza":
    console.log("La pizza est à l'origine de l'Italie.");
    break;
  default:
    console.log("Je n'ai jamais entendu parler de ce plat.");
    break;
}
```

### `break` dans des blocs étiquetés

Le code suivant utilise des instructions `break` avec des blocs étiquetés. En utilisant `break blocExterne`, le contrôle est transféré à la fin du bloc d'instructions marqué comme `blocExterne`.

```js
blocExterne: {
  blocInterne: {
    console.log("1");
    break blocExterne; // sort à la fois de blocInterne et blocExterne
    console.log(":-("); // ignoré
  }
  console.log("2"); // ignoré
}
```

### Instructions `break` qui ne sont pas syntaxiquement valides

Une instruction `break` doit être imbriquée dans toute étiquette qu'elle référence. Le code suivant utilise également des instructions `break` avec des blocs étiquetés, mais génère une erreur de syntaxe, car son instruction `break` fait référence à `bloc2` alors qu'elle n'est pas imbriquée dans `bloc2`.

```js-nolint example-bad
bloc1: {
  console.log("1");
  break bloc2; // SyntaxError: label not found
}

bloc2: {
  console.log("2");
}
```

Des erreurs de syntaxe sont également générées dans les exemples de code suivants qui utilisent des instructions `break` à l'intérieur de fonctions imbriquées dans une boucle, ou d'un bloc étiqueté dont les instructions `break` sont censées sortir.

```js-nolint example-bad
function testBreak(x) {
  let i = 0;

  while (i < 6) {
    if (i === 3) {
      (() => {
        break;
      })();
    }
    i += 1;
  }

  return i * x;
}

testBreak(1); // SyntaxError: Illegal break statement
```

```js-nolint example-bad
bloc1: {
  console.log("1");
  (() => {
    break bloc1; // SyntaxError: Undefined label 'bloc1'
  })();
}
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- L'instruction {{JSxRef("continue")}}
- {{JSxRef("Statements/label", "Étiquette", "", 1)}}
- L'instruction {{JSxRef("switch")}}
