---
title: async function
slug: Web/JavaScript/Reference/Statements/async_function
l10n:
  sourceCommit: 3a061800baabae929905300241d10654e2375443
---

La déclaration **`async function`** crée une {{Glossary("binding", "liaison")}} d'une nouvelle fonction asynchrone à un nom donné. Le mot-clé `await` est autorisé dans le corps de la fonction, permettant d'écrire un comportement asynchrone basé sur les promesses de manière plus claire et évitant la nécessité de configurer explicitement les chaînes de promesses.

Vous pouvez également définir des fonctions asynchrones en utilisant [l'expression `async function`](/fr/docs/Web/JavaScript/Reference/Operators/async_function).

{{InteractiveExample("Démonstration JavaScript&nbsp;: déclaration async function", "taller")}}

```js interactive-example
function resolveAfter2Seconds() {
  return new Promise((resolve) => {
    setTimeout(() => {
      resolve("résolu");
    }, 2000);
  });
}

async function asyncCall() {
  console.log("appelé");
  // Résultat attendu : "appelé"
  const result = await resolveAfter2Seconds();
  console.log(result);
  // Résultat attendu : "résolu"
}

asyncCall();
```

## Syntaxe

```js-nolint
async function name(param0) {
  statements
}
async function name(param0, param1) {
  statements
}
async function name(param0, param1, /* …, */ paramN) {
  statements
}
```

> [!NOTE]
> Il ne peut pas y avoir de saut de ligne entre `async` et `function`, sinon un point-virgule est [inséré automatiquement](/fr/docs/Web/JavaScript/Reference/Lexical_grammar#insertion_automatique_de_points-virgules), ce qui fait que `async` devient un identifiant et que le reste devient une déclaration de `function`.

### Paramètres

- `name`
  - : Le nom de la fonction.
- `param` {{Optional_Inline}}
  - : Le nom d'un paramètre formel pour la fonction. Pour la syntaxe des paramètres, voir la [référence sur les fonctions](/fr/docs/Web/JavaScript/Guide/Functions#paramètres_des_fonctions).
- `statements` {{Optional_Inline}}
  - : Les instructions qui composent le corps de la fonction. Le mécanisme `await` peut être utilisé.

## Description

Une déclaration de `async function` crée un objet {{JSxRef("AsyncFunction")}}. Chaque fois qu'une fonction asynchrone est appelée, elle retourne une nouvelle promesse ({{JSxRef("Promise")}}) qui est résolue avec la valeur retournée par la fonction asynchrone, ou rompue avec une exception non interceptée dans la fonction asynchrone.

Les fonctions asynchrones peuvent contenir zéro ou plusieurs expressions {{JSxRef("Operators/await", "await")}}. Les expressions `await` font en sorte que les fonctions retournant une promesse se comportent comme si elles sont synchrones en suspendant l'exécution jusqu'à ce que la promesse retournée soit complétée ou rompue. La valeur résolue de la promesse est traitée comme la valeur de retour de l'expression `await`. L'utilisation de `async` et `await` permet d'utiliser des blocs `try` / `catch` ordinaires autour du code asynchrone.

> [!NOTE]
> Le mot-clé `await` n'est valide qu'à l'intérieur des fonctions asynchrones dans le code JavaScript classique. Si vous l'utilisez en dehors du corps d'une fonction asynchrone, vous obtenez une {{JSxRef("SyntaxError")}}.
>
> `await` peut être utilisé seul avec les [modules JavaScript](/fr/docs/Web/JavaScript/Guide/Modules)

> [!NOTE]
> Le but de `async`/`await` est de simplifier la syntaxe nécessaire pour consommer les API basées sur les promesses. Le comportement de `async`/`await` est similaire à la combinaison des [générateurs](/fr/docs/Web/JavaScript/Guide/Iterators_and_generators) et des promesses.

Les fonctions asynchrones retournent toujours une promesse. Si la valeur de retour d'une fonction asynchrone n'est pas explicitement une promesse, elle est implicitement enveloppée dans une promesse.

Par exemple, considérez le code suivant&nbsp;:

```js
async function toto() {
  return 1;
}
```

C'est similaire à&nbsp;:

```js
function toto() {
  return Promise.resolve(1);
}
```

Notez que même si la valeur de retour d'une fonction asynchrone se comporte comme si elle est enveloppée dans une `Promise.resolve`, elles ne sont pas équivalentes. Une fonction asynchrone retourne une _référence_ différente, tandis que `Promise.resolve` retourne la même référence si la valeur donnée est une promesse. Cela peut poser problème lorsque vous souhaitez vérifier l'égalité d'une promesse et de la valeur de retour d'une fonction asynchrone.

```js
const p = new Promise((res, rej) => {
  res(1);
});

async function retourAsynchrone() {
  return p;
}

function retourSimple() {
  return Promise.resolve(p);
}

console.log(p === retourSimple()); // true
console.log(p === retourAsynchrone()); // false
```

Le corps d'une fonction asynchrone peut être considéré comme étant divisé par zéro ou plusieurs expressions `await`. Le code de niveau supérieur, jusqu'à et y compris la première expression `await` (s'il y en a une), est exécuté de manière synchrone. De cette manière, une fonction asynchrone sans expression `await` s'exécute de manière synchrone. S'il y a une expression `await` à l'intérieur du corps de la fonction, cependant, la fonction asynchrone se termine toujours de manière asynchrone.

Par exemple&nbsp;:

```js
async function toto() {
  await 1;
}
```

Ceci est également équivalent à&nbsp;:

```js
function toto() {
  return Promise.resolve(1).then(() => undefined);
}
```

Le code après chaque expression `await` peut être considéré comme existant dans un rappel `.then`. De cette manière, une chaîne de promesses est progressivement construite à chaque étape qui entre à nouveau à travers la fonction. La valeur de retour forme le maillon final de la chaîne.

Dans l'exemple suivant, nous attendons successivement deux promesses. Le progrès se déplace à travers la fonction `toto` en trois étapes.

1. La première ligne du corps de la fonction `toto` est exécutée de manière synchrone, avec l'expression `await` configurée avec la promesse en attente. Le progrès à travers `toto` est alors suspendu et le contrôle est rendu à la fonction qui a appelé `toto`.
2. Un peu plus tard, lorsque la première promesse a été soit complétée soit rompue, le contrôle revient dans `toto`. Le résultat de la première promesse (si elle n'a pas été rompue) est retourné par l'expression `await`. Ici, `1` est assigné à `resultat1`. Le progrès continue, et la deuxième expression `await` est évaluée. Encore une fois, le progrès à travers `toto` est suspendu et le contrôle est rendu.
3. Un peu plus tard, lorsque la deuxième promesse a été soit complétée soit rompue, le contrôle revient dans `toto`. Le résultat de la résolution de la deuxième promesse est retourné par la deuxième expression `await`. Ici, `2` est assigné à `resultat2`. Le contrôle passe à l'expression de retour (si elle existe). La valeur de retour par défaut `undefined` est retournée comme valeur de résolution de la promesse actuelle.

```js
async function toto() {
  const resultat1 = await new Promise((resolve) =>
    setTimeout(() => resolve("1")),
  );
  const resultat2 = await new Promise((resolve) =>
    setTimeout(() => resolve("2")),
  );
}
toto();
```

Notez comment la chaîne de promesses n'est pas construite en une seule fois. Au lieu de cela, la chaîne de promesses est construite en étapes à mesure que le contrôle est successivement cédé et rendu à la fonction async. En conséquence, nous devons être attentifs au comportement de gestion des erreurs lors du traitement des opérations asynchrones concurrentes.

Par exemple, dans le code suivant, une erreur de rupture de promesse non gérée est levée, même si un gestionnaire `.catch` a été configuré plus loin dans la chaîne de promesses. C'est dû au fait que `p2` n'est pas «&nbsp;connecté&nbsp;» à la chaîne de promesses tant que le contrôle ne revient pas de `p1`.

```js
async function toto() {
  const p1 = new Promise((resolve) => setTimeout(() => resolve("1"), 1000));
  const p2 = new Promise((_, reject) =>
    setTimeout(() => reject(new Error("failed")), 500),
  );
  const resultats = [await p1, await p2]; // Ne faites pas ça ! Utilisez Promise.all ou Promise.allSettled à la place.
}
toto().catch(() => {}); // Tente d'ignorer toutes les erreurs...
```

Les déclarations `async function` se comportent de manière similaire aux déclarations {{JSxRef("Statements/function", "function")}} — elles sont {{Glossary("Hoisting", "remontées")}} en haut de leur portée et peuvent être appelées n'importe où dans cette portée, et elles ne peuvent être redéclarées que dans certains contextes.

## Exemples

### Fonction asynchrone et ordre d'exécution

```js
function resoudreApres2Secondes() {
  console.log("début de la promesse lente");
  return new Promise((resolve) => {
    setTimeout(() => {
      resolve("lente");
      console.log("la promesse lente est terminée");
    }, 2000);
  });
}

function resoudreApres1Seconde() {
  console.log("début de la promesse rapide");
  return new Promise((resolve) => {
    setTimeout(() => {
      resolve("rapide");
      console.log("la promesse rapide est terminée");
    }, 1000);
  });
}

async function demarrageSequenciel() {
  console.log("== début de demarrageSequenciel ==");

  // 1. Démarrer un minuteur, enregistrer après qu'il soit terminé
  const lente = resoudreApres2Secondes();
  console.log(await lente);

  // 2. Démarrer le prochain minuteur après avoir attendu le précédent
  const rapide = resoudreApres1Seconde();
  console.log(await rapide);

  console.log("== demarrageSequenciel terminé ==");
}

async function attenteSequencielle() {
  console.log("== début de attenteSequencielle ==");

  // 1. Démarrer deux minuteurs sans attendre l'un l'autre
  const lente = resoudreApres2Secondes();
  const rapide = resoudreApres1Seconde();

  // 2. Attendre que le minuteur lent soit terminé, puis enregistrer le résultat
  console.log(await lente);
  // 3. Attendre que le minuteur rapide soit terminé, puis enregistrer le résultat
  console.log(await rapide);

  console.log("== attenteSequencielle terminée ==");
}

async function concurrent1() {
  console.log("== début de concurrent1 ==");

  // 1. Démarrer deux minuteurs simultanément et attendre que les deux soient terminés
  const resultats = await Promise.all([
    resoudreApres2Secondes(),
    resoudreApres1Seconde(),
  ]);
  // 2. Journaliser les résultats ensemble
  console.log(resultats[0]);
  console.log(resultats[1]);

  console.log("== concurrent1 terminé ==");
}

async function concurrent2() {
  console.log("== début de concurrent2 ==");

  // 1. Démarrer deux minuteurs simultanément, journaliser immédiatement après que chacun soit terminé
  await Promise.all([
    (async () => console.log(await resoudreApres2Secondes()))(),
    (async () => console.log(await resoudreApres1Seconde()))(),
  ]);
  console.log("== concurrent2 terminé ==");
}

demarrageSequenciel(); // après 2 secondes, journalise "lente", puis après 1 seconde de plus, "rapide"

// attendre que ce qui précède se termine
setTimeout(attenteSequencielle, 4000); // après 2 secondes, journalise "lente" et ensuite "rapide"

// attendre encore
setTimeout(concurrent1, 7000); // même que attenteSequencielle

// attendre encore
setTimeout(concurrent2, 10000); // après 1 seconde, journalise "rapide", puis après 1 seconde de plus, "lente"
```

#### `await` et concurrence

Dans `demarrageSequenciel`, l'exécution est suspendue pendant 2 secondes pour le premier `await`, puis pendant une seconde supplémentaire pour le second `await`. Le second minuteur n'est pas créé tant que le premier n'a pas déjà été déclenché, donc le code se termine après 3 secondes.

Dans `attenteSequencielle`, les deux minuteurs sont créés puis `await`.
Les minuteurs s'exécutent simultanément, ce qui signifie que le code se termine en 2 secondes plutôt qu'en 3, c'est-à-dire le minuteur le plus lent.
Cependant, les appels `await` s'exécutent toujours en série, ce qui signifie que le second `await` attend que le premier se termine. Dans ce cas, le résultat du minuteur le plus rapide est traité après celui du plus lent.

Si vous souhaitez effectuer en toute sécurité d'autres tâches après que deux ou plusieurs tâches se soient exécutées simultanément et soient terminées, vous devez attendre un appel à {{JSxRef("Promise.all()")}} ou {{JSxRef("Promise.allSettled()")}} avant cette tâche.

> [!WARNING]
> Les fonctions `attenteSequencielle` et `concurrent1` ne sont pas fonctionnellement équivalentes.
>
> Dans `attenteSequencielle`, si la promesse `rapide` est rompue avant que la promesse `lente` ne soit complétée, une erreur de promesse rompue non gérée est levée, que l'appelant ait configuré ou non une clause de capture.
>
> Dans `concurrent1`, `Promise.all` configure la chaîne de promesses en une seule fois, ce qui signifie que l'opération échoue rapidement indépendamment de l'ordre de rupture des promesses, et l'erreur se produit toujours dans la chaîne de promesses configurée, ce qui permet de la capturer de manière normale.

### Réécrire une chaîne de promesses avec une fonction asynchrone

Une API qui retourne une promesse ({{JSxRef("Promise")}}) entraîne une chaîne de promesses, et elle divise la fonction en plusieurs parties. Considérez le code suivant&nbsp;:

```js
function getProcessedData(url) {
  return downloadData(url) // retourne une promesse
    .catch((e) => downloadFallbackData(url)) // retourne une promesse
    .then((v) => processDataInWorker(v)); // retourne une promesse
}
```

il peut être réécrit avec une seule fonction asynchrone comme suit&nbsp;:

```js
async function getProcessedData(url) {
  let v;
  try {
    v = await downloadData(url);
  } catch (e) {
    v = await downloadFallbackData(url);
  }
  return processDataInWorker(v);
}
```

D'une autre manière, vous pouvez chaîner la promesse avec `catch()`&nbsp;:

```js
async function getProcessedData(url) {
  const v = await downloadData(url).catch((e) => downloadFallbackData(url));
  return processDataInWorker(v);
}
```

Dans les deux versions réécrites, remarquez qu'il n'y a pas d'instruction `await` après le mot-clé `return`, bien que ce soit également valide&nbsp;: la valeur de retour d'une fonction asynchrone est implicitement enveloppée dans {{JSxRef("Promise.resolve")}} — si ce n'est pas déjà une promesse elle-même (comme dans les exemples).

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- Le guide [des fonctions](/fr/docs/Web/JavaScript/Guide/Functions)
- Le guide [d'utilisation des promesses](/fr/docs/Web/JavaScript/Guide/Using_promises)
- [Les fonctions](/fr/docs/Web/JavaScript/Reference/Functions)
- L'objet natif {{JSxRef("AsyncFunction")}}
- [L'expression `async function`](/fr/docs/Web/JavaScript/Reference/Operators/async_function)
- La déclaration {{JSxRef("Statements/function", "function")}}
- La déclaration {{JSxRef("Statements/function*", "function*")}}
- La déclaration {{JSxRef("Statements/async_function*", "async function*")}}
- L'opérateur {{JSxRef("Operators/await", "await")}}
- L'objet natif {{JSxRef("Promise")}}
- [Décorer les fonctions JavaScript asynchrones <sup>(angl.)</sup>](https://innolitics.com/10x/javascript-decorators-for-promise-returning-functions/) sur innolitics.com (2016)
