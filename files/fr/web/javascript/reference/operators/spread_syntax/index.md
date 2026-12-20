---
title: Syntaxe de décomposition (...)
slug: Web/JavaScript/Reference/Operators/Spread_syntax
l10n:
  sourceCommit: 52efe757952fde32b197b8ae9395f8f2a3bc7a9f
---

La syntaxe de **décomposition (`...`)** permet d'étendre un itérable (par exemple un tableau ou une chaîne de caractères) en lieu et place de plusieurs arguments (pour les appels de fonctions) ou de plusieurs éléments (pour les littéraux de tableaux). Dans un littéral d'objet, la syntaxe de décomposition énumère les propriétés d'un objet et ajoute les paires clé-valeur à l'objet en cours de création.

La syntaxe de décomposition ressemble exactement à la syntaxe de repos. D'une certaine manière, la syntaxe de décomposition est l'opposée de la syntaxe de repos. La syntaxe de décomposition «&nbsp;développe&nbsp;» un tableau en ses éléments, tandis que la syntaxe de repos collecte plusieurs éléments et les «&nbsp;condense&nbsp;» en un seul élément. Voir [paramètres du reste](/fr/docs/Web/JavaScript/Reference/Functions/rest_parameters) et [propriété du reste](/fr/docs/Web/JavaScript/Reference/Operators/Destructuring#les_propriétés_du_reste_et_les_éléments_du_reste).

{{InteractiveExample("Démonstration JavaScript&nbsp;: Syntaxe de décomposition (...)")}}

```js interactive-example
function sum(x, y, z) {
  return x + y + z;
}

const numbers = [1, 2, 3];

console.log(sum(...numbers));
// Résultat attendu : 6

console.log(sum.apply(null, numbers));
// Résultat attendu : 6
```

## Syntaxe

```js-nolint
myFunction(a, ...iterableObj, b)
[1, ...iterableObj, '4', 'cinq', 6]
{ ...obj, key: 'valeur' }
```

### Paramètres

- `iterableObj`
  - : Une expression avec [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 2 (affectation) ou plus qui évalue un [itérable](/fr/docs/Web/JavaScript/Reference/Iteration_protocols#le_protocole_«_itérable_»).
- `obj`
  - : Une expression avec [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 2 (affectation) ou plus dont les propriétés énumérables propres sont copiées dans le littéral d'objet.

### Valeur de retour

La syntaxe de décomposition n'a pas de valeur de retour propre. Dans un appel ou un littéral de tableau, chaque valeur de `iterableObj` devient un argument ou un élément de tableau séparé. Dans un littéral d'objet, la décomposition copie les clés de propriété et leurs valeurs depuis `obj`.

## Description

La syntaxe de décomposition peut être utilisée lorsque tous les éléments d'un objet ou d'un tableau doivent être inclus dans un nouveau tableau ou objet, ou doivent être appliqués un par un dans la liste des arguments d'un appel de fonction. Il existe trois endroits distincts qui acceptent la syntaxe de décomposition&nbsp;:

- [Arguments de fonction](#la_décomposition_dans_les_appels_de_fonction) (`myFunction(a, ...iterableObj, b)`)
- [Littéraux de tableau](#la_décomposition_dans_les_littéraux_de_tableau) (`[1, ...iterableObj, '4', 'cinq', 6]`)
- [Littéraux d'objet](#la_décomposition_dans_les_littéraux_dobjet) (`{ ...obj, key: 'valeur' }`)

Bien que la syntaxe semble identique, elle comporte des sémantiques légèrement différentes.

Seules les valeurs [itérables](/fr/docs/Web/JavaScript/Reference/Iteration_protocols), comme {{JSxRef("Array")}} et {{JSxRef("String")}}, peuvent être décomposées dans les [initialisations de tableau](/fr/docs/Web/JavaScript/Reference/Operators/Array_initializer) et les listes d'arguments. De nombreux objets ne sont pas itérables, y compris tous les [objets simples](/fr/docs/Web/JavaScript/Reference/Global_Objects/Object) qui n'ont pas de méthode [`Symbol.iterator`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Symbol/iterator)&nbsp;:

```js example-bad
const obj = { cle1: "valeur1" };
const tableau = [...obj]; // TypeError: obj is not iterable
```

En revanche, la décomposition dans les [littéraux d'objet](/fr/docs/Web/JavaScript/Reference/Operators/Object_initializer) [énumère](/fr/docs/Web/JavaScript/Guide/Enumerability_and_ownership_of_properties#parcourir_les_propriétés_dun_objet) les propriétés propres de la valeur. Pour les tableaux typiques, tous les indices sont des propriétés propres énumérables, donc les tableaux peuvent être décomposés dans des objets.

```js
const tableau = [1, 2, 3];
const obj = { ...tableau }; // { 0: 1, 1: 2, 2: 3 }
```

Toutes les [primitives](/fr/docs/Web/JavaScript/Guide/Data_structures#les_valeurs_primitives) peuvent être décomposées dans des objets. Seules les chaînes de caractères ont des propriétés propres énumérables, et la décomposition de toute autre valeur ne crée pas de propriétés sur le nouvel objet.

```js
const obj = { ...true, ..."test", ...10 };
// { '0': 't', '1': 'e', '2': 's', '3': 't' }
```

Lors de l'utilisation de la syntaxe de décomposition pour les appels de fonction, soyez conscient de la possibilité de dépasser la limite de longueur des arguments du moteur JavaScript. Voir {{JSxRef("Function.prototype.apply()")}} pour plus de détails.

## Exemples

### La décomposition dans les appels de fonction

#### Remplacer `apply()`

Il est courant d'utiliser {{JSxRef("Function.prototype.apply()")}} dans les cas où vous souhaitez utiliser les éléments d'un tableau comme arguments d'une fonction.

```js
function maFonction(x, y, z) {}
const args = [0, 1, 2];
maFonction.apply(null, args);
```

Avec la syntaxe de décomposition, ce qui précède peut être écrit comme suit&nbsp;:

```js
function maFonction(x, y, z) {}
const args = [0, 1, 2];
maFonction(...args);
```

Tout argument dans la liste des arguments peut utiliser la syntaxe de décomposition, et la syntaxe de décomposition peut être utilisée plusieurs fois.

```js
function maFonction(v, w, x, y, z) {}
const args = [0, 1];
maFonction(-1, ...args, 2, ...[3]);
```

#### Appliquer pour l'opérateur `new`

Lors de l'appel d'un constructeur avec {{JSxRef("new")}}, il n'est pas possible d'utiliser **directement** un tableau et `apply()`, car `apply()` _appelle_ la fonction cible au lieu de la _construire_, ce qui signifie, entre autres, que [`new.target`](/fr/docs/Web/JavaScript/Reference/Operators/new.target) est `undefined`. Cependant, un tableau peut être facilement utilisé avec `new` grâce à la syntaxe de décomposition&nbsp;:

```js
const champsDate = [1970, 0, 1]; // 1 Jan 1970
const d = new Date(...champsDate);
```

### La décomposition dans les littéraux de tableau

#### Un littéral de tableau plus puissant

Sans la syntaxe de décomposition, la syntaxe des littéraux de tableau n'est plus suffisante pour créer un nouveau tableau en utilisant un tableau existant comme partie de celui-ci. À la place, du code impératif doit être utilisé en combinant plusieurs méthodes, y compris {{JSxRef("Array/push", "push()")}}, {{JSxRef("Array/splice", "splice()")}}, {{JSxRef("Array/concat", "concat()")}}, etc. Avec la syntaxe de décomposition, cela devient beaucoup plus succinct&nbsp;:

```js
const morceaux = ["shoulders", "knees"];
const paroles = ["head", ...morceaux, "and", "toes"];
//  ["head", "shoulders", "knees", "and", "toes"]
```

Tout comme la décomposition pour les listes d'arguments, `...` peut être utilisé n'importe où dans le littéral de tableau, et peut être utilisé plusieurs fois.

#### Copier un tableau

Vous pouvez utiliser la syntaxe de décomposition pour créer une {{Glossary("shallow copy", "copie superficielle")}} d'un tableau. Chaque élément du tableau conserve son identité sans être copié.

```js
const tab = [1, 2, 3];
const tab2 = [...tab]; // like tab.slice()

tab2.push(4);
// tab2 devient [1, 2, 3, 4]
// tab reste inchangé
```

La syntaxe de décomposition ne copie effectivement qu'un niveau d'un tableau. Par conséquent, elle peut ne pas convenir pour copier des tableaux multidimensionnels. Il en va de même avec {{JSxRef("Object.assign()")}} — aucune opération native en JavaScript ne fait de clonage profond. La méthode de l'API Web {{DOMxRef("Window.structuredClone", "structuredClone()")}} permet de copier en profondeur les valeurs de certains [types pris en charge](/fr/docs/Web/API/Web_Workers_API/Structured_clone_algorithm#types_pris_en_charge). Voir {{Glossary("shallow copy", "copie superficielle")}} pour plus de détails.

```js example-bad
const a = [[1], [2], [3]];
const b = [...a];

b.shift().shift();
// 1

// Oh non ! Maintenant, le tableau 'a' est également affecté :
console.log(a);
// [[], [2], [3]]
```

#### Une meilleure façon de concaténer des tableaux

{{JSxRef("Array.prototype.concat()")}} est souvent utilisé pour concaténer un tableau à la fin d'un tableau existant. Sans la syntaxe de décomposition, cela se fait ainsi&nbsp;:

```js
let tab1 = [0, 1, 2];
const tab2 = [3, 4, 5];

// Ajoute tous les éléments de tab2 à tab1
tab1 = tab1.concat(tab2);
```

Avec la syntaxe de décomposition, cela devient&nbsp;:

```js
let tab1 = [0, 1, 2];
const tab2 = [3, 4, 5];

tab1 = [...tab1, ...tab2];
// tab1 devient [0, 1, 2, 3, 4, 5]
```

{{JSxRef("Array.prototype.unshift()")}} est souvent utilisé pour insérer un tableau de valeurs au début d'un tableau existant. Sans la syntaxe de décomposition, cela se fait ainsi&nbsp;:

```js
const tab1 = [0, 1, 2];
const tab2 = [3, 4, 5];

//  Ajoute tous les éléments de tab2 au début de tab1
Array.prototype.unshift.apply(tab1, tab2);
console.log(tab1); // [3, 4, 5, 0, 1, 2]
```

Avec la syntaxe de décomposition, cela devient&nbsp;:

```js
let tab1 = [0, 1, 2];
const tab2 = [3, 4, 5];

tab1 = [...tab2, ...tab1];
console.log(tab1); // [3, 4, 5, 0, 1, 2]
```

> [!NOTE]
> Contrairement à `unshift()`, cela crée un nouveau `tab1`, au lieu de modifier le tableau `tab1` original sur place.

#### Ajouter conditionnellement des valeurs à un tableau

Vous pouvez rendre un élément présent ou absent dans un littéral de tableau, en fonction d'une condition, en utilisant un [opérateur conditionnel](/fr/docs/Web/JavaScript/Reference/Operators/Conditional_operator).

```js
const estEte = false;
const fruits = ["pomme", "banane", ...(estEte ? ["melon"] : [])];
// ['pomme', 'banane']
```

Lorsque la condition est `false`, nous étendons un tableau vide, de sorte que rien n'est ajouté au tableau final. Notez que c'est différent de ce qui suit&nbsp;:

```js
const fruits = ["pomme", "banane", estEte ? "melon" : undefined];
// ['pomme', 'banane', undefined]
```

Dans ce cas, un élément `undefined` supplémentaire est ajouté lorsque `estEte` est `false`, et cet élément est parcouru par des méthodes telles que {{JSxRef("Array.prototype.map()")}}.

### La décomposition dans les littéraux d'objet

#### Copier et fusionner des objets

Vous pouvez utiliser la syntaxe de décomposition pour fusionner plusieurs objets en un nouvel objet.

```js
const obj1 = { toto: "truc", x: 42 };
const obj2 = { truc: "machin", y: 13 };

const objFusionne = { ...obj1, ...obj2 };
// { toto: "truc", x: 42, truc: "machin", y: 13 }
```

Une seule décomposition crée une copie superficielle de l'objet original (mais sans les propriétés non énumérables et sans copier le prototype), similaire à [copier un tableau](#copier_un_tableau).

```js
const objClone = { ...obj1 };
// { toto: "truc", x: 42 }
```

#### Surcharger des propriétés

Lorsque un objet est décomposé dans un autre objet, ou lorsque plusieurs objets sont décomposés dans un seul objet, et que des propriétés portant le même nom sont rencontrées, la propriété prend la dernière valeur assignée tout en restant à la position où elle a été initialement définie.

```js
const obj1 = { toto: "truc", x: 42 };
const obj2 = { toto: "machin", y: 13 };

const objFusionne = { x: 41, ...obj1, ...obj2, y: 9 }; // { x: 42, toto: "machin", y: 9 }
```

#### Ajouter conditionnellement des propriétés à un objet

Vous pouvez rendre un élément présent ou absent dans un littéral d'objet, en fonction d'une condition, en utilisant un [opérateur conditionnel](/fr/docs/Web/JavaScript/Reference/Operators/Conditional_operator).

```js
const estEte = false;
const fruits = {
  pomme: 10,
  banane: 5,
  ...(estEte ? { melon: 30 } : {}),
};
// { pomme: 10, banane: 5 }
```

Le cas où la condition est `false` est un objet vide, de sorte que rien n'est étendu dans l'objet final. Notez que c'est différent du cas suivant&nbsp;:

```js
const fruits = {
  pomme: 10,
  banane: 5,
  melon: estEte ? 30 : undefined,
};
// { pomme: 10, banane: 5, melon: undefined }
```

Dans ce cas, la propriété `melon` est toujours présente et est parcourue par des méthodes telles que {{JSxRef("Object.keys()")}}.

Comme les primitives peuvent également être étendues dans des objets, et d'après l'observation que toutes les valeurs {{Glossary("falsy", "équivalentes à faux")}} n'ont pas de propriétés énumérables, vous pouvez simplement utiliser un opérateur [ET logique](/fr/docs/Web/JavaScript/Reference/Operators/Logical_AND)&nbsp;:

```js
const estEte = false;
const fruits = {
  pomme: 10,
  banane: 5,
  ...(estEte && { melon: 30 }),
};
```

Dans ce cas, si `estEte` est une valeur équivalente à faux, aucune propriété n'est créée sur l'objet `fruits`.

#### Comparer avec `Object.assign()`

Notez que {{JSxRef("Object.assign()")}} peut être utilisé pour muter un objet, alors que la syntaxe de décomposition ne le peut pas.

```js
const obj1 = { toto: "truc", x: 42 };
Object.assign(obj1, { x: 1337 });
console.log(obj1); // { toto: "truc", x: 1337 }
```

De plus, {{JSxRef("Object.assign()")}} déclenche les accesseurs sur l'objet cible, alors que la syntaxe de décomposition ne le fait pas.

```js
const objetAffecte = Object.assign(
  {
    set toto(val) {
      console.log(val);
    },
  },
  { toto: 1 },
);
// Journalise "1" ; objectAssign.toto est toujours le mutateur d'origine

const decompose = {
  set toto(val) {
    console.log(val);
  },
  ...{ toto: 1 },
};
// Rien n'est journalisé ; decompose.toto est 1
```

Vous ne pouvez pas réimplémenter naïvement la fonction {{JSxRef("Object.assign()")}} à l'aide d'une seule décomposition&nbsp;:

```js
const obj1 = { toto: "truc", x: 42 };
const obj2 = { toto: "machin", y: 13 };
const merge = (...objets) => ({ ...objets });

const objFusionne1 = merge(obj1, obj2);
// { 0: { toto: 'truc', x: 42 }, 1: { toto: 'machin', y: 13 } }

const objFusionne2 = merge({}, obj1, obj2);
// { 0: {}, 1: { toto: 'truc', x: 42 }, 2: { toto: 'machin', y: 13 } }
```

Dans l'exemple ci-dessus, la syntaxe de décomposition ne fonctionne pas comme on peut s'y attendre&nbsp;: elle décompose un _tableau_ d'arguments dans le littéral d'objet, en raison du paramètre de reste. Voici une implémentation de `merge` utilisant la syntaxe de décomposition, dont le comportement est similaire à {{JSxRef("Object.assign()")}}, sauf qu'elle ne déclenche pas les accesseurs et ne mutile aucun objet&nbsp;:

```js
const obj1 = { toto: "truc", x: 42 };
const obj2 = { toto: "machin", y: 13 };
const merge = (...objets) => objets.reduce((acc, cur) => ({ ...acc, ...cur }));

const objFusionne = merge(obj1, obj2);
// { toto: 'machin', x: 42, y: 13 }
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [Paramètres du reste](/fr/docs/Web/JavaScript/Reference/Functions/rest_parameters)
- [Propriétés du reste](/fr/docs/Web/JavaScript/Reference/Operators/Destructuring#les_propriétés_du_reste_et_les_éléments_du_reste)
- La méthode {{JSxRef("Function.prototype.apply()")}}
