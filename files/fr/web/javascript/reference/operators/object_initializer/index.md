---
title: Initialisation d'objet (littéral d'objet)
slug: Web/JavaScript/Reference/Operators/Object_initializer
l10n:
  sourceCommit: 52efe757952fde32b197b8ae9395f8f2a3bc7a9f
---

Une **initialisation d'objet**, aussi appelée **littéral d'objet**, est une liste séparée par des virgules de zéro ou plusieurs paires de noms de propriétés et de valeurs associées d'un objet, entourée d'accolades (`{}`). Les objets peuvent également être initialisés en utilisant {{JSxRef("Object.create()")}} ou [en invoquant une fonction constructeur](/fr/docs/Web/JavaScript/Guide/Working_with_objects#utiliser_les_constructeurs) avec l'opérateur {{JSxRef("new")}}.

{{InteractiveExample("Démonstration JavaScript&nbsp;: initialisation d'objet", "taller")}}

```js interactive-example
const object1 = { a: "toto", b: 42, c: {} };

console.log(object1.a);
// Résultat attendu : "toto"

const a = "toto";
const b = 42;
const c = {};
const object2 = { a: a, b: b, c: c };

console.log(object2.b);
// Résultat attendu : 42

const object3 = { a, b, c };

console.log(object3.a);
// Résultat attendu : "toto"
```

## Syntaxe

```js-nolint
o = {
  a: "toto",
  b: 42,
  c: {},
  1: "propriété littérale de nombre",
  "toto:truc": "propriété littérale de chaîne de caractères",

  shorthandProperty,

  method(parameters) {
    // …
  },

  get property() {},
  set property(value) {},

  [expression]: "propriété calculée",

  __proto__: prototype,

  ...spreadProperty,
};
```

### Nouvelles notations ECMAScript 2015 (ES6)

ECMAScript 2015 (ES6) introduit de nouvelles notations. Pour plus d'informations sur la compatibilité de ces notations avec les différents environnements, se référer au tableau de compatibilité ci-après.

```js
// Raccourcis pour les noms de propriétés (ES2015)
var a = "toto",
  b = 42,
  c = {};
var o = { a, b, c };

// Raccourcis pour les noms de méthodes(ES2015)
var o = {
  property(paramètres) {},
};

// Noms calculés pour les propriétés (ES2015)
var prop = "toto";
var o = {
  [prop]: "hey",
  ["tr" + "uc"]: "ho",
};
```

## Description

Une initialisation d'objet est une expression qui décrit l'initialisation d'un objet ({{JSxRef("Object")}}). Les objets sont constitués de _propriétés_, qui sont utilisées pour décrire un objet. Les valeurs des propriétés d'objet peuvent contenir soit des types de données {{Glossary("Primitive", "primitifs")}}, soit d'autres objets.

### Littéral d'objet et JSON

La syntaxe du littéral d'objet n'est pas la même que la **J**ava**S**cript **O**bject **N**otation ({{Glossary("JSON")}}). Bien qu'elles se ressemblent, il existe des différences entre elles&nbsp;:

- Le JSON _n'autorise_ la définition des propriétés qu'en utilisant la syntaxe `"property": value`. Le nom de la propriété doit être entre guillemets doubles, et la définition ne peut pas être une forme abrégée. Les noms de propriétés calculés ne sont pas non plus autorisés.
- Les valeurs des propriétés d'objet JSON ne peuvent être que des chaînes de caractères, des nombres, `true`, `false`, `null`, des tableaux ou un autre objet JSON. Cela signifie que le JSON ne peut pas exprimer de méthodes ou d'objets non simples comme {{JSxRef("Map")}} ou {{JSxRef("RegExp")}}.
- Dans le JSON, `"__proto__"` est une clé de propriété normale. Dans un littéral d'objet, elle [définit le prototype de l'objet](#mutateur_du_prototype).

Le JSON est un _sous-ensemble strict_ de la syntaxe du littéral d'objet, ce qui signifie que tout texte JSON valide peut être analysé comme un littéral d'objet, et ne provoque probablement pas d'erreurs de syntaxe. La seule exception est que la syntaxe du littéral d'objet interdit les clés `__proto__` en double, ce qui ne s'applique pas à {{JSxRef("JSON.parse()")}}. Ce dernier traite `__proto__` comme une propriété normale et prend la dernière occurrence comme valeur de la propriété. Le seul moment où la valeur de l'objet qu'ils représentent (c'est-à-dire leur sémantique) diffère est également lorsque la source contient la clé `__proto__` — pour les littéraux d'objet, elle définit le prototype de l'objet&nbsp;; pour le JSON, c'est une propriété normale.

```js
console.log(JSON.parse('{ "__proto__": 0, "__proto__": 1 }')); // {__proto__: 1}
console.log({ "__proto__": 0, "__proto__": 1 }); // SyntaxError: Duplicate __proto__ fields are not allowed in object literals

console.log(JSON.parse('{ "__proto__": {} }')); // { __proto__: {} }
console.log({ "__proto__": {} }); // {} (avec {} comme prototype)
```

## Exemples

### Créer des objets

Un objet vide sans propriétés peut être créé ainsi&nbsp;:

```js
const objet = {};
```

Cependant, l'avantage de la notation _littérale_ ou _initialisation_ est que vous pouvez rapidement créer des objets avec des propriétés à l'intérieur des accolades. Vous notez une liste de paires `cle: valeur` séparées par des virgules.

Le code suivant crée un objet avec trois propriétés et les clés sont `"toto"`, `"age"` et `"machin"`. Les valeurs de ces clés sont une chaîne de caractères `"truc"`, le nombre `42`, et un autre objet.

```js
const objet = {
  toto: "truc",
  age: 42,
  machin: { maProp: 12 },
};
```

### Accéder à des propriétés

Une fois que vous avez créé un objet, vous voulez lire ou modifier ses propriétés. Les propriétés d'un objet peuvent être accédées en utilisant la notation par point ou la notation entre crochets. (Voir [les accesseurs de propriétés](/fr/docs/Web/JavaScript/Reference/Operators/Property_accessors) pour des informations détaillées.)

```js
object.toto; // "truc"
object["age"]; // 42
object.machin; // {maProp: 12}
object.machin.maProp; // 12
```

### Définir des propriétés

Nous avons déjà appris comment noter les propriétés en utilisant la syntaxe d'initialisation. Souvent, il y a des variables dans votre code que vous souhaitez mettre dans un objet. Vous voyez du code comme ceci&nbsp;:

```js
const a = "toto";
const b = 42;
const c = {};

const o = {
  a: a,
  b: b,
  c: c,
};
```

Il existe une notation plus courte pour obtenir le même résultat&nbsp;:

```js
const a = "toto";
const b = 42;
const c = {};

// Noms de propriétés raccourcis
const o = { a, b, c };

// En d'autres termes,
console.log(o.a === { a }.a); // true
```

#### Dupliquer les noms de propriétés

Lorsque vous utilisez le même nom pour vos propriétés, la seconde propriété écrase la première.

```js
const a = { x: 1, x: 2 };
console.log(a); // {x: 2}
```

Après ES2015, les noms de propriétés dupliqués sont autorisés partout, y compris en [mode strict](/fr/docs/Web/JavaScript/Reference/Strict_mode#noms_de_propriétés_dupliqués). Vous pouvez également avoir des noms de propriétés dupliqués dans les [classes](/fr/docs/Web/JavaScript/Reference/Classes). La seule exception concerne les [éléments privés](/fr/docs/Web/JavaScript/Reference/Classes/Private_elements), qui doivent être uniques dans le corps de la classe.

### Définir des méthodes

Une propriété d'un objet peut également faire référence à une [fonction](/fr/docs/Web/JavaScript/Reference/Functions) ou à un [accesseur](/fr/docs/Web/JavaScript/Reference/Functions/get) ou [mutateur](/fr/docs/Web/JavaScript/Reference/Functions/set).

```js
const o = {
  propriete: function (parametres) {},
  get propriete() {
    return 1;
  },
  set propriete(valeur) {},
};
```

Une notation raccourcie est disponible, de sorte que le mot-clé `function` n'est plus nécessaire.

```js
// Noms de méthodes raccourcis
const o = {
  propriete(parametres) {},
};
```

Il existe également un moyen de définir de manière concise des méthodes génératrices.

```js
const o = {
  *generateur() {
    // …
  },
};
```

Ce qui est équivalent à cette notation de type ES5 (mais notez qu'ECMAScript 5 n'a pas de générateurs)&nbsp;:

```js
const o = {
  generateur: function* () {
    // …
  },
};
```

Pour plus d'informations et d'exemples sur les méthodes, voir [les définitions de méthodes](/fr/docs/Web/JavaScript/Reference/Functions/Method_definitions).

### Noms de propriétés calculés

La syntaxe d'initialisation des objets prend également en charge les noms de propriétés calculés. Cela vous permet de mettre une expression entre crochets `[]`, qui est calculée et utilisée comme nom de propriété. Cela rappelle la notation entre crochets de la syntaxe de [l'accesseur de propriété](/fr/docs/Web/JavaScript/Reference/Operators/Property_accessors), que vous avez peut-être déjà utilisée pour lire et définir des propriétés.

Vous pouvez maintenant utiliser une syntaxe similaire dans les littéraux d'objet&nbsp;:

```js
// Noms de propriétés calculés
let i = 0;
const a = {
  [`toto${++i}`]: i,
  [`toto${++i}`]: i,
  [`toto${++i}`]: i,
};

console.log(a.toto1); // 1
console.log(a.toto2); // 2
console.log(a.toto3); // 3

const elements = ["A", "B", "C"];
const obj = {
  [elements]: "Bonjour",
};
console.log(obj); // A,B,C: "Bonjour"
console.log(obj["A,B,C"]); // "Bonjour"

const param = "taille";
const config = {
  [param]: 12,
  [`${param}Mobile`]: 4,
};

console.log(config); // {taille: 12, tailleMobile: 4}
```

### Propriétés décomposées

Les littéraux d'objet prennent en charge la [syntaxe de décomposition](/fr/docs/Web/JavaScript/Reference/Operators/Spread_syntax). Elle copie les propriétés énumérables propres d'un objet fourni sur un nouvel objet.

Le clonage superficiel (à l'exclusion du `prototype`) ou la fusion d'objets est désormais possible en utilisant une syntaxe plus courte que {{JSxRef("Object.assign()")}}.

```js
const obj1 = { toto: "truc", x: 42 };
const obj2 = { toto: "machin", y: 13 };

const objClone = { ...obj1 };
// { toto: "truc", x: 42 }

const objFusionne = { ...obj1, ...obj2 };
// { toto: "machin", x: 42, y: 13 }
```

> [!WARNING]
> Notez que {{JSxRef("Object.assign()")}} déclenche les [mutateurs](/fr/docs/Web/JavaScript/Reference/Functions/set), tandis que la syntaxe de décomposition ne le fait pas&nbsp;!

### Mutateur de prototype

Une définition de propriété de la forme `__proto__: valeur` ou `"__proto__": valeur` ne crée pas une propriété avec le nom `__proto__`. Au lieu de cela, si la valeur fournie est un objet ou {{JSxRef("null")}}, elle pointe le `[[Prototype]]` de l'objet créé vers cette valeur. (Si la valeur n'est pas un objet ou `null`, l'objet n'est pas modifié.)

Notez que la clé `__proto__` est une syntaxe standardisée, contrairement aux accesseurs non standard et peu performants [`Object.prototype.__proto__`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Object/proto). Elle définit le `[[Prototype]]` lors de la création de l'objet, de manière similaire à {{JSxRef("Object.create")}} — au lieu de muter la chaîne de prototypes.

```js-nolint
const obj1 = {};
console.log(Object.getPrototypeOf(obj1) === Object.prototype); // true

const obj2 = { __proto__: null };
console.log(Object.getPrototypeOf(obj2)); // null

const protoObj = {};
const obj3 = { "__proto__": protoObj };
console.log(Object.getPrototypeOf(obj3) === protoObj); // true

const obj4 = { __proto__: "n'est pas un objet ou null" };
console.log(Object.getPrototypeOf(obj4) === Object.prototype); // true
console.log(Object.hasOwn(obj4, "__proto__")); // false
```

Une seule définition de prototype est autorisée dans un littéral d'objet. Plusieurs définitions de prototype constituent une erreur de syntaxe.

Les définitions de propriétés qui n'utilisent pas la notation par «&nbsp;deux-points&nbsp;» ne sont pas des accesseurs de prototype. Ce sont des définitions de propriétés qui se comportent de manière identique à des définitions similaires utilisant n'importe quel autre nom.

```js
const __proto__ = "variable";

const obj1 = { __proto__ };
console.log(Object.getPrototypeOf(obj1) === Object.prototype); // true
console.log(Object.hasOwn(obj1, "__proto__")); // true
console.log(obj1.__proto__); // "variable"

const obj2 = { __proto__() { return "bonjour"; } };
console.log(obj2.__proto__()); // "bonjour"

const obj3 = { ["__proto__"]: 17 };
console.log(obj3.__proto__); // 17

// Mélange d'un accesseur de prototype avec des propriétés propres normales ayant la clé "__proto__"
const obj4 = { ["__proto__"]: 17, __proto__: {} }; // {__proto__: 17} (avec {} comme prototype)
const obj5 = {
  ["__proto__"]: 17,
  __proto__: {},
  __proto__: null, // SyntaxError: Duplicate __proto__ fields are not allowed in object literals
};
const obj6 = {
  ["__proto__"]: 17,
  ["__proto__"]: "bonjour",
  __proto__: null,
}; // {__proto__: "bonjour"} (avec null comme prototype)
const obj7 =  {
  ["__proto__"]: 17,
  __proto__,
  __proto__: null,
}; // {__proto__: "variable"} (avec null comme prototype)
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [Les accesseurs de propriétés](/fr/docs/Web/JavaScript/Reference/Operators/Property_accessors)
- La syntaxe [`get`](/fr/docs/Web/JavaScript/Reference/Functions/get)
- La syntaxe [`set`](/fr/docs/Web/JavaScript/Reference/Functions/set)
- [Définitions de méthode](/fr/docs/Web/JavaScript/Reference/Functions/Method_definitions)
- [Grammaire lexicale](/fr/docs/Web/JavaScript/Reference/Lexical_grammar)
