---
title: function*
slug: Web/JavaScript/Reference/Statements/function*
l10n:
  sourceCommit: 439a8c053d3b2d4f3af60c06f567418eb8fc2f9a
---

La déclaration **`function*`** crée une {{Glossary("binding", "liaison")}} d'une nouvelle fonction génératrice à un nom donné. Une fonction génératrice peut être quittée puis reprise ultérieurement, avec son contexte (les {{Glossary("binding", "liaisons")}} des variables) sauvegardé entre les reprises.

Vous pouvez également définir des fonctions génératrices en utilisant [l'expression `function*`](/fr/docs/Web/JavaScript/Reference/Operators/function*).

{{InteractiveExample("Démonstration JavaScript&nbsp;: déclaration function*")}}

```js interactive-example
function* generator(i) {
  yield i;
  yield i + 10;
}

const gen = generator(10);

console.log(gen.next().value);
// Résultat attendu : 10

console.log(gen.next().value);
// Résultat attendu : 20
```

## Syntaxe

```js-nolint
function* name(param0) {
  statements
}
function* name(param0, param1) {
  statements
}
function* name(param0, param1, /* …, */ paramN) {
  statements
}
```

> [!NOTE]
> Les fonctions génératrices n'ont pas d'équivalent sous forme de fonction fléchée.

> [!NOTE]
> `function` et `*` sont des jetons séparés, ils peuvent donc être séparés par [des espaces ou des terminaisons de ligne](/fr/docs/Web/JavaScript/Reference/Lexical_grammar#espace_blanc).

### Paramètres

- `name`
  - : Le nom de la fonction.
- `param` {{Optional_Inline}}
  - : Le nom d'un paramètre formel pour la fonction. Pour la syntaxe des paramètres, voir [la référence sur les fonctions](/fr/docs/Web/JavaScript/Guide/Functions#paramètres_des_fonctions).
- `statements` {{Optional_Inline}}
  - : Les instructions qui constituent le corps de la fonction.

## Description

Une déclaration `function*` crée un objet {{JSxRef("GeneratorFunction")}}. Chaque fois qu'une fonction génératrice est appelée, elle retourne un nouvel objet {{JSxRef("Generator")}}, qui respecte le [protocole d'itérateur](/fr/docs/Web/JavaScript/Reference/Iteration_protocols#le_protocole_«_itérateur_»). L'exécution de la fonction génératrice est _suspendue_ à un certain endroit, qui est initialement au tout début du corps de la fonction. La fonction génératrice peut être appelée plusieurs fois pour créer plusieurs générateurs simultanément&nbsp;; chaque générateur maintient son propre [contexte d'exécution](/fr/docs/Web/JavaScript/Reference/Execution_model#pile_et_contextes_dexécution) de la fonction génératrice et peut être avancé indépendamment.

Le générateur permet un flux de contrôle bidirectionnel&nbsp;: le flux de contrôle peut passer entre la fonction génératrice (appelée) et son appelant autant de fois que souhaité par les deux parties. Le flux de contrôle peut passer de l'appelant à l'appelée en appelant les méthodes du générateur&nbsp;: {{JSxRef("Generator/next", "next()")}}, {{JSxRef("Generator/throw", "throw()")}}, et {{JSxRef("Generator/return", "return()")}}. Le flux de contrôle peut passer de l'appelée à l'appelant en terminant la fonction avec `return` ou `throw`, en exécutant toutes les instructions, ou en utilisant les expressions `yield` et `yield*`.

Lorsque la méthode {{JSxRef("Generator/next", "next()")}} du générateur est appelée, le corps de la fonction génératrice est exécuté jusqu'à l'une des situations suivantes&nbsp;:

- Une expression {{JSxRef("yield")}}. Dans ce cas, la méthode `next()` retourne un objet avec une propriété `value` contenant la valeur produite et une propriété `done` qui est toujours `false`. La prochaine fois que `next()` est appelée, l'expression `yield` est évaluée à la valeur passée à `next()`.
- Une expression {{JSxRef("Operators/yield*", "yield*")}}, déléguant à un autre itérateur. Dans ce cas, cet appel et tous les appels futurs à `next()` sur le générateur sont équivalents à l'appel de `next()` sur l'itérateur délégué, jusqu'à ce que l'itérateur délégué soit terminé.
- Une instruction {{JSxRef("Statements/return", "return")}} (qui n'est pas interceptée par un {{JSxRef("Statements/try...catch", "try...catch...finally")}}), ou la fin du flux de contrôle, ce qui signifie implicitement `return undefined`. Dans ce cas, le générateur est terminé, et la méthode `next()` retourne un objet avec une propriété `value` contenant la valeur retournée et une propriété `done` qui est toujours `true`. Tout appel ultérieur à `next()` n'a aucun effet et retourne toujours `{ value: undefined, done: true }`.
- Une erreur levée à l'intérieur de la fonction, soit par une instruction {{JSxRef("Statements/throw", "throw")}}, soit par une exception non gérée. La méthode `next()` lève cette erreur, et le générateur est terminé. Tout appel ultérieur à `next()` n'a aucun effet et retourne toujours `{ value: undefined, done: true }`.

Lorsque la méthode {{JSxRef("Generator/throw", "throw()")}} du générateur est appelée, c'est comme si une instruction `throw` est insérée dans le corps du générateur à la position suspendue actuelle. De même, lorsque la méthode {{JSxRef("Generator/return", "return()")}} du générateur est appelée, c'est comme si une instruction `return` est insérée dans le corps du générateur à la position suspendue actuelle. Les deux méthodes terminent généralement le générateur, sauf si la fonction génératrice intercepte la fin par {{JSxRef("Statements/try...catch", "try...catch...finally")}}.

Les générateurs étaient autrefois un paradigme pour la programmation asynchrone, évitant [l'enfer des fonctions de rappel <sup>(angl.)</sup>](https://medium.com/@raihan_tazdid/callback-hell-in-javascript-all-you-need-to-know-296f7f5d3c1) en réalisant [l'inversion de contrôle <sup>(angl.)</sup>](https://en.wikipedia.org/wiki/Inversion_of_control). De nos jours, ce cas d'utilisation est résolu avec le modèle plus simple des [fonctions asynchrones](/fr/docs/Web/JavaScript/Reference/Statements/async_function) et l'objet {{JSxRef("Promise")}}. Cependant, les générateurs restent utiles pour de nombreuses autres tâches, comme la définition [d'itérateurs](/fr/docs/Web/JavaScript/Guide/Iterators_and_generators) de manière simple.

Les déclarations `function*` se comportent de manière similaire aux déclarations {{JSxRef("Statements/function", "function")}} — elles sont {{Glossary("Hoisting", "remontées")}} en haut de leur portée et peuvent être appelées n'importe où dans cette portée, et elles ne peuvent être redéclarées que dans certains contextes.

## Exemples

### Exemple simple

```js
function* creerID() {
  let index = 0;
  while (true) {
    yield index++;
  }
}

const gen = creerID();

console.log(gen.next().value); // 0
console.log(gen.next().value); // 1
console.log(gen.next().value); // 2
console.log(gen.next().value); // 3
```

### Exemple avec `yield*`

```js
function* autreGenerateur(i) {
  yield i + 1;
  yield i + 2;
  yield i + 3;
}

function* generateur(i) {
  yield i;
  yield* autreGenerateur(i);
  yield i + 10;
}

const gen = generateur(10);

console.log(gen.next().value); // 10
console.log(gen.next().value); // 11
console.log(gen.next().value); // 12
console.log(gen.next().value); // 13
console.log(gen.next().value); // 20
```

### Passer des arguments aux générateurs

```js
function* journaliserGenerateur() {
  console.log(0);
  console.log(1, yield);
  console.log(2, yield);
  console.log(3, yield);
}

const gen = journaliserGenerateur();

// le premier appel de next s'exécute depuis le début de la fonction
// jusqu'à la première instruction yield
gen.next(); // 0
gen.next("pretzel"); // 1 pretzel
gen.next("california"); // 2 california
gen.next("mayonnaise"); // 3 mayonnaise
```

### Instruction `return` dans un générateur

```js
function* produireEtRetourner() {
  yield "Y";
  return "R";
  yield "inatteignable";
}

const gen = produireEtRetourner();
console.log(gen.next()); // { value: "Y", done: false }
console.log(gen.next()); // { value: "R", done: true }
console.log(gen.next()); // { value: undefined, done: true }
```

### Générateur en tant que propriété d'objet

```js
const unObj = {
  *generator() {
    yield "a";
    yield "b";
  },
};

const gen = unObj.generator();

console.log(gen.next()); // { value: 'a', done: false }
console.log(gen.next()); // { value: 'b', done: false }
console.log(gen.next()); // { value: undefined, done: true }
```

### Générateur en tant que méthode d'objet

```js
class Toto {
  *generateur() {
    yield 1;
    yield 2;
    yield 3;
  }
}

const f = new Toto();
const gen = f.generateur();

console.log(gen.next()); // { value: 1, done: false }
console.log(gen.next()); // { value: 2, done: false }
console.log(gen.next()); // { value: 3, done: false }
console.log(gen.next()); // { value: undefined, done: true }
```

### Générateur en tant que propriété calculée

```js
class toto {
  *[Symbol.iterator]() {
    yield 1;
    yield 2;
  }
}

const UnObjet = {
  *[Symbol.iterator]() {
    yield "a";
    yield "b";
  },
};

console.log(Array.from(new toto())); // [ 1, 2 ]
console.log(Array.from(UnObjet)); // [ 'a', 'b' ]
```

### Les générateurs ne sont pas constructibles

```js
function* f() {}
const obj = new f(); // throws TypeError: f is not a constructor
```

### Exemple de générateur

```js
function* puissances(n) {
  // Boucle infinie pour générer
  for (let actuel = n; ; actuel *= n) {
    yield actuel;
  }
}

for (const puissance of puissances(2)) {
  // Contrôle du générateur
  if (puissance > 32) {
    break;
  }
  console.log(puissance);
  // 2
  // 4
  // 8
  // 16
  // 32
}
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- Le guide [des fonctions](/fr/docs/Web/JavaScript/Guide/Functions)
- Le guide [des itérateurs et des générateurs](/fr/docs/Web/JavaScript/Guide/Iterators_and_generators)
- [Les fonctions](/fr/docs/Web/JavaScript/Reference/Functions)
- L'objet natif {{JSxRef("GeneratorFunction")}}
- [L'expression `function*`](/fr/docs/Web/JavaScript/Reference/Operators/function*)
- La déclaration {{JSxRef("Statements/function", "function")}}
- La déclaration {{JSxRef("Statements/async_function", "async function")}}
- La déclaration {{JSxRef("Statements/async_function*", "async function*")}}
- [Les protocoles d'itération](/fr/docs/Web/JavaScript/Reference/Iteration_protocols)
- L'opérateur {{JSxRef("yield")}}
- L'opérateur {{JSxRef("Operators/yield*", "yield*")}}
- L'objet natif {{JSxRef("Generator")}}
- [<i lang="en">Promises and Generators: control flow utopia</i> <sup>(angl.)</sup>](https://youtu.be/qbKWsbJ76-s) présentation par Forbes Lindesay à la JSConf (2013)
- [Task.js <sup>(angl.)</sup>](https://github.com/mozilla/task.js) sur GitHub
- [<i lang="en">You Don't Know JS: Async & Performance, Ch.4: Generators</i> <sup>(angl.)</sup>](https://github.com/getify/You-Dont-Know-JS/blob/1st-ed/async%20%26%20performance/ch4.md) par Kyle Simpson
