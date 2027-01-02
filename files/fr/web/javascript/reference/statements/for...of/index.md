---
title: for...of
slug: Web/JavaScript/Reference/Statements/for...of
l10n:
  sourceCommit: a4fcf79b60471db6f148fa4ba36f2cdeafbbeb70
---

L'instruction **`for...of`** permet d'exécuter une boucle qui parcourt une séquence de valeurs provenant d'un [objet itérable](/fr/docs/Web/JavaScript/Reference/Iteration_protocols#le_protocole_«_itérable_»). Les objets itérables incluent les instances des objets intégrés tels que {{JSxRef("Array")}}, {{JSxRef("String")}}, {{JSxRef("TypedArray")}}, {{JSxRef("Map")}}, {{JSxRef("Set")}}, {{DOMxRef("NodeList")}} (et d'autres collections DOM), ainsi que l'objet {{JSxRef("Functions/arguments", "arguments")}}, les [générateurs](/fr/docs/Web/JavaScript/Reference/Global_Objects/Generator) produits par les [fonctions génératrices](/fr/docs/Web/JavaScript/Reference/Statements/function*), et les objets itérables définis par l'utilisateur·ice.

{{InteractiveExample("Démonstration JavaScript&nbsp;: instruction for...of")}}

```js interactive-example
const array = ["a", "b", "c"];

for (const element of array) {
  console.log(element);
}

// Résultat attendu : "a"
// Résultat attendu : "b"
// Résultat attendu : "c"
```

## Syntaxe

```js-nolint
for (variable of iterable)
  statement
```

- `variable`
  - : Reçoit une valeur de la séquence à chaque itération. Peut être soit une déclaration avec {{JSxRef("const")}}, {{JSxRef("let")}}, {{JSxRef("var")}}, {{JSxRef("using")}}, {{JSxRef("Statements/await_using", "await using")}}, ou une cible [d'affectation](/fr/docs/Web/JavaScript/Reference/Operators/Assignment) (par exemple, une variable déclarée précédemment, une propriété d'objet ou un [modèle de décomposition](/fr/docs/Web/JavaScript/Reference/Operators/Destructuring)). Les variables déclarées avec `var` ne sont pas locales à la boucle, c'est-à-dire qu'elles se trouvent dans la même portée que la boucle `for...of`.
- `iterable`
  - : Un objet itérable. La source de la séquence de valeurs sur laquelle la boucle opère.
- `statement`
  - : Une instruction à exécuter à chaque itération. Peut faire référence à `variable`. Vous pouvez utiliser un [bloc d'instructions](/fr/docs/Web/JavaScript/Reference/Statements/block) pour exécuter plusieurs instructions.

## Description

Une boucle `for...of` fonctionne sur les valeurs provenant d'un itérable une par une dans l'ordre séquentiel. Chaque opération de la boucle sur une valeur est appelée une _itération_, et on dit que la boucle _itère sur l'itérable_. Chaque itération exécute des instructions qui peuvent se référer à la valeur actuelle de la séquence.

Lorsque une boucle `for...of` itère sur un itérable, elle appelle d'abord la méthode [`[Symbol.iterator]()`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Symbol/iterator) de l'itérable, qui retourne un [itérateur](/fr/docs/Web/JavaScript/Reference/Iteration_protocols#le_protocole_«_itérateur_»), puis appelle de manière répétée la méthode [`next()`](/fr/docs/Web/JavaScript/Reference/Iteration_protocols#le_protocole_«_itérateur_») de l'itérateur résultant pour produire la séquence de valeurs à affecter à `variable`.

Une boucle `for...of` se termine lorsque l'itérateur a terminé (le résultat de `next()` est un objet avec `done: true`). Comme pour les autres instructions de boucle, vous pouvez utiliser des [instructions de contrôle de flux](/fr/docs/Web/JavaScript/Reference/Statements#contrôle_du_flux) à l'intérieur de `statement`&nbsp;:

- {{JSxRef("break")}} arrête l'exécution de `statement` et passe à la première instruction après la boucle.
- {{JSxRef("continue")}} arrête l'exécution de `statement` et passe à l'itération suivante de la boucle.

Si la boucle `for...of` se termine prématurément (par exemple, une instruction `break` est rencontrée ou une erreur est levée), la méthode [`return()`](/fr/docs/Web/JavaScript/Reference/Iteration_protocols#le_protocole_«_itérateur_») de l'itérateur est appelée pour effectuer tout nettoyage nécessaire.

La partie `variable` de `for...of` accepte tout ce qui peut se trouver avant l'opérateur `=`. Vous pouvez utiliser {{JSxRef("const")}} pour déclarer la variable tant qu'elle n'est pas réaffectée dans le corps de la boucle (elle peut changer entre les itérations, car ce sont deux variables distinctes). Sinon, vous pouvez utiliser {{JSxRef("let")}}.

```js
const iterable = [10, 20, 30];

for (let valeur of iterable) {
  valeur += 1;
  console.log(valeur);
}
// 11
// 21
// 31
```

> [!NOTE]
> Chaque itération crée une nouvelle variable. La réaffectation de la variable à l'intérieur du corps de la boucle n'affecte pas la valeur originale dans l'itérable (un tableau, dans ce cas).

Les variables déclarées avec la déclaration {{JSxRef("using")}} ou {{JSxRef("Statements/await_using", "await using")}} sont libérées à chaque fois qu'une itération de la boucle est terminée (et `await using` provoque un `await` implicite à la fin de l'itération). Cependant, si la boucle se termine prématurément, toutes les valeurs restantes dans l'itérable qui n'ont pas été visitées ne sont pas libérées (bien que la valeur actuelle le soit).

```js
const resources = [dbConnection1, dbConnection2, dbConnection3];

for (using dbConnection of resources) {
  dbConnection.query("...");
  // dbConnection est libéré ici
}
```

Vous pouvez utiliser la [décomposition](/fr/docs/Web/JavaScript/Reference/Operators/Destructuring) pour affecter plusieurs variables locales, ou utiliser un accesseur de propriété comme `for (x.y of iterable)` pour affecter la valeur à une propriété d'objet.

Cependant, une règle spéciale interdit d'utiliser `async` comme nom de variable. Il s'agit d'une syntaxe invalide&nbsp;:

```js-nolint example-bad
let async;
for (async of [1, 2, 3]); // SyntaxError: The left-hand side of a for-of loop may not be 'async'.
```

Cela permet d'éviter une ambiguïté syntaxique avec le code valide `for (async of => {};;)`, qui est une boucle {{JSxRef("for")}}.

De même, si vous utilisez la déclaration `using`, la variable ne peut pas s'appeler `of`&nbsp;:

```js-nolint example-bad
for (using of of []); // SyntaxError
```

Cela permet d'éviter une ambiguïté syntaxique avec le code valide `for (using of [])`, avant l'introduction de `using`.

## Exemples

### Itérer au travers d'un tableau

```js
const iterable = [10, 20, 30];

for (const valeur of iterable) {
  console.log(valeur);
}
// 10
// 20
// 30
```

### Itérer au travers d'une chaîne de caractères

Les chaînes de caractères sont [itérées par points de code Unicode](/fr/docs/Web/JavaScript/Reference/Global_Objects/String/Symbol.iterator).

```js
const iterable = "boo";

for (const valeur of iterable) {
  console.log(valeur);
}
// "b"
// "o"
// "o"
```

### Itérer au travers d'un `TypedArray`

```js
const iterable = new Uint8Array([0x00, 0xff]);

for (const valeur of iterable) {
  console.log(valeur);
}
// 0
// 255
```

### Itérer au travers d'une `Map`

```js
const iterable = new Map([
  ["a", 1],
  ["b", 2],
  ["c", 3],
]);

for (const entree of iterable) {
  console.log(entree);
}
// ['a', 1]
// ['b', 2]
// ['c', 3]

for (const [cle, valeur] of iterable) {
  console.log(valeur);
}
// 1
// 2
// 3
```

### Itérer au travers d'un `Set`

```js
const iterable = new Set([1, 1, 2, 2, 3, 3]);

for (const valeur of iterable) {
  console.log(valeur);
}
// 1
// 2
// 3
```

### Itérer au travers de l'objet `arguments`

Vous pouvez itérer sur l'objet {{JSxRef("Functions/arguments", "arguments")}} pour examiner tous les paramètres passés à une fonction.

```js
function toto() {
  for (const valeur of arguments) {
    console.log(valeur);
  }
}

toto(1, 2, 3);
// 1
// 2
// 3
```

### Itérer au travers d'une `NodeList`

L'exemple suivant ajoute une classe `read` aux paragraphes qui sont des descendants directs de l'élément HTML {{HTMLElement("article")}} en itérant sur une collection DOM {{DOMxRef("NodeList")}}.

```js
const paragraphesArticle = document.querySelectorAll("article > p");
for (const paragraphe of paragraphesArticle) {
  paragraphe.classList.add("read");
}
```

### Itérer au travers d'un itérable défini par l'utilisateur·ice

Itérer sur un objet avec une méthode `[Symbol.iterator]()` qui retourne un itérateur personnalisé&nbsp;:

```js
const iterable = {
  [Symbol.iterator]() {
    let i = 1;
    return {
      next() {
        if (i <= 3) {
          return { value: i++, done: false };
        }
        return { value: undefined, done: true };
      },
    };
  },
};

for (const valeur of iterable) {
  console.log(valeur);
}
// 1
// 2
// 3
```

Itérer sur un objet avec une méthode génératrice `[Symbol.iterator]()`&nbsp;:

```js
const iterable = {
  *[Symbol.iterator]() {
    yield 1;
    yield 2;
    yield 3;
  },
};

for (const valeur of iterable) {
  console.log(valeur);
}
// 1
// 2
// 3
```

_Les itérateurs itérables_ (itérateurs avec une méthode `[Symbol.iterator]()` qui retourne `this`) sont une technique assez courante pour rendre les itérateurs utilisables dans des syntaxes qui attendent des itérables, comme `for...of`.

```js
let i = 1;

const iterateur = {
  next() {
    if (i <= 3) {
      return { value: i++, done: false };
    }
    return { value: undefined, done: true };
  },
  [Symbol.iterator]() {
    return this;
  },
};

for (const valeur of iterateur) {
  console.log(valeur);
}
// 1
// 2
// 3
```

### Itérer au travers d'un générateur

```js
function* source() {
  yield 1;
  yield 2;
  yield 3;
}

const generateur = source();

for (const valeur of generateur) {
  console.log(valeur);
}
// 1
// 2
// 3
```

### Sortie anticipée

L'exécution de l'instruction `break` dans la première boucle provoque une sortie anticipée. L'itérateur n'est pas encore terminé, donc la deuxième boucle reprend là où la première s'est arrêtée.

```js
const source = [1, 2, 3];

const iterateur = source[Symbol.iterator]();

for (const valeur of iterateur) {
  console.log(valeur);
  if (valeur === 1) {
    break;
  }
  console.log("Cette chaîne de caractères n'est pas affichée.");
}
// 1

// Une autre boucle utilisant le même itérateur
// reprend là où la dernière s'est arrêtée.
for (const valeur of iterateur) {
  console.log(valeur);
}
// 2
// 3

// L'itérateur est épuisé.
// Cette boucle n'exécute aucune itération.
for (const valeur of iterateur) {
  console.log(valeur);
}
// [Pas de sortie]
```

Les générateurs implémentent la méthode {{JSxRef("Generator/return", "return()")}}, qui provoque un retour anticipé de la fonction génératrice lorsque la boucle se termine. Cela rend les générateurs non réutilisables entre les boucles.

```js example-bad
function* source() {
  yield 1;
  yield 2;
  yield 3;
}

const generateur = source();

for (const valeur of generateur) {
  console.log(valeur);
  if (valeur === 1) {
    break;
  }
  console.log("Cette chaîne de caractères n'est pas affichée.");
}
// 1

// Le générateur est épuisé.
// Cette boucle n'exécute aucune itération.
for (const valeur of generateur) {
  console.log(valeur);
}
// [Pas de sortie]
```

### Différence entre `for...of` et `for...in`

Les instructions `for...in` et `for...of` itèrent toutes deux sur quelque chose. La principale différence entre elles réside dans ce sur quoi elles itèrent.

L'instruction {{JSxRef("Statements/for...in", "for...in")}} itère sur les [propriétés de chaîne de caractères énumérables](/fr/docs/Web/JavaScript/Guide/Enumerability_and_ownership_of_properties) d'un objet, tandis que l'instruction `for...of` itère sur les valeurs que [l'objet itérable](/fr/docs/Web/JavaScript/Reference/Iteration_protocols#le_protocole_«_itérable_») définit comme devant être itérées.

L'exemple suivant montre la différence entre une boucle `for...of` et une boucle `for...in` lorsqu'elles sont utilisées avec un tableau ({{JSxRef("Array")}}).

```js
Object.prototype.objCustom = function () {};
Array.prototype.arrCustom = function () {};

const iterable = [3, 5, 7];
iterable.toto = "bonjour";

for (const i in iterable) {
  console.log(i);
}
// "0", "1", "2", "toto", "arrCustom", "objCustom"

for (const i in iterable) {
  if (Object.hasOwn(iterable, i)) {
    console.log(i);
  }
}
// "0" "1" "2" "toto"

for (const i of iterable) {
  console.log(i);
}
// 3 5 7
```

L'objet `iterable` hérite des propriétés `objCustom` et `arrCustom` parce qu'il contient à la fois `Object.prototype` et `Array.prototype` dans sa [chaîne de prototypes](/fr/docs/Web/JavaScript/Guide/Inheritance_and_the_prototype_chain).

La boucle `for...in` ne consigne que les [propriétés énumérables](/fr/docs/Web/JavaScript/Guide/Enumerability_and_ownership_of_properties) de l'objet `iterable`. Elle ne consigne pas les _éléments_ du tableau `3`, `5`, `7` ou `"bonjour"` parce qu'ils ne sont pas des _propriétés_ — ce sont des _valeurs_. Elle consigne les _indices_ du tableau ainsi que `arrCustom` et `objCustom`, qui sont des propriétés réelles. Si vous ne comprenez pas pourquoi ces propriétés sont itérées, il existe une explication plus détaillée sur la façon dont [l'itération des tableaux et `for...in`](/fr/docs/Web/JavaScript/Reference/Statements/for...in#itération_des_tableaux_et_for...in) fonctionne.

La deuxième boucle est similaire à la première, mais elle utilise {{JSxRef("Object.hasOwn()")}} pour vérifier si la propriété énumérable trouvée est propre à l'objet, c'est-à-dire non héritée. Si c'est le cas, la propriété est consignée. Les propriétés `0`, `1`, `2` et `toto` sont consignées parce qu'elles sont propres à l'objet. Les propriétés `arrCustom` et `objCustom` ne sont pas consignées parce qu'elles sont héritées.

La boucle `for...of` itère et consigne les _valeurs_ que `iterable`, en tant que tableau (qui est [itérable](/fr/docs/Web/JavaScript/Reference/Global_Objects/Array/Symbol.iterator)), définit comme devant être itérées. Les _éléments_ de l'objet `3`, `5`, `7` sont affichés, mais aucune des _propriétés_ de l'objet ne l'est.

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- La méthode {{JSxRef("Array.prototype.forEach()")}}
- La méthode {{JSxRef("Map.prototype.forEach()")}}
- La méthode statique {{JSxRef("Object.entries()")}}
