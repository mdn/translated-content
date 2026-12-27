---
title: if...else
slug: Web/JavaScript/Reference/Statements/if...else
l10n:
  sourceCommit: 439a8c053d3b2d4f3af60c06f567418eb8fc2f9a
---

L'instruction **`if...else`** exécute une instruction si une condition donnée est {{Glossary("truthy", "équivalente à vrai")}}. Si la condition est {{Glossary("falsy", "équivalente à faux")}}, une autre instruction dans la clause optionnelle `else` est exécutée.

{{InteractiveExample("Démonstration JavaScript&nbsp;: instruction if...else")}}

```js interactive-example
function testNum(a) {
  let result;
  if (a > 0) {
    result = "positif";
  } else {
    result = "PAS positif";
  }
  return result;
}

console.log(testNum(-5));
// Résultat attendu : "PAS positif"
```

## Syntaxe

```js-nolint
if (condition)
  statement1

// Avec une clause else
if (condition)
  statement1
else
  statement2
```

- `condition`
  - : Une expression qui est évaluée pour déterminer si elle est {{Glossary("truthy", "équivalente à vrai")}} ou {{Glossary("falsy", "équivalente à faux")}}.
- `statement1`
  - : L'instruction qui est exécutée si _condition_ est {{Glossary("truthy", "équivalente à vrai")}}. Il peut s'agir de n'importe quelle instruction, y compris d'autres instructions `if` imbriquées. Pour exécuter plusieurs instructions, utilisez un [bloc d'instructions (`{ /* … */ }`)](/fr/docs/Web/JavaScript/Reference/Statements/block) pour regrouper ces instructions. Pour n'exécuter aucune instruction, utilisez une [instruction vide](/fr/docs/Web/JavaScript/Reference/Statements/Empty).
- `statement2`
  - : L'instruction qui est exécutée si `condition` est {{Glossary("falsy", "équivalente à faux")}} et que la clause `else` existe. Il peut s'agir de n'importe quelle instruction, y compris des blocs d'instructions et d'autres instructions `if` imbriquées.

## Description

Plusieurs instructions `if...else` peuvent être imbriquées pour créer une clause `else if`. Notez qu'il n'existe pas de mot-clé `elseif` (en un seul mot) en JavaScript.

```js-nolint
if (condition1)
  statement1
else if (condition2)
  statement2
else if (condition3)
  statement3
// …
else
  statementN
```

Pour voir comment cela fonctionne, voici à quoi cela ressemble si l'imbrication est correctement indentée&nbsp;:

```js-nolint
if (condition1)
  statement1
else
  if (condition2)
    statement2
  else
    if (condition3)
      statement3
// …
```

Les conditions sont évaluées dans l'ordre jusqu'à ce que l'une d'entre elles soit évaluée à `true`. À ce moment-là, l'instruction associée est exécutée et le reste des clauses `else if` est ignoré.

Pour exécuter plusieurs instructions dans une clause, utilisez un bloc d'instructions (`{ /* ... */ }`) pour regrouper ces instructions.

```js-nolint
if (condition) {
  statements1
} else {
  statements2
}
```

Ne pas utiliser de blocs peut entraîner un comportement déroutant, surtout si le code est formaté manuellement. Par exemple&nbsp;:

```js-nolint example-bad
function verifierValeur(a, b) {
  if (a === 1)
    if (b === 2)
      console.log("a est 1 et b est 2");
  else
    console.log("a n'est pas 1");
}
```

Ce code semble innocent — cependant, l'exécution de `verifierValeur(1, 3)` affiche «&nbsp;a n'est pas 1&nbsp;». C'est dû au cas de [sinon suspendu <sup>(angl.)</sup>](https://en.wikipedia.org/wiki/Dangling_else), la clause `else` est connectée à la clause `if` la plus proche. Par conséquent, le code ci-dessus, avec une indentation correcte, ressemble à&nbsp;:

```js-nolint
function verifierValeur(a, b) {
  if (a === 1)
    if (b === 2)
      console.log("a est 1 et b est 2");
    else
      console.log("a n'est pas 1");
}
```

En général, il est recommandé d'utiliser toujours des blocs d'instructions, surtout dans le code impliquant des instructions `if` imbriquées.

```js example-good
function verifierValeur(a, b) {
  if (a === 1) {
    if (b === 2) {
      console.log("a est 1 et b est 2");
    }
  } else {
    console.log("a n'est pas 1");
  }
}
```

Ne confondez pas les valeurs booléennes primitives `true` et `false` avec la véracité ou la fausseté de l'objet {{JSxRef("Boolean")}}. Toute valeur qui n'est pas `false`, `undefined`, `null`, `0`, `-0`, `0n`, `NaN` ou la chaîne de caractères vide (`""`) est considérée comme {{Glossary("truthy", "équivalente à vraie")}} lorsqu'elle est utilisée comme condition. Cela inclut tout objet, y compris un objet Boolean dont la valeur est `false`.

Par exemple&nbsp;:

```js
const b = new Boolean(false);
if (b) {
  console.log("b est équivalente à vraie"); // "b est équivalente à vraie"
}
```

## Exemples

### Utiliser `if…else`

```js
if (caractereChiffre === caractereDe) {
  resultat += caractereVers;
  x++;
} else {
  resultat += caractereClair;
}
```

### Utiliser `else if`

Notez qu'il n'existe pas de syntaxe `elseif` en JavaScript. Cependant, vous pouvez l'écrire avec un espace entre `else` et `if`&nbsp;:

```js
if (x > 50) {
  /* faire quelque chose */
} else if (x > 5) {
  /* faire quelque chose */
} else {
  /* faire quelque chose */
}
```

### Utiliser une affectation comme condition

Vous ne devez presque jamais avoir un `if...else` avec une affectation comme `x = y` en tant que condition&nbsp;:

```js example-bad
if ((x = y)) {
  // …
}
```

Contrairement aux boucles {{JSxRef("while")}}, la condition n'est évaluée qu'une seule fois, donc l'affectation n'est effectuée qu'une seule fois. Le code ci-dessus est équivalent à&nbsp;:

```js example-good
x = y;
if (x) {
  // …
}
```

Ce qui est beaucoup plus clair. Cependant, dans le cas rare où vous vous retrouvez à vouloir faire quelque chose de ce genre, la documentation sur {{JSxRef("while")}} contient une section [Utiliser une affectation comme condition](/fr/docs/Web/JavaScript/Reference/Statements/while#utiliser_une_affectation_comme_condition) avec nos recommandations.

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- L'instruction {{JSxRef("block")}}
- L'instruction {{JSxRef("switch")}}
- [L'opérateur conditionnel (ternaire)](/fr/docs/Web/JavaScript/Reference/Operators/Conditional_operator)
