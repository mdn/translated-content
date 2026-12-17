---
title: L'expression d'appel de fonction
slug: Web/JavaScript/Reference/Operators/Function_call
l10n:
  sourceCommit: b251b9bd2932d837806d743051b60aeab778d0f1
---

L'expression **d'appel de fonction** évalue le corps d'une fonction en utilisant les arguments donnés et retourne le résultat.

{{InteractiveExample("Démonstration JavaScript&nbsp;: l'expression d'appel de fonction", "shorter")}}

```js interactive-example
function getRectArea(width, height) {
  return width * height;
}

console.log(getRectArea(3, 4));
// Résultat attendu : 12
```

## Syntaxe

```js-nolint
fn()
fn(arg1)
fn(arg1, arg2)
fn(arg1, arg2, /* …, */ argN)
```

### Paramètres

- `fn`
  - : Une expression avec [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 17 (accès et appel) ou plus. Le résultat doit être une fonction appelable. Il s'agit généralement d'un identifiant, d'un [accesseur de propriété](/fr/docs/Web/JavaScript/Reference/Operators/Property_accessors), ou d'une expression littérale de fonction (le modèle {{Glossary("IIFE")}}).
- `arg1`, …, `argN` {{Optional_Inline}}
  - : Chaque argument peut être un [argument de décomposition](/fr/docs/Web/JavaScript/Reference/Operators/Spread_syntax) ou une expression avec [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 2 (affectation) ou plus.

### Valeur de retour

- Si la fonction est une fonction normale, tout son corps est évalué. L'expression d'appel évalue à sa valeur de retour, ou {{JSxRef("undefined")}} si la fin du corps de la fonction est atteinte sans rencontrer d'instruction {{JSxRef("return")}}.
- Si la fonction est une [fonction asynchrone](/fr/docs/Web/JavaScript/Reference/Statements/async_function), son corps est évalué jusqu'à la première expression {{JSxRef("await")}} ou jusqu'à la fin de la fonction. L'expression d'appel évalue à une {{JSxRef("Promise")}} en attente si un `await` est rencontré, ou à une promesse [résolue](/fr/docs/Web/JavaScript/Reference/Global_Objects/Promise#description) avec la valeur de retour si la fonction se termine sans rencontrer `await`.
- Si la fonction est une [fonction génératrice](/fr/docs/Web/JavaScript/Reference/Statements/function*), l'expression d'appel évalue à un nouvel objet {{JSxRef("Generator")}}. Le corps de la fonction commence à s'exécuter lors du premier appel à la méthode {{JSxRef("Generator/next", "next()")}} du générateur.
- Si la fonction est une [fonction génératrice asynchrone](/fr/docs/Web/JavaScript/Reference/Statements/async_function*), l'expression d'appel évalue à un nouvel objet {{JSxRef("AsyncGenerator")}}. Le corps de la fonction commence à s'exécuter lors du premier appel à la méthode {{JSxRef("AsyncGenerator/next", "next()")}} du générateur, qui retourne une promesse pour le prochain résultat de l'itérateur.

### Exceptions

- {{JSxRef("TypeError")}}
  - : Levée si `fn` n'est pas appelable, ce qui inclut les cas où ce n'est pas une fonction (`typeof fn !== "function"`), c'est une [classe](/fr/docs/Web/JavaScript/Reference/Classes), ou elle lance une exception de manière inconditionnelle lorsqu'elle est appelée (comme {{JSxRef("Map/Map", "Map()")}}, qui doit être construite avec {{JSxRef("new")}} à la place).

L'expression d'appel propage également les erreurs non interceptées provenant de l'évaluation du corps de la fonction&nbsp;:

- Si la fonction est une fonction normale, les erreurs non interceptées lancées depuis le corps de la fonction deviennent des erreurs de l'expression d'appel.
- Si la fonction est une fonction asynchrone, les erreurs non interceptées font que la promesse retournée rompt.
- Si la fonction est une fonction génératrice, les erreurs non interceptées deviennent des erreurs de la méthode `next()`.
- Si la fonction est une fonction génératrice asynchrone, les erreurs non interceptées font que la promesse retournée par la méthode `next()` rompt.

## Description

Lors de l'évaluation d'un appel de fonction, l'expression `fn` est évaluée en premier, puis chaque expression d'argument dans l'ordre, en développant les arguments de propagation lorsqu'ils sont rencontrés. Ce n'est que lorsque toutes les expressions sont évaluées qu'il vérifie si `fn` est appelable. Par exemple&nbsp;:

```js
1(console.log("Salut")); // Journalise "Salut"
// Uncaught TypeError: 1 is not a function
```

Bien que `1` ne soit pas appelable, l'effet secondaire de l'argument est toujours généré.

Cela contraste avec le [chaînage optionnel](/fr/docs/Web/JavaScript/Reference/Operators/Optional_chaining), qui n'évalue pas les arguments si `fn` est déjà `null` ou `undefined`.

```js
null?.(console.log("Salut")); // Rien n'est journalisé
```

La liste des arguments peut ne pas correspondre aux [paramètres](/fr/docs/Web/JavaScript/Reference/Functions#function_parameters) que la fonction a déclaré accepter. Si moins d'arguments sont fournis que ce que la fonction attend, ces paramètres obtiennent la valeur `undefined`. Si plus d'arguments sont fournis, ils sont toujours évalués et sont accessibles à l'intérieur de la fonction par l'objet {{JSxRef("Functions/arguments", "arguments")}}.

Les arguments sont toujours [_passés par valeur_ <sup>(angl.)</sup>](https://en.wikipedia.org/wiki/Evaluation_strategy#Call_by_value) et jamais [_passés par référence_ <sup>(angl.)</sup>](https://en.wikipedia.org/wiki/Evaluation_strategy#Call_by_reference). Cela signifie que si une fonction réaffecte un paramètre, la valeur ne change pas en dehors de la fonction. Plus précisément, les arguments objets sont [_passés par partage_ <sup>(angl.)</sup>](https://en.wikipedia.org/wiki/Evaluation_strategy#Call_by_sharing), ce qui signifie que si les propriétés de l'objet sont modifiées, le changement a un impact à l'extérieur de la fonction. Voir le [guide des fonctions](/fr/docs/Web/JavaScript/Reference/Functions#passer_des_arguments) pour plus d'informations.

L'expression d'appel fournit le contexte {{JSxRef("this")}} au corps de la fonction. Le contexte `this` est établi en utilisant un [accesseur de propriété](/fr/docs/Web/JavaScript/Reference/Operators/Property_accessors) (éventuellement entre parenthèses). Par exemple, dans `[].push(1);`, `[].push` est la valeur de la fonction qui est appelée, tandis que `[]` est la valeur de `this`.

## Exemples

### Appeler une fonction normale

Les fonctions normales retournent directement des valeurs JavaScript (qui peuvent être `undefined`).

```js
function completes(a, b) {
  console.log(a, b);
}

function returns(a, b) {
  return a + b;
}

function throws(a, b) {
  throw new Error(`${a} et ${b}`);
}

console.log(completes(1, 2)); // Journalise 1 2 ; retourne undefined
console.log(returns(3, 4)); // 7
console.log(throws(5, 6)); // Erreur : 5 et 6
```

### Appeler une fonction asynchrone

Les fonctions asynchrones retournent des objets {{JSxRef("Promise")}}.

```js
async function awaits(a, b) {
  console.log("awaits() commence");
  await new Promise((resolve) => setTimeout(resolve, 10));
  return a + b;
}

async function returns(a, b) {
  console.log("returns() commence");
  return a + b;
}

async function throws(a, b) {
  console.log("throws() commence");
  throw new Error(`${a} et ${b}`);
}

awaits(1, 2).then(console.log);
returns(3, 4).then(console.log);
throws(5, 6).catch(console.error);
Promise.resolve().then(() => console.log("Promise.resolve"));
console.log("Toutes les fonctions sont appelées");
```

Cela produit&nbsp;:

```plain
awaits() commence
returns() commence
throws() commence
Toutes les fonctions sont appelées
7
Erreur : 5 et 6
Promise.resolve
3
```

Comme vous pouvez le voir, toutes les fonctions commencent à s'exécuter de manière synchrone. Les promesses retournées par `returns(3, 4)` et `throws(5, 6)` se résolvent dès qu'elles retournent, car elles ne contiennent aucun `await`, donc la sortie est journalisée avant `Promise.resolve`. Le résultat résolu de `awaits()` n'est reçu qu'après que le `setTimeout` se termine après 10ms.

### Appeler une fonction génératrice

Les fonctions génératrices retournent des objets {{JSxRef("Generator")}}. L'exécution de la fonction est suspendue jusqu'à ce que `next()` soit appelé.

```js
function* yieldTwo(a, b) {
  yield a;
  yield b;
  return "terminé";
}

const gen = yieldTwo(1, 2);
console.log(gen.next()); // {value: 1, done: false}
console.log(gen.next()); // {value: 2, done: false}
console.log(gen.next()); // {value: "terminé", done: true}
```

Voir le guide [Itérateurs et générateurs](/fr/docs/Web/JavaScript/Guide/Iterators_and_generators) pour plus d'informations sur leur fonctionnement.

### Appeler une fonction génératrice asynchrone

Les fonctions génératrices asynchrones retournent des objets {{JSxRef("AsyncGenerator")}}. L'exécution de la fonction est suspendue jusqu'à ce que `next()` soit appelé.

```js
async function* yieldTwo(a, b) {
  await new Promise((resolve) => setTimeout(resolve, 10));
  yield a;
  await new Promise((resolve) => setTimeout(resolve, 10));
  yield b;
  await new Promise((resolve) => setTimeout(resolve, 10));
  return "terminé";
}

const gen = yieldTwo(1, 2);
console.log(await gen.next()); // {value: 1, done: false}
console.log(await gen.next()); // {value: 2, done: false}
console.log(await gen.next()); // {value: "terminé", done: true}
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- Le guide [des fonctions](/fr/docs/Web/JavaScript/Guide/Functions)
- [Les fonctions](/fr/docs/Web/JavaScript/Reference/Functions)
- L'opérateur {{JSxRef("new")}}
