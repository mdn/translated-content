---
title: 'SyntaxError: "use strict" not allowed in function with non-simple parameters'
slug: Web/JavaScript/Reference/Errors/Strict_non_simple_params
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;`"use strict"` not allowed in function&nbsp;» se produit lorsqu'une directive `"use strict"` est utilisée au début d'une fonction avec des {{JSxRef("Functions/Default_parameters", "paramètres par défaut", "", 1)}}, {{JSxRef("Functions/rest_parameters", "paramètres du reste", "", 1)}}, ou {{JSxRef("Operators/Destructuring", "paramètres décomposés", "", 1)}}.

## Message

```plain
SyntaxError: Illegal 'use strict' directive in function with non-simple parameter list (basé sur le moteur V8)
SyntaxError: "use strict" not allowed in function with default parameter (Firefox)
SyntaxError: "use strict" not allowed in function with rest parameter (Firefox)
SyntaxError: "use strict" not allowed in function with destructuring parameter (Firefox)
SyntaxError: 'use strict' directive not allowed inside a function with a non-simple parameter list. (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

Une directive `"use strict"` est écrite au début d'une fonction qui possède l'un des paramètres suivants&nbsp;:

- {{JSxRef("Functions/Default_parameters", "Paramètres par défaut", "", 1)}}
- {{JSxRef("Functions/rest_parameters", "Paramètres du reste", "", 1)}}
- {{JSxRef("Operators/Destructuring", "Paramètres décomposés", "", 1)}}

Une directive `"use strict"` n'est pas autorisée au début de telles fonctions selon la spécification ECMAScript.

## Exemples

### Déclarer une fonction

Dans ce cas, la fonction `somme` a pour paramètres par défaut `a=1` et `b=2`&nbsp;:

```js-nolint example-bad
function somme(a = 1, b = 2) {
  // SyntaxError: "use strict" not allowed in function with default parameter
  "use strict";
  return a + b;
}
```

Si la fonction doit être en [mode strict](/fr/docs/Web/JavaScript/Reference/Strict_mode), et que l'ensemble du script ou la fonction englobante peut également être en mode strict, vous pouvez déplacer la directive `"use strict"` en dehors de la fonction&nbsp;:

```js example-good
"use strict";
function somme(a = 1, b = 2) {
  return a + b;
}
```

### Expression de fonction

Une expression de fonction peut utiliser une autre solution de contournement&nbsp;:

```js-nolint example-bad
const somme = function somme([a, b]) {
  // SyntaxError: "use strict" not allowed in function with destructuring parameter
  "use strict";
  return a + b;
};
```

Ceci peut être converti en l'expression suivante&nbsp;:

```js example-good
const somme = (function () {
  "use strict";
  return function somme([a, b]) {
    return a + b;
  };
})();
```

### Fonction fléchée

Si une fonction fléchée doit accéder à la variable `this`, vous pouvez utiliser la fonction fléchée comme fonction englobante&nbsp;:

```js-nolint example-bad
const fonctionDeRappel = (...args) => {
  // SyntaxError: "use strict" not allowed in function with rest parameter
  "use strict";
  return this.run(args);
};
```

Ceci peut être converti en l'expression suivante&nbsp;:

```js example-good
const fonctionDeRappel = (() => {
  "use strict";
  return (...args) => this.run(args);
})();
```

## Voir aussi

- {{JSxRef("Strict_mode", "Le mode strict", "", 1)}}
- La déclaration {{JSxRef("Statements/function", "function")}}
- Le mot-clé {{JSxRef("Operators/function", "function")}}
- {{JSxRef("Functions/Default_parameters", "Les paramètres par défaut", "", 1)}}
- {{JSxRef("Functions/rest_parameters", "Les paramètres du reste", "", 1)}}
- {{JSxRef("Operators/Destructuring", "Les paramètres décomposés", "", 1)}}
