---
title: Paramètres par défaut
slug: Web/JavaScript/Reference/Functions/Default_parameters
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

Les **paramètres par défaut** permettent d'initialiser des paramètres nommés avec des valeurs par défaut si aucune valeur ou `undefined` est passé.

{{InteractiveExample("Démonstration JavaScript&nbsp;: Les paramètres par défaut")}}

```js interactive-example
function multiply(a, b = 1) {
  return a * b;
}

console.log(multiply(5, 2));
// Résultat attendu : 10

console.log(multiply(5));
// Résultat attendu : 5
```

## Syntaxe

```js-nolint
function fnName(param1 = defaultValue1, /* …, */ paramN = defaultValueN) {
  // …
}
```

## Description

En JavaScript, les paramètres d'une fonction ont par défaut la valeur {{JSxRef("undefined")}}. Cependant, il est souvent utile de définir une autre valeur par défaut. C'est là que les paramètres par défaut peuvent être utiles.

Dans l'exemple suivant, si aucune valeur n'est fournie pour `b` lors de l'appel à `multiplier`, la valeur de `b` est `undefined` lors de l'évaluation de `a * b` et `multiplier` retourne `NaN`.

```js
function multiplier(a, b) {
  return a * b;
}

multiplier(5, 2); // 10
multiplier(5); // NaN !
```

Dans le passé, la stratégie générale pour définir des valeurs par défaut consistait à tester les valeurs des paramètres dans le corps de la fonction et à leur attribuer une valeur si elles étaient `undefined`. Dans l'exemple suivant, `b` est défini sur `1` si `multiplier` est appelé avec un seul argument&nbsp;:

```js
function multiplier(a, b) {
  b = typeof b !== "undefined" ? b : 1;
  return a * b;
}

multiplier(5, 2); // 10
multiplier(5); // 5
```

Avec les paramètres par défaut, les vérifications dans le corps de la fonction ne sont plus nécessaires. Désormais, vous pouvez attribuer `1` comme valeur par défaut pour `b` dans l'en-tête de la fonction&nbsp;:

```js
function multiplier(a, b = 1) {
  return a * b;
}

multiplier(5, 2); // 10
multiplier(5); // 5
multiplier(5, undefined); // 5
```

Les paramètres sont toujours définis de gauche à droite, écrasant les paramètres par défaut même s'il y a des paramètres ultérieurs sans valeurs par défaut.

```js
function f(x = 1, y) {
  return [x, y];
}

f(); // [1, undefined]
f(2); // [2, undefined]
```

> [!NOTE]
> Le premier paramètre par défaut et tous les paramètres qui le suivent ne contribuent pas à la valeur de [`length`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Function/length) de la fonction.

Les paramètres d'initialisation par défaut vivent dans leur propre portée, qui est un parent de la portée créée pour le corps de la fonction.

Cela signifie que les paramètres précédents peuvent être référencés dans l'initialisation des paramètres ultérieurs. Cependant, les fonctions et les variables déclarées dans le corps de la fonction ne peuvent pas être référencées à partir des initialisations de paramètres par défaut&nbsp;; tenter de le faire déclenche une {{JSxRef("ReferenceError")}} à l'exécution. Cela inclut également les variables déclarées avec {{JSxRef("var")}} dans le corps de la fonction.

Par exemple, la fonction suivante va lever une `ReferenceError` lorsqu'elle est invoquée, car la valeur par défaut du paramètre n'a pas accès à la portée enfant du corps de la fonction&nbsp;:

```js example-bad
function f(a = aller()) {
  function aller() {
    return ":P";
  }
}

f(); // ReferenceError: aller is not defined
```

Cette fonction affiche la valeur du _paramètre_ `a`, car la variable `var a` est remontée uniquement en haut de la portée créée pour le corps de la fonction, et non dans la portée parente créée pour la liste des paramètres, donc sa valeur n'est pas visible pour `b`.

```js example-bad
function f(a, b = () => console.log(a)) {
  var a = 1;
  b();
}

f(); // undefined
f(5); // 5
```

Le paramètre par défaut peut être n'importe quelle expression, mais vous ne pouvez pas utiliser {{JSxRef("Operators/await", "await")}} ou {{JSxRef("Operators/yield", "yield")}} qui suspendent l'évaluation de l'expression par défaut. Le paramètre doit être initialisé _synchroniquement_.

```js example-bad
async function f(a = await Promise.resolve(1)) {
  return a;
}
```

> [!NOTE]
> Comme le paramètre par défaut est évalué lorsque la fonction est appelée, et non lorsque la fonction est définie, la validité des opérateurs `await` et `yield` dépend de la fonction elle-même, et non de la fonction englobante. Par exemple, si la fonction actuelle n'est pas `async`, `await` est analysé comme un identifiant et suit les règles normales de [syntaxe des identifiants](/fr/docs/Web/JavaScript/Reference/Lexical_grammar#identifiants), même lorsque cette fonction est imbriquée dans une fonction `async`.

## Exemples

### Passer `undefined` ou d'autres valeurs équivalentes à `false`

Dans le deuxième appel de cet exemple, même si le premier argument est défini explicitement sur `undefined` (mais pas sur `null` ou d'autres valeurs {{Glossary("falsy", "équivalentes à faux")}}), la valeur de l'argument `nomb` reste la valeur par défaut.

```js
function test(nomb = 1) {
  console.log(typeof nomb);
}

test(); // 'number' (nomb est défini à 1)
test(undefined); // 'number' (nomb est défini à 1 également)

// test avec d'autres valeurs équivalentes à faux :
test(""); // 'string' (nomb est défini à '')
test(null); // 'object' (nomb est défini à null)
```

### Évaluation à l'appel

L'argument par défaut est évalué à _l'appel_. À la différence d'autres langages comme Python (par exemple), un nouvel objet est créé à chaque appel de la fonction.

```js
function ajouter(valeur, tableau = []) {
  tableau.push(valeur);
  return tableau;
}

ajouter(1); //[1]
ajouter(2); //[2], et non [1, 2]
```

Cela s'applique même aux fonctions et aux variables&nbsp;:

```js
function appelerQuelqueChose(chose = quelqueChose()) {
  return chose;
}

let nombreDeFoisAppelle = 0;
function quelqueChose() {
  nombreDeFoisAppelle += 1;
  return nombreDeFoisAppelle;
}

appelerQuelqueChose(); // 1
appelerQuelqueChose(); // 2
```

### Les paramètres antérieurs sont disponibles pour les paramètres par défaut ultérieurs

Les paramètres définis plus tôt (à gauche) sont disponibles pour les paramètres par défaut ultérieurs&nbsp;:

```js
function saluer(nom, salutation, message = `${salutation} ${nom}`) {
  return [nom, salutation, message];
}

saluer("David", "Salut"); // ["David", "Salut", "Salut David"]
saluer("David", "Salut", "Joyeux anniversaire !"); // ["David", "Salut", "Joyeux anniversaire !"]
```

Cette fonctionnalité peut être approximée ainsi, ce qui montre combien de cas limites sont traités&nbsp;:

```js
function aller() {
  return ":P";
}

function avecValeurParDefaut(
  a,
  b = 5,
  c = b,
  d = aller(),
  e = this,
  f = arguments,
  g = this.value,
) {
  return [a, b, c, d, e, f, g];
}

function sansValeurParDefaut(a, b, c, d, e, f, g) {
  switch (arguments.length) {
    case 0:
    case 1:
      b = 5;
    case 2:
      c = b;
    case 3:
      d = aller();
    case 4:
      e = this;
    case 5:
      f = arguments;
    case 6:
      g = this.value;
  }
  return [a, b, c, d, e, f, g];
}

avecValeurParDefaut.call({ value: "=^_^=" });
// [undefined, 5, 5, ":P", {value:"=^_^="}, arguments, "=^_^="]

sansValeurParDefaut.call({ value: "=^_^=" });
// [undefined, 5, 5, ":P", {value:"=^_^="}, arguments, "=^_^="]
```

### Affecter une valeur par défaut à un paramètre déstructuré

Vous pouvez utiliser l'affectation de valeur par défaut avec la syntaxe de [déstructuration](/fr/docs/Web/JavaScript/Reference/Operators/Destructuring).

Une façon courante de procéder consiste à définir un objet/tableau vide comme valeur par défaut du paramètre déstructuré, par exemple&nbsp;: `[x = 1, y = 2] = []`. Cela permet de ne rien passer à la fonction tout en préremplissant ces valeurs&nbsp;:

```js
function tableauPreRempli([x = 1, y = 2] = []) {
  return x + y;
}

tableauPreRempli(); // 3
tableauPreRempli([]); // 3
tableauPreRempli([2]); // 4
tableauPreRempli([2, 3]); // 5

// Cela fonctionne de la même manière pour les objets :
function objetPreRempli({ z = 3 } = {}) {
  return z;
}

objetPreRempli(); // 3
objetPreRempli({}); // 3
objetPreRempli({ z: 2 }); // 2
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- Le guide [des fonctions](/fr/docs/Web/JavaScript/Guide/Functions)
- [Les fonctions](/fr/docs/Web/JavaScript/Reference/Functions)
- [Les paramètres de reste](/fr/docs/Web/JavaScript/Reference/Functions/rest_parameters)
- [L'opérateur de coalescence des nuls (`??`)](/fr/docs/Web/JavaScript/Reference/Operators/Nullish_coalescing)
