---
title: async function*
slug: Web/JavaScript/Reference/Statements/async_function*
l10n:
  sourceCommit: 439a8c053d3b2d4f3af60c06f567418eb8fc2f9a
---

La déclaration **`async function*`** crée une {{Glossary("binding", "liaison")}} d'une nouvelle fonction génératrice asynchrone à un nom donné.

Vous pouvez également définir des fonctions génératrices asynchrones à l'aide de [l'expression `async function*`](/fr/docs/Web/JavaScript/Reference/Operators/async_function*).

{{InteractiveExample("Démonstration JavaScript&nbsp;: déclaration async function*", "taller")}}

```js interactive-example
async function* toto() {
  yield await Promise.resolve("a");
  yield await Promise.resolve("b");
  yield await Promise.resolve("c");
}

let str = "";

async function generate() {
  for await (const val of toto()) {
    str += val;
  }
  console.log(str);
}

generate();
// Résultat attendu : "abc"
```

## Syntaxe

```js-nolint
async function* name(param0) {
  statements
}
async function* name(param0, param1) {
  statements
}
async function* name(param0, param1, /* …, */ paramN) {
  statements
}
```

> [!NOTE]
> Les fonctions génératrices asynchrones n'ont pas d'équivalent sous forme de fonction fléchée.

> [!NOTE]
> `function` et `*` sont des jetons séparés, ils peuvent donc être séparés par des [espaces ou des terminaisons de ligne](/fr/docs/Web/JavaScript/Reference/Lexical_grammar#espaces_blancs). Cependant, il ne peut pas y avoir de terminaison de ligne entre `async` et `function`, sinon un point-virgule est [inséré automatiquement](/fr/docs/Web/JavaScript/Reference/Lexical_grammar#insertion_automatique_de_points-virgules), ce qui fait que `async` devient un identifiant et que le reste devient une déclaration `function*`.

### Paramètres

- `name`
  - : Le nom de la fonction.
- `param` {{Optional_Inline}}
  - : Le nom d'un paramètre formel pour la fonction. Pour la syntaxe des paramètres, voir la [référence sur les fonctions](/fr/docs/Web/JavaScript/Guide/Functions#paramètres_des_fonctions).
- `statements` {{Optional_Inline}}
  - : Les instructions qui composent le corps de la fonction.

## Description

Une déclaration `async function*` crée un objet {{JSxRef("AsyncGeneratorFunction")}}. Chaque fois qu'une fonction génératrice asynchrone est appelée, elle retourne un nouvel objet {{JSxRef("AsyncGenerator")}}, qui respecte [le protocole itérable asynchrone](/fr/docs/Web/JavaScript/Reference/Iteration_protocols#les_protocoles_itérateur_et_itérable_asynchrones). Chaque appel à `next()` retourne une promesse ({{JSxRef("Promise")}}) qui est résolue avec l'objet résultat de l'itérateur.

Une fonction génératrice asynchrone combine les fonctionnalités des [fonctions asynchrones](/fr/docs/Web/JavaScript/Reference/Statements/async_function) et des [fonctions génératrices](/fr/docs/Web/JavaScript/Reference/Statements/function*). Vous pouvez utiliser à la fois les mots-clés {{JSxRef("await")}} et {{JSxRef("yield")}} dans le corps de la fonction. Cela vous permet de gérer les tâches asynchrones de manière ergonomique avec `await`, tout en tirant parti de la nature paresseuse des fonctions génératrices.

Lorsque une promesse est produite par une fonction génératrice asynchrone, l'état final de la promesse résultat de l'itérateur correspond à celui de la promesse produite. Par exemple&nbsp;:

```js
async function* toto() {
  yield Promise.reject(new Error("échoué"));
}

toto()
  .next()
  .catch((e) => console.error(e));
```

`Error: échoué` est journalisé, car si la promesse produite est rompue, le résultat de l'itérateur est également rompu. La propriété `value` du résultat résolu d'une fonction génératrice asynchrone n'est pas une autre promesse.

Les déclarations `async function*` se comportent de manière similaire aux déclarations {{JSxRef("Statements/function", "function")}} — elles sont {{Glossary("Hoisting", "remontées")}} en haut de leur portée et peuvent être appelées n'importe où dans leur portée, et elles ne peuvent être redéclarées que dans certains contextes.

## Exemples

### Déclarer une fonction génératrice asynchrone

Les fonctions génératrices asynchrones produisent toujours des promesses de résultats — même lorsque chaque étape `yield` est synchrone.

```js
async function* monGenerateur(etape) {
  await new Promise((resolve) => setTimeout(resolve, 10));
  yield 0;
  yield etape;
  yield etape * 2;
}

const gen = monGenerateur(2);
gen
  .next()
  .then((res) => {
    console.log(res); // { value: 0, done: false }
    return gen.next();
  })
  .then((res) => {
    console.log(res); // { value: 2, done: false }
    return gen.next();
  })
  .then((res) => {
    console.log(res); // { value: 4, done: false }
    return gen.next();
  })
  .then((res) => {
    console.log(res); // { value: undefined, done: true }
    return gen.next();
  });
```

### Utiliser une fonction génératrice asynchrone pour lire une série de fichiers

Dans cet exemple, nous lisons une série de fichiers et n'accédons à leur contenu que lorsqu'il est demandé, en utilisant le module [`fs/promises` <sup>(angl.)</sup>](https://nodejs.org/dist/latest-v18.x/docs/api/fs.html) de Node.

```js
import fs from "node:fs/promises";
import path from "node:path";

async function* readFiles(directory) {
  const files = await fs.readdir(directory);
  for (const file of files) {
    const fullPath = path.join(directory, file);
    const stats = await fs.stat(fullPath);
    if (stats.isFile()) {
      yield {
        name: file,
        content: await fs.readFile(fullPath, "utf8"),
      };
    }
  }
}

const files = readFiles(".");
console.log((await files.next()).value);
// Résultat possible : { name: 'file1.txt', content: '...' }
console.log((await files.next()).value);
// Résultat possible : { name: 'file2.txt', content: '...' }
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- Le guide [des fonctions](/fr/docs/Web/JavaScript/Guide/Functions)
- Le guide [des itérateurs et des générateurs](/fr/docs/Web/JavaScript/Guide/Iterators_and_generators)
- [Les fonctions](/fr/docs/Web/JavaScript/Reference/Functions)
- L'objet natif {{JSxRef("AsyncGeneratorFunction")}}
- [L'expression `async function*`](/fr/docs/Web/JavaScript/Reference/Operators/async_function*)
- La déclaration {{JSxRef("Statements/function", "function")}}
- La déclaration {{JSxRef("Statements/function*", "function*")}}
- La déclaration {{JSxRef("Statements/async_function", "async function")}}
- [Les protocoles d'itération](/fr/docs/Web/JavaScript/Reference/Iteration_protocols)
- L'opérateur {{JSxRef("Operators/yield", "yield")}}
- L'opérateur {{JSxRef("Operators/yield*", "yield*")}}
- L'objet natif {{JSxRef("AsyncGenerator")}}
