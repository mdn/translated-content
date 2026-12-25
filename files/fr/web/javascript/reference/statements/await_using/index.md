---
title: await using
slug: Web/JavaScript/Reference/Statements/await_using
l10n:
  sourceCommit: 439a8c053d3b2d4f3af60c06f567418eb8fc2f9a
---

La déclaration **`await using`** déclare des variables locales à portée de bloc qui sont _libérées de manière asynchrone_. Comme pour {{JSxRef("const")}}, les variables déclarées avec `await using` doivent être initialisées et ne peuvent pas être réassignées. La valeur de la variable doit être soit `null`, `undefined`, soit un objet avec une méthode [`[Symbol.asyncDispose]()`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Symbol/asyncDispose) ou [`[Symbol.dispose]()`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Symbol/dispose). Lorsque la variable sort de la portée, la méthode `[Symbol.asyncDispose]()` ou `[Symbol.dispose]()` de l'objet est appelée et attendue, afin de garantir que les ressources sont libérées.

## Syntaxe

```js-nolint
await using name1 = value1;
await using name1 = value1, name2 = value2;
await using name1 = value1, name2 = value2, /* …, */ nameN = valueN;
```

- `nameN`
  - : Le nom de la variable à déclarer. Chacun doit être un [identifiant](/fr/docs/Web/JavaScript/Reference/Lexical_grammar#identifiants) JavaScript légal et _ne doit pas_ être un [modèle de liaison par décomposition](/fr/docs/Web/JavaScript/Reference/Operators/Destructuring).
- `valueN`
  - : La valeur initiale de la variable. Elle peut être n'importe quelle expression légale, mais sa valeur doit être soit `null`, `undefined`, soit un objet avec une méthode [`[Symbol.asyncDispose]()`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Symbol/asyncDispose) ou [`[Symbol.dispose]()`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Symbol/dispose).

## Description

Cette déclaration ne peut être utilisée que dans des endroits où {{JSxRef("await")}} et {{JSxRef("using")}} peuvent être utilisés, ce qui inclut&nbsp;:

- À l'intérieur d'un [bloc](/fr/docs/Web/JavaScript/Reference/Statements/block) (si le bloc est également dans un contexte asynchrone)
- À l'intérieur d'une [fonction asynchrone](/fr/docs/Web/JavaScript/Reference/Statements/async_function) ou du corps d'une fonction génératrice asynchrone
- Au niveau supérieur d'un [module](/fr/docs/Web/JavaScript/Guide/Modules)
- Dans l'initialisation d'une boucle {{JSxRef("for")}}, {{JSxRef("Statements/for...of", "for...of")}} (si la boucle `for` est également dans un contexte asynchrone), ou {{JSxRef("Statements/for-await...of", "for await...of")}}

Un `await using` déclare une ressource asynchrone jetable qui est liée à la durée de vie de la portée de la variable (bloc, fonction, module, etc.). Lorsque la portée se termine, la ressource est disposée de manière asynchrone. Sa syntaxe peut être quelque peu déroutante, car le `await` n'a pas d'effet d'attente lorsque la variable est d'abord déclarée, mais seulement lorsque la variable sort de la portée.

Lorsque la variable est d'abord déclarée et que sa valeur n'est pas nulle ou indéfinie, un libérateur est récupéré à partir de l'objet. La propriété `[Symbol.asyncDispose]` est essayée en premier, et on revient à `[Symbol.dispose]` si `[Symbol.asyncDispose]` est `null` ou `undefined`. Si aucune des propriétés ne contient une fonction, une `TypeError` est levée. Notamment, la méthode `[Symbol.dispose]()` est encapsulée dans une fonction qui ressemble à `async () => { object[Symbol.dispose](); }`, ce qui signifie que si elle retourne une promesse, cette promesse n'est _pas_ attendue. Ce libérateur est enregistré dans la portée.

Lorsque la variable sort de la portée, le libérateur est appelé et attendu. Si la portée contient plusieurs déclarations {{JSxRef("using")}} ou `await using`, tous les libérateurs sont exécutés en séquence dans l'ordre inverse de déclaration, quel que soit le type de déclaration. Tous les libérateurs sont garantis d'être exécutés (un peu comme le bloc `finally` dans {{JSxRef("Statements/try...catch", "try...catch...finally")}}). Si plusieurs erreurs sont levées, y compris l'erreur initiale qui a provoqué la sortie de la portée (le cas échéant), elles sont agrégées dans un seul {{JSxRef("SuppressedError")}}, chaque exception antérieure étant la propriété `suppressed` et l'exception ultérieure étant la propriété `error`. Le `SuppressedError` est levé après la fin de la libération.

La variable peut avoir la valeur `null` ou `undefined`, de sorte que la ressource peut être présente de manière optionnelle. Tant qu'une variable `await using` est déclarée dans cette portée, au moins un `await` est garanti lors de la sortie de la portée, même si la variable a effectivement la valeur `null` ou `undefined`. Cela empêche la libération de se produire de manière synchrone, ce qui peut provoquer des problèmes de synchronisation (voir [effets sur le flux de contrôle de `await`](/fr/docs/Web/JavaScript/Reference/Operators/await#observer_les_effets_de_await_sur_le_flux)).

`await using` lie la gestion des ressources aux portées lexicales, ce qui est à la fois pratique et parfois déroutant. Voir ci-dessous pour quelques exemples où il peut ne pas se comporter comme prévu. Si vous souhaitez gérer manuellement la libération des ressources, tout en conservant les mêmes garanties de gestion des erreurs, vous pouvez utiliser {{JSxRef("AsyncDisposableStack")}} à la place.

## Exemples

Vous devez également consulter {{JSxRef("using")}} pour plus d'exemples, en particulier certains avertissements généraux concernant la gestion des ressources basée sur la portée.

### Utilisation simple

En général, vous utilisez `await using` sur une ressource fournie par une bibliothèque qui implémente déjà le protocole de libération asynchrone. Par exemple, le [`FileHandle` <sup>(angl.)</sup>](https://nodejs.org/api/fs.html#filehandlesymbolasyncdispose) de Node.js est jetable de manière asynchrone&nbsp;:

```js
import fs from "node:fs/promises";

async function exemple() {
  await using file = await fs.open("exemple.txt", "r");
  console.log(await file.read());
  // Avant que `file` ne sorte de la portée, il est libéré² en appelant `file[Symbol.asyncDispose]()` et en attendant.
}
```

Notez qu'il y a deux opérations `await` dans la déclaration de `file`, qui font des choses différentes et sont toutes deux nécessaires. `await fs.open()` provoque un `await` lors de _l'acquisition_&nbsp;: il attend que le fichier soit ouvert et décompose la promesse retournée en un objet `FileHandle`. `await using file` provoque un `await` lors de la _libération_&nbsp;: il fait en sorte que `file` soit disposé de manière asynchrone lorsque la variable sort de la portée.

### `await using` avec `for await...of`

Il est très facile de confondre les trois syntaxes suivantes&nbsp;:

- `for await (using x of y) { ... }`
- `for (await using x of y) { ... }`
- `for (using x of await y) { ... }`

Il peut être encore plus déroutant de savoir qu'elles peuvent être utilisées ensemble.

```js
for await (await using x of await y) {
  // ...
}
```

Tout d'abord, `await y` fait ce à quoi vous vous attendez&nbsp;: nous attendons ({{JSxRef("await")}}) la promesse `y`, qui est censée se résoudre en un objet que nous itérons. Mettons cette variante de côté.

La boucle {{JSxRef("Statements/for-await...of", "for await...of")}} nécessite que l'objet `y` soit un _async iterable_. Un async iterable possède une méthode `[Symbol.asyncIterator]` qui retourne un _itérateur asynchrone_, dont la méthode `next()` retourne une promesse représentant le résultat. C'est utile lorsque l'itérable ne sait pas quelle est la prochaine valeur, ou même si l'itération est terminée, tant qu'une opération asynchrone n'est pas terminée. (Si `[Symbol.asyncIterator]` est `null` ou `undefined`, la boucle utilise `[Symbol.iterator]` à la place et enveloppe chaque résultat dans une promesse.)

En revanche, la syntaxe `await using x` exige que l'objet `x`, tel que produit par l'itérable, soit un _libérateur asynchrone_. Un libérateur asynchrone possède une méthode `[Symbol.asyncDispose]` qui retourne une promesse représentant l'opération de disposition. (Si `[Symbol.asyncDispose]` est `null` ou `undefined`, `[Symbol.dispose]` est utilisé à la place.) C'est une préoccupation distincte de l'itération elle-même, et le libérateur n'est appelé que lorsque la variable `x` sort de la portée.

En d'autres termes, toutes les quatre combinaisons suivantes sont valides et font des choses différentes&nbsp;:

- `for (using x of y)`&nbsp;: `y` est itéré de manière synchrone, produisant un résultat à la fois, qui peut être disposé de manière synchrone.
- `for await (using x of y)`&nbsp;: `y` est itéré de manière asynchrone, produisant un résultat à la fois après `await`, mais la valeur résultante peut être disposée de manière synchrone.
- `for (await using x of y)`&nbsp;: `y` est itéré de manière synchrone, produisant un résultat à la fois, mais la disposition de la valeur résultante est `await`.
- `for await (await using x of y)`&nbsp;: `y` est itéré de manière asynchrone, produisant un résultat à la fois après `await`, et la disposition de la valeur résultante est `await`.

Ci-dessous, nous créons quelques valeurs fictives de `y` pour démontrer leurs cas d'utilisation. Pour les API asynchrones, nous basons notre code sur le module Node.js [`fs/promises` <sup>(angl.)</sup>](https://nodejs.org/api/fs.html#promises-api).

```js
const syncIterableOfSyncDisposables = [
  stream1.getReader(),
  stream2.getReader(),
];
for (using reader of syncIterableOfSyncDisposables) {
  console.log(reader.read());
}
```

```js
async function* requestMany(urls) {
  for (const url of urls) {
    const res = await fetch(url);
    yield res.body.getReader();
  }
}
const asyncIterableOfSyncDisposables = requestMany([
  "https://example.com",
  "https://example.org",
]);
for await (using reader of asyncIterableOfSyncDisposables) {
  console.log(reader.read());
}
```

```js
import fs from "node:fs";
import fsPromises from "node:fs/promises";

const syncIterableOfAsyncDisposables = await Promise.all(
  fs.globSync("*.txt").map((path) => fsPromises.open(path, "r")),
);
for (await using file of syncIterableOfAsyncDisposables) {
  console.log(await file.readFile("utf8"));
}
```

```js
import fs from "node:fs/promises";

async function* globHandles(pattern) {
  for await (const path of fs.glob(pattern)) {
    yield await fs.open(path, "r");
  }
}
const asyncIterableOfAsyncDisposables = globHandles("*.txt");
for await (await using file of asyncIterableOfAsyncDisposables) {
  console.log(await file.readFile("utf8"));
}
```

### `await` implicite à la sortie de la portée

Dès qu'un `await using` est déclaré dans une portée, la portée a toujours un `await` à la sortie, même si la variable est `null` ou `undefined`. Cela garantit un ordre d'exécution stable et une gestion des erreurs. Les exemples de [Effets sur le flux de contrôle de `await`](/fr/docs/Web/JavaScript/Reference/Operators/await#observer_les_effets_de_await_sur_le_flux) donnent plus de détails à ce sujet.

Dans l'exemple ci-dessous, l'appel à `exemple()` ne se résout qu'un cycle plus tard, en raison d'un `await` implicite au moment où la fonction est retournée.

```js
async function exemple() {
  await using nothing = null;
  console.log("Appel de exemple");
}

exemple().then(() => console.log("Exemple terminé"));
Promise.resolve().then(() => console.log("Micro-tâche terminée"));
// Sortie :
// Appel de exemple
// Micro-tâche terminée
// Exemple terminé
```

Considérons le même code mais avec une {{JSxRef("using")}} synchrone à la place. Cette fois, l'appel à `exemple()` se résout immédiatement, donc les deux gestionnaires `then()` sont appelés dans le même cycle.

```js
async function exemple() {
  using nothing = null;
  console.log("Appel de exemple");
}

exemple().then(() => console.log("Exemple terminé"));
Promise.resolve().then(() => console.log("Micro-tâche terminée"));
// Sortie :
// Appel de exemple
// Exemple terminé
// Micro-tâche terminée
```

Pour un exemple plus réaliste, considérons deux appels concurrents à une fonction&nbsp;:

```js
class Resource {
  #name;
  constructor(name) {
    this.#name = name;
  }
  async [Symbol.asyncDispose]() {
    console.log(`Libération de la ressource ${this.#name}`);
  }
}

async function exemple(id, createOptionalResource) {
  {
    await using optional = createOptionalResource
      ? new Resource("optionnelle")
      : null;
  }
  console.log(`Continuer ${id}`);
}

exemple(1, true);
exemple(2, false);
console.log("Les deux appels ont commencé");
// Sortie :
// Libération de la ressource optionnelle
// Les deux appels ont commencé
// Continuer 1
// Continuer 2
```

Comme vous pouvez le voir, les deux messages `Continuer` sont enregistrés ensemble. Si la ressource `optionnelle` n'a pas provoqué un `await` redondant, alors le deuxième appel est exécuté plus tôt, et `Continuer 2` apparaît avant `Les deux appels ont commencé`.

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [Gestion des ressources en JavaScript](/fr/docs/Web/JavaScript/Guide/Resource_management)
- La déclaration {{JSxRef("const")}}
- La déclaration {{JSxRef("let")}}
- La déclaration {{JSxRef("using")}}
- La propriété statique {{JSxRef("Symbol.asyncDispose")}}
- L'objet natif {{JSxRef("AsyncDisposableStack")}}
