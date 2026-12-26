---
title: function
slug: Web/JavaScript/Reference/Statements/function
l10n:
  sourceCommit: 439a8c053d3b2d4f3af60c06f567418eb8fc2f9a
---

La déclaration **`function`** crée une {{Glossary("binding", "liaison")}} d'une nouvelle fonction à un nom donné.

Vous pouvez également définir des fonctions en utilisant [l'expression `function`](/fr/docs/Web/JavaScript/Reference/Operators/function).

{{InteractiveExample("Démonstration JavaScript&nbsp;: déclaration function", "shorter")}}

```js interactive-example
function calcRectArea(width, height) {
  return width * height;
}

console.log(calcRectArea(5, 6));
// Résultat attendu : 30
```

## Syntaxe

```js-nolint
function name(param0) {
  statements
}
function name(param0, param1) {
  statements
}
function name(param0, param1, /* …, */ paramN) {
  statements
}
```

### Paramètres

- `name`
  - : Le nom de la fonction.
- `param` {{Optional_Inline}}
  - : Le nom d'un paramètre formel pour la fonction. Le nombre maximum d'arguments varie selon les moteurs. Pour la syntaxe des paramètres, voir [la référence sur les fonctions](/fr/docs/Web/JavaScript/Guide/Functions#paramètres_des_fonctions).
- `statements` {{Optional_Inline}}
  - : Les instructions qui constituent le corps de la fonction.

## Description

Une déclaration `function` crée un objet {{JSxRef("Function")}}. Chaque fois qu'une fonction est appelée, elle retourne la valeur définie par la dernière instruction {{JSxRef("Statements/return", "return")}} exécutée, ou `undefined` si la fin du corps de la fonction est atteinte. Voir [les fonctions](/fr/docs/Web/JavaScript/Reference/Functions) pour des informations détaillées sur les fonctions.

Les déclarations `function` se comportent comme un mélange de {{JSxRef("var")}} et {{JSxRef("let")}}&nbsp;:

- Comme `let`, en mode strict, [les déclarations de fonction sont limitées au bloc le plus proche](#éclarer_une_fonction_au_niveau_de_bloc).
- Comme `let`, les déclarations de fonction au niveau supérieur d'un module ou à l'intérieur de blocs en mode strict ne peuvent pas être [redéclarées](#re-déclarations) par une autre déclaration.
- Comme `var`, les déclarations de fonction au niveau supérieur d'un script (strict ou non strict) deviennent des propriétés de {{JSxRef("globalThis")}}. Les déclarations de fonction au niveau supérieur d'un script ou du corps d'une fonction (strict ou non strict) peuvent être redéclarées par une autre `function` ou `var`.
- Comme les deux, les déclarations de fonction peuvent être réassignées, mais vous devez éviter de le faire.
- Contrairement aux deux, les déclarations de fonction sont [remontées](#remontée) avec leurs valeurs et peuvent être appelées n'importe où dans leur portée.

### Déclarer une fonction au niveau de bloc

> [!WARNING]
> Hors [mode strict](/fr/docs/Web/JavaScript/Reference/Strict_mode), les déclarations de fonction à l'intérieur des blocs se comportent de manière étrange. Ne déclarez des fonctions dans des blocs que si vous êtes en mode strict.

Les fonctions peuvent être déclarées de manière conditionnelle — c'est-à-dire qu'une déclaration de fonction peut être imbriquée dans une instruction [`if`](/fr/docs/Web/JavaScript/Reference/Statements/if...else). Cependant, en mode non strict, les résultats sont incohérents selon les implémentations.

```js
console.log(
  `Le nom 'toto' ${
    "toto" in globalThis ? "est" : "n'est pas"
  } global. typeof toto est ${typeof toto}`,
);
if (false) {
  function toto() {
    return 1;
  }
}

// Dans Chrome :
// Le nom 'toto' est global. typeof toto est undefined
//
// Dans Firefox :
// Le nom 'toto' est global. typeof toto est undefined
//
// Dans Safari :
// Le nom 'toto' est global. typeof toto est function
```

Le comportement de portée et de remontée ne change pas, que le corps de l'instruction `if` soit effectivement exécuté ou non.

```js
console.log(
  `Le nom 'toto' ${
    "toto" in globalThis ? "est" : "n'est pas"
  } global. typeof toto est ${typeof toto}`,
);
if (true) {
  function toto() {
    return 1;
  }
}

// Dans Chrome :
// Le nom 'toto' est global. typeof toto est undefined
//
// Dans Firefox :
// Le nom 'toto' est global. typeof toto est undefined
//
// Dans Safari :
// Le nom 'toto' est global. typeof toto est function
```

En [mode strict](/fr/docs/Web/JavaScript/Reference/Strict_mode), les déclarations de fonction au niveau du [bloc](/fr/docs/Web/JavaScript/Reference/Statements/block) sont limitées à ce bloc et sont remontées en haut du bloc.

```js
"use strict";

{
  toto(); // Affiche "toto"
  function toto() {
    console.log("toto");
  }
}

console.log(
  `Le nom 'toto' ${
    "toto" in globalThis ? "est" : "n'est pas"
  } global. typeof toto est ${typeof toto}`,
);
// Le nom 'toto' n'est pas global. typeof toto est undefined
```

### Remontée

Les déclarations de fonction en JavaScript sont {{Glossary("Hoisting", "remontées")}} en haut de la fonction englobante ou de la portée globale. Vous pouvez utiliser la fonction avant de l'avoir déclarée&nbsp;:

```js
remontee(); // Affiche "toto"

function remontee() {
  console.log("toto");
}
```

Notez que les [expressions de fonction](/fr/docs/Web/JavaScript/Reference/Operators/function) ne sont pas remontées&nbsp;:

```js
pasRemontee(); // TypeError: pasRemontee is not a function

var pasRemontee = function () {
  console.log("truc");
};
```

### Re-déclarations

La possibilité de re-déclarer une fonction `function` dans la même portée dépend de la portée dans laquelle elle est contenue.

Au niveau supérieur d'un script, les déclarations `function` se comportent comme `var` et peuvent être re-déclarées par une autre `function` ou `var` mais pas par {{JSxRef("Statements/let", "let")}}, {{JSxRef("Statements/const", "const")}}, ou {{JSxRef("Statements/class", "class")}}.

```js-nolint example-bad
function a(b) {}
function a(b, c) {}
console.log(a.length); // 2
let a = 2; // SyntaxError: Identifier 'a' has already been declared
```

Lorsque les déclarations `function` sont re-déclarées par `var`, l'initialisation de la déclaration `var` remplace toujours la valeur de la fonction, quelle que soit leur position relative. Cela s'explique par le fait que les déclarations de fonction sont remontées avant que tout initialisation ne soit évalué, donc l'initialisation vient ensuite et remplace la valeur.

```js
var a = 1;
function a() {}
console.log(a); // 1
```

Au niveau supérieur du corps d'une fonction, `function` se comporte également comme `var` et peut être re-déclarée ou avoir le même nom qu'un paramètre.

```js
function toto(a) {
  function a() {}
  console.log(typeof a);
}

toto(2); // Affiche "function"
```

Au niveau supérieur d'un module ou d'un bloc en mode strict, les déclarations `function` se comportent comme `let` et ne peuvent pas être re-déclarées par une autre déclaration.

```js-nolint example-bad
// Assumant que la source actuelle est un module
function toto() {}
function toto() {} // SyntaxError: Identifier 'toto' has already been declared
```

```js-nolint example-bad
"use strict";
{
  function toto() {}
  function toto() {} // SyntaxError: Identifier 'toto' has already been declared
}
```

Une déclaration `function` à l'intérieur d'un bloc `catch` ne peut pas avoir le même nom que l'identifiant lié au `catch`, même hors mode strict.

```js-nolint example-bad
try {
} catch (e) {
  function e() {} // SyntaxError: Identifier 'e' has already been declared
}
```

## Exemples

### Utiliser `function`

Le code suivant déclare une fonction qui retourne le montant total des ventes, lorsqu'on lui fournit le nombre d'unités vendues de trois produits.

```js
function calcVentes(uniteA, uniteB, uniteC) {
  return uniteA * 79 + uniteB * 129 + uniteC * 699;
}
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- Le guide [des fonctions](/fr/docs/Web/JavaScript/Guide/Functions)
- [Les fonctions](/fr/docs/Web/JavaScript/Reference/Functions)
- L'objet natif {{JSxRef("Function")}}
- [L'expression `function`](/fr/docs/Web/JavaScript/Reference/Operators/function)
- La déclaration {{JSxRef("Statements/function*", "function*")}}
- La déclaration {{JSxRef("Statements/async_function", "async function")}}
- La déclaration {{JSxRef("Statements/async_function*", "async function*")}}
