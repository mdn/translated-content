---
title: for await...of
slug: Web/JavaScript/Reference/Statements/for-await...of
l10n:
  sourceCommit: 439a8c053d3b2d4f3af60c06f567418eb8fc2f9a
---

L'instruction **`for await...of`** crée une boucle qui parcourt les [objets itérables asynchrones](/fr/docs/Web/JavaScript/Reference/Iteration_protocols#les_protocoles_ditérateur_asynchrone_et_ditérable_asynchrone) ainsi que les [itérables synchrones](/fr/docs/Web/JavaScript/Reference/Iteration_protocols#le_protocole_«_itérable_»). Cette instruction ne peut être utilisée que dans des contextes où [`await`](/fr/docs/Web/JavaScript/Reference/Operators/await) peut être utilisé, ce qui inclut à l'intérieur d'un corps de [fonction asynchrone](/fr/docs/Web/JavaScript/Reference/Statements/async_function) et dans un [module](/fr/docs/Web/JavaScript/Guide/Modules).

{{InteractiveExample("Démonstration JavaScript&nbsp;: instruction for await...of", "taller")}}

```js interactive-example
async function* toto() {
  yield 1;
  yield 2;
}

(async () => {
  for await (const num of toto()) {
    console.log(num);
    // Résultat attendu : 1

    break; // Ferme l'itérateur, déclenche return
  }
})();
```

## Syntaxe

```js-nolint
for await (variable of iterable)
  statement
```

- `variable`
  - : Reçoit une valeur de la séquence à chaque itération. Peut être soit une déclaration avec {{JSxRef("const")}}, {{JSxRef("let")}}, ou {{JSxRef("var")}}, soit une cible [d'affectation](/fr/docs/Web/JavaScript/Reference/Operators/Assignment) (par exemple, une variable précédemment déclarée, une propriété d'objet ou un [modèle de décomposition](/fr/docs/Web/JavaScript/Reference/Operators/Destructuring)). Les variables déclarées avec `var` ne sont pas locales à la boucle, c'est-à-dire qu'elles sont dans la même portée que la boucle `for await...of`.
- `iterable`
  - : Un itérable asynchrone ou un itérable synchrone. La source de la séquence de valeurs sur laquelle la boucle opère.
- `statement`
  - : Une instruction à exécuter à chaque itération. Peut faire référence à `variable`. Vous pouvez utiliser un [bloc d'instructions](/fr/docs/Web/JavaScript/Reference/Statements/block) pour exécuter plusieurs instructions.

## Description

Lorsqu'une boucle `for await...of` itère sur un itérable, elle obtient d'abord la méthode [`[Symbol.asyncIterator]()`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Symbol/asyncIterator) de l'itérable et l'appelle, ce qui retourne un [itérateur asynchrone](/fr/docs/Web/JavaScript/Reference/Iteration_protocols#les_protocoles_ditérateur_asynchrone_et_ditérable_asynchrone). Si la méthode `@asyncIterator` n'existe pas, elle recherche ensuite une méthode [`[Symbol.iterator]()`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Symbol/iterator), qui retourne un [itérateur synchrone](/fr/docs/Web/JavaScript/Reference/Iteration_protocols#le_protocole_«_itérateur_»). L'itérateur synchrone retourné est ensuite enveloppé dans un itérateur asynchrone en enveloppant chaque objet retourné par les méthodes `next()`, `return()` et `throw()` dans une promesse résolue ou rompu, avec la propriété `value` résolue si c'est également une promesse. La boucle appelle ensuite de manière répétée la méthode [`next()`](/fr/docs/Web/JavaScript/Reference/Iteration_protocols#le_protocole_«_itérateur_») de l'itérateur asynchrone final et [attend](/fr/docs/Web/JavaScript/Reference/Operators/await) la promesse retournée, produisant la séquence de valeurs à affecter à `variable`.

Une boucle `for await...of` se termine lorsque l'itérateur a été complété (le résultat attendu de `next()` est un objet avec `done: true`). Comme pour les autres instructions de boucle, vous pouvez utiliser des [instructions de contrôle de flux](/fr/docs/Web/JavaScript/Reference/Statements#contrôle_du_flux) à l'intérieur de `statement`&nbsp;:

- {{JSxRef("break")}} arrête l'exécution de `statement` et passe à la première instruction après la boucle.
- {{JSxRef("continue")}} arrête l'exécution de `statement` et passe à l'itération suivante de la boucle.

Si la boucle `for await...of` se termine prématurément (par exemple, lorsqu'une instruction `break` est rencontrée ou qu'une erreur est levée), la méthode [`return()`](/fr/docs/Web/JavaScript/Reference/Iteration_protocols#le_protocole_«_itérateur_») de l'itérateur est appelée pour effectuer tout nettoyage. La promesse retournée est attendue avant que la boucle ne se termine.

`for await...of` fonctionne généralement de la même manière que la boucle {{JSxRef("Statements/for...of", "for...of")}} et partage une grande partie de la même syntaxe et des mêmes sémantiques. Il y a quelques différences&nbsp;:

- `for await...of` fonctionne à la fois sur les itérables synchrones et asynchrones, tandis que `for...of` ne fonctionne que sur les itérables synchrones.
- `for await...of` ne peut être utilisé que dans des contextes où {{JSxRef("await")}} peut être utilisé, ce qui inclut à l'intérieur du corps d'une [fonction asynchrone](/fr/docs/Web/JavaScript/Reference/Statements/async_function) et dans un [module](/fr/docs/Web/JavaScript/Guide/Modules). Même lorsque l'itérable est synchrone, la boucle attend toujours la valeur de retour pour chaque itération, ce qui entraîne une exécution plus lente en raison du déballage répété des promesses.
- Si `iterable` est un itérable synchrone qui retourne des promesses, `for await...of` produit une séquence de valeurs résolues, tandis que `for...of` produit une séquence de promesses.
- Pour `for await...of`, la `variable` peut être l'identifiant `async` (par exemple, `for await (async of foo)`); `for...of` interdit ce cas.

Comme `for...of`, si vous utilisez une déclaration `using`, alors la variable ne peut pas s'appeler `of`&nbsp;:

```js-nolint example-bad
for await (using of of []); // SyntaxError
```

Ceci permet d'éviter toute ambiguïté syntaxique avec le code valide `for await (using of [])`, avant l'introduction de `using`.

## Exemples

### Itérer sur un itérable asynchrone

Vous pouvez également itérer sur un objet qui implémente explicitement le protocole d'itérable asynchrone&nbsp;:

```js
const LIMITE = 3;

const iterableAsynchrone = {
  [Symbol.asyncIterator]() {
    let i = 0;
    return {
      next() {
        const termine = i === LIMITE;
        const valeur = termine ? undefined : i++;
        return Promise.resolve({ valeur, termine });
      },
      return() {
        // C'est atteint si le consommateur a appelé 'break' ou 'return' prématurément dans la boucle.
        return { termine: true };
      },
    };
  },
};

(async () => {
  for await (const num of iterableAsynchrone) {
    console.log(num);
  }
})();
// 0
// 1
// 2
```

### Itérer sur des générateurs asynchrones

Comme les valeurs de retour des fonctions génératrices asynchrones respectent le protocole d'itérable asynchrone, elles peuvent être parcourues à l'aide de `for await...of`.

```js
async function* generateurAsynchrone() {
  let i = 0;
  while (i < 3) {
    yield i++;
  }
}

(async () => {
  for await (const nomb of generateurAsynchrone()) {
    console.log(nomb);
  }
})();
// 0
// 1
// 2
```

Pour un exemple plus concret d'itération sur un générateur asynchrone à l'aide de `for await...of`, considérez l'itération sur des données provenant d'une API.

Cet exemple crée d'abord un itérable asynchrone pour un flux de données, puis l'utilise pour trouver la taille de la réponse de l'API.

```js
async function* iterableAsynchroneDuFlux(flux) {
  const reader = flux.getReader();
  try {
    while (true) {
      const { termine, valeur } = await reader.read();
      if (termine) return;
      yield valeur;
    }
  } finally {
    reader.releaseLock();
  }
}

// Récupère les données depuis l'URL et calcule la taille de la réponse en utilisant le générateur asynchrone.
async function obtenirTailleReponse(url) {
  const reponse = await fetch(url);
  // Contient la taille de la réponse, en octets.
  let tailleReponse = 0;
  // La boucle for-await-of. Async itère sur chaque portion de la réponse.
  for await (const morceau of iterableAsynchroneDuFlux(reponse.body)) {
    // Incrémente la longueur totale de la réponse.
    tailleReponse += morceau.length;
  }

  console.log(`Taille de la réponse : ${tailleReponse} octets`); // "Taille de la réponse : 1071472"
  return tailleReponse;
}
obtenirTailleReponse("https://jsonplaceholder.typicode.com/photos");
```

### Itérer sur des itérables et générateurs synchrones

La boucle `for await...of` consomme également les itérables et générateurs synchrones. Dans ce cas, elle attend en interne les valeurs émises avant de les affecter à la variable de contrôle de la boucle.

```js
function* generateur() {
  yield 0;
  yield 1;
  yield Promise.resolve(2);
  yield Promise.resolve(3);
  yield 4;
}

(async () => {
  for await (const nomb of generateur()) {
    console.log(nomb);
  }
})();
// 0
// 1
// 2
// 3
// 4

// comparer avec la boucle for-of

for (const nombOuPromesse of generateur()) {
  console.log(nombOuPromesse);
}
// 0
// 1
// Promise { 2 }
// Promise { 3 }
// 4
```

Si un générateur synchrone produit une promesse rompue, `for await...of` appelle la méthode {{JSxRef("Generator/return", "return()")}} du générateur avant de lancer la raison de la rupture, permettant aux blocs `finally` à l'intérieur de ce générateur de s'exécuter.

```js
function* generateurAvecPromessesRompues() {
  try {
    yield 0;
    yield 1;
    yield Promise.resolve(2);
    yield Promise.reject(new Error("échec"));
    yield 4;
    throw new Error("lève une erreur");
  } finally {
    console.log("appel de finally");
  }
}

(async () => {
  try {
    for await (const num of generateurAvecPromessesRompues()) {
      console.log(num);
    }
  } catch (e) {
    console.log("erreur attrapée", e);
  }
})();
// 0
// 1
// 2
// appel de finally
// erreur attrapée Error: échec
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- La propriété statique {{JSxRef("Symbol.asyncIterator")}}
- L'instruction {{JSxRef("Statements/for...of", "for...of")}}
