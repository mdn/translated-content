---
title: Décomposition
slug: Web/JavaScript/Reference/Operators/Destructuring
l10n:
  sourceCommit: 5d53607e3645a456fce6564424823169157b74b1
---

La syntaxe de **décomposition** est une syntaxe JavaScript qui permet d'extraire des valeurs à partir de tableaux, ou des propriétés à partir d'objets, dans des variables distinctes. Elle peut être utilisée dans des emplacements qui reçoivent des données (comme le côté gauche d'une affectation ou n'importe où qui crée de nouvelles liaisons d'identificateurs).

{{InteractiveExample("Démonstration JavaScript&nbsp;: Décomposition", "taller")}}

```js interactive-example
let a, b, rest;
[a, b] = [10, 20];

console.log(a);
// Résultat attendu : 10

console.log(b);
// Résultat attendu : 20

[a, b, ...rest] = [10, 20, 30, 40, 50];

console.log(rest);
// Résultat attendu : Array [30, 40, 50]
```

## Syntaxe

```js-nolint
const [a, b] = array;
const [a, , b] = array;
const [a = aDefault, b] = array;
const [a, b, ...rest] = array;
const [a, , b, ...rest] = array;
const [a, b, ...{ pop, push }] = array;
const [a, b, ...[c, d]] = array;

const { a, b } = obj;
const { a: a1, b: b1 } = obj;
const { a: a1 = aDefault, b = bDefault } = obj;
const { a, b, ...rest } = obj;
const { a: a1, b: b1, ...rest } = obj;
const { [key]: a } = obj;

let a, b, a1, b1, c, d, rest, pop, push;
[a, b] = array;
[a, , b] = array;
[a = aDefault, b] = array;
[a, b, ...rest] = array;
[a, , b, ...rest] = array;
[a, b, ...{ pop, push }] = array;
[a, b, ...[c, d]] = array;

({ a, b } = obj); // les parenthèses sont requises
({ a: a1, b: b1 } = obj);
({ a: a1 = aDefault, b = bDefault } = obj);
({ a, b, ...rest } = obj);
({ a: a1, b: b1, ...rest } = obj);
```

## Description

Les expressions littérales d'objet et de tableau fournissent un moyen simple de créer des ensembles de données _ad hoc_.

```js
const tableau = [a, b, c];
```

La décomposition utilise une syntaxe similaire mais l'utilise du côté gauche de l'affectation à la place. Elle effectue l'opération inverse d'une déclaration de tableau, en déclarant chaque élément de la collection comme une variable distincte.

```js
const tableau = [1, 2, 3];
const [a, b, c] = tableau;
// a = 1, b = 2, c = 3
```

Pour les objets, comparez les deux paires de lignes ci-dessous, et voyez comment il y a une correspondance directe dans chaque paire.

```js
const obj = { a, b, c };
const { a, b, c } = obj;
// Équivalent à :
// const a = obj.a, b = obj.b, c = obj.c;

const obj = { prop1: x, prop2: y, prop3: z };
const { prop1: x, prop2: y, prop3: z } = obj;
// Équivalent à :
// const x = obj.prop1, y = obj.prop2, z = obj.prop3;
```

Cette capacité est similaire aux fonctionnalités présentes dans des langages tels que Perl et Python.

Pour les fonctionnalités spécifiques à la décomposition de tableaux ou d'objets, reportez-vous aux [exemples](#exemples) ci-dessous.

### Liaison et affectation

Pour la décomposition des objets et des tableaux, il existe deux types de modèles de décomposition&nbsp;: le modèle de _{{Glossary("binding", "liaison")}}_ et le modèle _d'affectation_, avec des syntaxes légèrement différentes.

Dans les modèles de liaison, le modèle commence par un mot-clé de déclaration (`var`, `let` ou `const`). Ensuite, chaque propriété individuelle doit soit être liée à une variable, soit être décomposée davantage.

```js
const obj = { a: 1, b: { c: 2 } };
const {
  a,
  b: { c: d },
} = obj;
// Deux variables sont liées : `a` et `d`
```

Toutes les variables partagent la même déclaration, donc si vous voulez que certaines variables puissent être réaffectées mais que d'autres soient en lecture seule, vous devez peut-être décomposer deux fois — une fois avec `let`, une fois avec `const`.

```js
const obj = { a: 1, b: { c: 2 } };
const { a } = obj; // a est constante
let {
  b: { c: d },
} = obj; // d peut être réaffectée
```

Dans de nombreuses autres syntaxes où le langage lie une variable pour vous, vous pouvez utiliser un modèle de décomposition de liaison. Ceux-ci incluent&nbsp;:

- La variable de boucle des boucles {{JSxRef("Statements/for...in", "for...in")}}, {{JSxRef("Statements/for...of", "for...of")}} et {{JSxRef("Statements/for-await...of", "for await...of")}}&nbsp;;
- Les paramètres de [fonction](/fr/docs/Web/JavaScript/Reference/Functions)&nbsp;;
- La variable de liaison du {{JSxRef("Statements/try...catch", "catch")}}.

Dans les modèles d'affectation, le modèle ne commence pas par un mot-clé. Chaque propriété décomposée est affectée à une cible d'affectation — qui peut soit être déclarée au préalable avec `var` ou `let`, soit être une propriété d'un autre objet — en général, tout ce qui peut apparaître sur le côté gauche d'une expression d'affectation.

```js
const nombres = [];
const obj = { a: 1, b: 2 };
({ a: nombres[0], b: nombres[1] } = obj);
// Les propriétés `a` et `b` sont affectées aux propriétés de `nombres`
```

> [!NOTE]
> Les parenthèses `( ... )` autour de l'instruction d'affectation sont obligatoires lorsque vous utilisez la décomposition d'objet littéral sans déclaration.
>
> `{ a, b } = { a: 1, b: 2 }` n'est pas une syntaxe valide en tant qu'instruction autonome, car le `{ a, b }` du côté gauche est considéré comme un bloc et non comme un objet littéral selon les règles des [instructions d'expression](/fr/docs/Web/JavaScript/Reference/Statements/Expression_statement). Cependant, `({ a, b } = { a: 1, b: 2 })` est valide, tout comme `const { a, b } = { a: 1, b: 2 }`.
>
> Si votre style de codage n'inclut pas de point-virgule final, l'expression `( ... )` doit être précédée d'un point-virgule, sinon elle peut être utilisée pour exécuter une fonction sur la ligne précédente.

Notez que le _modèle de liaison_ équivalent du code ci-dessus n'est pas une syntaxe valide&nbsp;:

```js-nolint example-bad
const nombres = [];
const obj = { a: 1, b: 2 };
const { a: nombres[0], b: nombres[1] } = obj;

// C'est équivalent à :
//   const nombres[0] = obj.a;
//   const nombres[1] = obj.b;
// Ce qui n'est définitivement pas valide.
```

Vous ne pouvez utiliser les modèles d'affectation que comme côté gauche de l'opérateur [d'affectation](/fr/docs/Web/JavaScript/Reference/Operators/Assignment). Vous ne pouvez pas les utiliser avec des opérateurs d'affectation composés tels que `+=` ou `*=`.

### Valeur par défaut

Chaque propriété décomposée peut avoir une _valeur par défaut_. La valeur par défaut est utilisée lorsque la propriété n'est pas présente ou a la valeur `undefined`. Elle n'est pas utilisée si la propriété a la valeur `null`.

```js
const [a = 1] = []; // a est 1
const { b = 2 } = { b: undefined }; // b est 2
const { c = 2 } = { c: null }; // c est null
```

La valeur par défaut peut être n'importe quelle expression. Elle n'est évaluée que lorsque c'est nécessaire.

```js
const { b = console.log("hey") } = { b: 2 };
// Ne journalise rien, car `b` est défini et il n'est pas nécessaire
// d'évaluer la valeur par défaut.
```

### Les propriétés du reste et les éléments du reste

Vous pouvez terminer un modèle de décomposition avec une propriété du reste `...rest`. Pour la décomposition de tableau, elle collecte les éléments restants de l'itérable dans un nouveau tableau appelé `rest` (ou tout autre nom que vous lui donnez). Pour la décomposition d'objet, elle copie toutes les propriétés propres énumérables de l'objet qui n'ont pas déjà été extraites par le modèle de décomposition dans un nouvel objet appelé `rest`.

Plus formellement, la syntaxe `...rest` est appelée «&nbsp;éléments du reste&nbsp;» dans la décomposition de tableau et «&nbsp;propriétés du reste&nbsp;» dans la décomposition d'objet, mais nous les appelons souvent collectivement «&nbsp;propriétés du reste&nbsp;».

```js
const { a, ...autres } = { a: 1, b: 2, c: 3 };
console.log(autres); // { b: 2, c: 3 }

const [premier, ...autres2] = [1, 2, 3];
console.log(autres2); // [2, 3]
```

La propriété du reste doit être la dernière dans le modèle, et ne doit pas avoir de virgule finale.

```js-nolint example-bad
const [a, ...b,] = [1, 2, 3];

// SyntaxError: rest element may not have a trailing comma
// Toujours considérer l'utilisation de l'opérateur de reste comme le dernier élément
```

Comme pour toute autre fonctionnalité du langage JavaScript, il n'y a pas de copie profonde implicite. La propriété du reste crée un nouvel objet (ou tableau), mais toutes ses valeurs membres, si ce sont des références d'objet, restent les mêmes.

## Exemples

### Décomposer un tableau

#### Affectation de variables simple

```js
const toto = ["un", "deux", "trois"];

const [rouge, jaune, vert] = toto;
console.log(rouge); // "un"
console.log(jaune); // "deux"
console.log(vert); // "trois"
```

#### Décomposer avec plus d'éléments que la source

Dans une décomposition de tableau à partir d'un tableau de longueur _N_ défini sur le côté droit de l'affectation, si le nombre de variables définies sur le côté gauche de l'affectation est supérieur à _N_, seules les _N_ premières variables reçoivent des valeurs. Les valeurs des variables restantes ne sont pas définies.

```js
const toto = ["un", "deux"];

const [rouge, jaune, vert, bleu] = toto;
console.log(rouge); // "un"
console.log(jaune); // "deux"
console.log(vert); // undefined
console.log(bleu); // undefined
```

#### Permuter les variables

Vous pouvez permuter les valeurs de deux variables dans une seule expression de décomposition.

Sans décomposition, permuter deux valeurs nécessite une variable temporaire (ou, dans certains langages bas niveau, le [truc XOR-swap <sup>(angl.)</sup>](https://en.wikipedia.org/wiki/XOR_swap_algorithm)).

```js
let a = 1;
let b = 3;

[a, b] = [b, a];
console.log(a); // 3
console.log(b); // 1

const tableau = [1, 2, 3];
[tableau[2], tableau[1]] = [tableau[1], tableau[2]];
console.log(tableau); // [1, 3, 2]
```

#### Décomposer un tableau retourné par une fonction

Il a toujours été possible de retourner un tableau depuis une fonction. La décomposition peut rendre le travail avec une valeur de retour de tableau plus concis.

Dans cet exemple, `f()` retourne les valeurs `[1, 2]` comme sortie, qui peuvent être décomposées en une seule ligne avec la décomposition.

```js
function f() {
  return [1, 2];
}

const [a, b] = f();
console.log(a); // 1
console.log(b); // 2
```

#### Ignorer certaines valeurs retournées

Vous pouvez ignorer les valeurs de retour qui ne vous intéressent pas&nbsp;:

```js
function f() {
  return [1, 2, 3];
}

const [a, , b] = f();
console.log(a); // 1
console.log(b); // 3

const [c] = f();
console.log(c); // 1
```

Vous pouvez également ignorer toutes les valeurs retournées&nbsp;:

```js
[, ,] = f();
```

Cependant, dans ce cas, il est probablement plus clair d'appeler simplement la fonction et de ne pas utiliser la décomposition du tout. Vous n'êtes pas obligé d'utiliser la valeur de retour.

#### Utiliser un modèle de liaison comme propriété de reste

La propriété de reste de la décomposition de tableau peut être un autre modèle de liaison de tableau ou d'objet. La décomposition interne décompose à partir du tableau créé après avoir collecté les éléments restants, donc vous ne pouvez pas accéder à des propriétés présentes sur l'itérable original de cette manière.

```js
const [a, b, ...{ longueur }] = [1, 2, 3];
console.log(a, b, longueur); // 1 2 1
```

```js
const [a, b, ...[c, d]] = [1, 2, 3, 4];
console.log(a, b, c, d); // 1 2 3 4
```

Ces modèles de liaison peuvent même être imbriqués, tant que chaque propriété de reste est la dernière de la liste.

```js
const [a, b, ...[c, d, ...[e, f]]] = [1, 2, 3, 4, 5, 6];
console.log(a, b, c, d, e, f); // 1 2 3 4 5 6
```

En revanche, la décomposition d'objet ne peut avoir qu'un identifiant (ou un accès à une propriété dans les modèles d'affectation) comme propriété de reste.

```js-nolint example-bad
const { a, ...{ b } } = { a: 1, b: 2 };
// SyntaxError: `...` must be followed by an identifier in declaration contexts

let a, b;
({ a, ...{ b } } = { a: 1, b: 2 });
// SyntaxError: `...` must be followed by an assignable reference in assignment contexts
```

#### Décomposer les valeurs d'une correspondance d'expression rationnelle

Lorsque la méthode d'expression rationnelle {{JSxRef("RegExp/exec", "exec()")}} trouve une correspondance, elle retourne un tableau contenant d'abord la portion entière de la chaîne de caractères correspondant à la correspondance, puis les portions de la chaîne de caractères correspondant à chaque groupe entre parenthèses dans l'expression rationnelle. La décomposition permet de déballer facilement les parties de ce tableau, en ignorant la correspondance complète si elle n'est pas nécessaire.

```js
function parseProtocol(url) {
  const parsedURL = /^(\w+):\/\/([^/]+)\/(.*)$/.exec(url);
  if (!parsedURL) {
    return false;
  }
  console.log(parsedURL);
  // ["https://developer.mozilla.org/fr/docs/Web/JavaScript",
  // "https", "developer.mozilla.org", "fr/docs/Web/JavaScript"]

  const [, protocol, fullHost, fullPath] = parsedURL;
  return protocol;
}

console.log(
  parseProtocol("https://developer.mozilla.org/fr/docs/Web/JavaScript"),
);
// "https"
```

#### Utiliser la décomposition de tableau sur tout itérable

La décomposition de tableau appelle le [protocole itérable](/fr/docs/Web/JavaScript/Reference/Iteration_protocols) du côté droit. Par conséquent, tout itérable, pas nécessairement des tableaux, peut être décomposé.

```js
const [a, b] = new Map([
  [1, 2],
  [3, 4],
]);
console.log(a, b); // [1, 2] [3, 4]
```

Les objets non itérables ne peuvent pas être décomposés comme des tableaux.

```js example-bad
const obj = { 0: "a", 1: "b", length: 2 };
const [a, b] = obj;
// TypeError: obj is not iterable
```

Les itérables ne sont parcourus que jusqu'à ce que toutes les liaisons soient affectées.

```js
const obj = {
  *[Symbol.iterator]() {
    for (const v of [0, 1, 2, 3]) {
      console.log(v);
      yield v;
    }
  },
};
const [a, b] = obj; // Journalise uniquement 0 et 1
```

La liaison de reste est évaluée de manière anticipée et crée un nouveau tableau, au lieu d'utiliser l'ancien itérable.

```js
const obj = {
  *[Symbol.iterator]() {
    for (const v of [0, 1, 2, 3]) {
      console.log(v);
      yield v;
    }
  },
};
const [a, b, ...rest] = obj; // Journalise 0 1 2 3
console.log(rest); // [2, 3] (un tableau)
```

### Décomposer un objet

#### Affectation simple

```js
const utilisateur = {
  id: 42,
  estVerifie: true,
};

const { id, estVerifie } = utilisateur;

console.log(id); // 42
console.log(estVerifie); // true
```

#### Affecter à de nouvelles variables

Une propriété peut être décomposée à partir d'un objet et affectée à une variable avec un nom différent de la propriété de l'objet.

```js
const o = { p: 42, q: true };
const { p: toto, q: truc } = o;

console.log(toto); // 42
console.log(truc); // true
```

Ici, par exemple, `const { p: toto } = o` prend de l'objet `o` la propriété nommée `p` et l'affecte à une variable locale nommée `toto`.

#### Affecter à de nouvelles variables et fournir des valeurs par défaut

Une propriété peut à la fois&nbsp;:

- Être décomposée à partir d'un objet et affectée à une variable avec un nom différent.
- Se voir affecter une valeur par défaut au cas où la valeur décomposée est `undefined`.

```js
const { a: aa = 10, b: bb = 5 } = { a: 3 };

console.log(aa); // 3
console.log(bb); // 5
```

#### Décomposer les propriétés des objets passés en paramètre d'une fonction

Les objets passés en paramètre d'une fonction peuvent également être décomposés en variables, qui peuvent ensuite être utilisées dans le corps de la fonction.
Comme pour l'affectation d'objets, la syntaxe de décomposition permet à la nouvelle variable d'avoir le même nom ou un nom différent de la propriété d'origine, et d'affecter des valeurs par défaut dans le cas où l'objet d'origine ne définit pas la propriété.

Considérons cet objet, qui contient des informations sur un·e utilisateur·ice.

```js
const utilisateur = {
  id: 42,
  nomAffiche: "jdoe",
  nomComplet: {
    prenom: "Jane",
    nomFamille: "Doe",
  },
};
```

Ici, nous montrons comment décomposer une propriété de l'objet passé en une variable portant le même nom.
La valeur du paramètre `{ id }` indique que la propriété `id` de l'objet passé à la fonction doit être décomposée en une variable portant le même nom, qui peut ensuite être utilisée dans le corps de la fonction.

```js
function idUtilisateur({ id }) {
  return id;
}

console.log(idUtilisateur(utilisateur)); // 42
```

Vous pouvez définir le nom de la variable décomposée.
Ici, nous décomposons la propriété nommée `nomAffiche`, et la renommons en `dname` pour l'utiliser dans le corps de la fonction.

```js
function nomAfficheUtilisateur({ nomAffiche: dname }) {
  return dname;
}

console.log(nomAfficheUtilisateur(utilisateur)); // "jdoe"
```

Les objets imbriqués peuvent également être décomposés.
L'exemple ci-dessous montre la propriété `nomComplet.prenom` décomposée en une variable appelée `name`.

```js
function quiEst({ nomAffiche, nomComplet: { prenom: name } }) {
  return `${nomAffiche} est ${name}`;
}

console.log(quiEst(utilisateur)); // "jdoe est Jane"
```

#### Définir une valeur par défaut pour un paramètre de fonction

Des valeurs par défaut peuvent être définies à l'aide de `=`, et sont utilisées comme valeurs de variable si une propriété définie n'existe pas dans l'objet passé.

Ci-dessous, nous montrons une fonction où la taille par défaut est `'large'`, les coordonnées par défaut sont `x: 0, y: 0` et le rayon par défaut est 25.

```js
function dessinerGraphique({
  taille = "large",
  coordonnees = { x: 0, y: 0 },
  rayon = 25,
} = {}) {
  console.log(taille, coordonnees, rayon);
  // faire un dessin de graphique
}

dessinerGraphique({
  coordonnees: { x: 18, y: 30 },
  rayon: 30,
});
```

Dans la signature de fonction pour `dessinerGraphique` ci-dessus, le côté gauche déstructuré a une valeur par défaut d'un objet vide `= {}`.

Vous avez également pu écrire la fonction sans cette valeur par défaut. Cependant, si vous omettez cette valeur par défaut, la fonction recherche au moins un argument à fournir lors de l'appel, alors que dans sa forme actuelle, vous pouvez appeler `dessinerGraphique()` sans fournir de paramètres. Sinon, vous devez au moins fournir un objet littéral vide.

Pour plus d'informations, voir [Paramètres par défaut > Affecter une valeur par défaut à un paramètre décomposé](/fr/docs/Web/JavaScript/Reference/Functions/Default_parameters#affecter_une_valeur_par_défaut_à_un_paramètre_décomposé).

#### Décomposer les objets imbriqués et les tableaux

```js
const metadata = {
  title: "Scratchpad",
  translations: [
    {
      locale: "de",
      localizationTags: [],
      lastEdit: "2014-04-14T08:43:37",
      url: "/de/docs/Tools/Scratchpad",
      title: "JavaScript-Umgebung",
    },
  ],
  url: "/en-US/docs/Tools/Scratchpad",
};

const {
  title: englishTitle, // renommage
  translations: [
    {
      title: localeTitle, // renommage
    },
  ],
} = metadata;

console.log(englishTitle); // "Scratchpad"
console.log(localeTitle); // "JavaScript-Umgebung"
```

#### Itération `for...of` et déstructuration

```js
const personnes = [
  {
    name: "Mike Smith",
    family: {
      mother: "Jane Smith",
      father: "Harry Smith",
      sister: "Samantha Smith",
    },
    age: 35,
  },
  {
    name: "Tom Jones",
    family: {
      mother: "Norah Jones",
      father: "Richard Jones",
      brother: "Howard Jones",
    },
    age: 25,
  },
];

for (const {
  name: n,
  family: { father: f },
} of personnes) {
  console.log(`Nom : ${n}, Père : ${f}`);
}

// "Nom : Mike Smith, Père : Harry Smith"
// "Nom : Tom Jones, Père : Richard Jones"
```

#### Noms de propriétés calculés et déstructuration

Les noms de propriétés calculés, comme sur les [objets littéraux](/fr/docs/Web/JavaScript/Reference/Operators/Object_initializer#noms_de_propriétés_calculés), peuvent être utilisés avec la déstructuration.

```js
const cle = "z";
const { [cle]: toto } = { z: "truc" };

console.log(toto); // "truc"
```

#### Nom de propriété invalide en JavaScript

La décomposition peut être utilisée avec des noms de propriétés qui ne sont pas des {{Glossary("Identifier", "identifiers")}} JavaScript valides en fournissant un identifiant alternatif qui est valide.

```js
const toto = { "machin-bidule": true };
const { "machin-bidule": machinBidule } = toto;

console.log(machinBidule); // true
```

### Décomposer les valeurs primitives

La décomposition d'objet est presque équivalente à [l'accesseur de propriétés](/fr/docs/Web/JavaScript/Reference/Operators/Property_accessors). Cela signifie que si vous essayez de décomposer une valeur primitive, la valeur est enveloppée dans l'objet wrapper correspondant et la propriété est accessible sur cet objet wrapper.

```js
const { a, estFixe } = 1;
console.log(a, estFixe); // undefined ƒ toFixed() { [native code] }
```

Comme les accesseurs de propriétés, la décomposition de `null` ou `undefined` déclenche une {{JSxRef("TypeError")}}.

```js example-bad
const { a } = undefined; // TypeError: Cannot destructure property 'a' of 'undefined' as it is undefined.
const { b } = null; // TypeError: Cannot destructure property 'b' of 'null' as it is null.
```

Cela se produit même lorsque le modèle est vide.

```js example-bad
const {} = null; // TypeError: Cannot destructure 'null' as it is null.
```

#### Décomposer les tableaux et les objets combinés

La décomposition des tableaux et des objets peut être combinée. Supposons que vous souhaitiez le troisième élément du tableau `props` ci-dessous, puis que vous souhaitiez la propriété `nom` de l'objet, vous pouvez faire ce qui suit&nbsp;:

```js
const props = [
  { id: 1, nom: "Machin" },
  { id: 2, nom: "Bidule" },
  { id: 3, nom: "MachinBidule" },
];

const [, , { nom }] = props;

console.log(nom); // "MachinBidule"
```

#### La chaîne de prototypes est consultée lors de la décomposition de l'objet

Lors de la décomposition d'un objet, si une propriété n'est pas accessible en elle-même, la recherche continue le long de la chaîne de prototypes.

```js
const obj = {
  self: "123",
  __proto__: {
    prot: "456",
  },
};
const { self, prot } = obj;

console.log(self); // "123"
console.log(prot); // "456"
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [Les opérateurs d'affectation](/fr/docs/Web/JavaScript/Reference/Operators#opérateurs_daffectation)
- [ES6 en profondeur&nbsp;: La décomposition <sup>(angl.)</sup>](https://hacks.mozilla.org/2015/05/es6-in-depth-destructuring/) sur hacks.mozilla.org (2015)
