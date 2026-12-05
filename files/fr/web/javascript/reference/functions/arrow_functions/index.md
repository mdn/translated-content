---
title: Expressions de fonction fléchée
slug: Web/JavaScript/Reference/Functions/Arrow_functions
l10n:
  sourceCommit: 5c8d0ac21db572edebbd4ad428efca0af3ec1734
---

Une **expression de fonction fléchée** est une alternative compacte à une [expression de fonction](/fr/docs/Web/JavaScript/Reference/Operators/function) traditionnelle, avec quelques différences sémantiques et des limitations délibérées dans son utilisation&nbsp;:

- Les fonctions fléchées n'ont pas leur propre {{Glossary("binding", "liaison")}} à {{JSxRef("this")}}, [`arguments`](/fr/docs/Web/JavaScript/Reference/Functions/arguments), ou {{JSxRef("super")}}, et ne doivent pas être utilisées comme [méthodes](/fr/docs/Glossary/Method).
- Les fonctions fléchées ne peuvent pas être utilisées comme [constructeurs](/fr/docs/Glossary/Constructor). Les appeler avec {{JSxRef("new")}} déclenche une {{JSxRef("TypeError")}}. Elles n'ont également pas accès au mot-clé [`new.target`](/fr/docs/Web/JavaScript/Reference/Operators/new.target).
- Les fonctions fléchées ne peuvent pas utiliser {{JSxRef("yield")}} dans leur corps et ne peuvent pas être créées comme fonctions génératrices.

{{InteractiveExample("JDémonstration JavaScript&nbsp;: Expressions de fonction fléchée")}}

```js interactive-example
const materials = ["Hydrogène", "Hélium", "Lithium", "Beryllium"];

console.log(materials.map((material) => material.length));
// Résultat attendu : Array [8, 6, 7, 9]
```

## Syntaxe

```js-nolint
() => expression

param => expression

(param) => expression

(param1, paramN) => expression

() => {
  statements
}

param => {
  statements
}

(param1, paramN) => {
  statements
}
```

Les [paramètres du reste](/fr/docs/Web/JavaScript/Reference/Functions/rest_parameters), [paramètres par défaut](/fr/docs/Web/JavaScript/Reference/Functions/Default_parameters) et la [déstructuration](/fr/docs/Web/JavaScript/Reference/Operators/Destructuring) dans les paramètres sont pris en charge et nécessitent toujours des parenthèses&nbsp;:

```js-nolint
(a, b, ...r) => expression
(a = 400, b = 20, c) => expression
([a, b] = [10, 20]) => expression
({ a, b } = { a: 10, b: 20 }) => expression
```

Les fonctions fléchées peuvent être [`async`](/fr/docs/Web/JavaScript/Reference/Statements/async_function) en préfixant l'expression avec le mot-clé `async`.

```js-nolint
async param => expression
async (param1, param2, ...paramN) => {
  statements
}
```

## Description

Décomposons une fonction anonyme traditionnelle jusqu'à la fonction fléchée la plus simple étape par étape. Chaque étape est une fonction fléchée valide.

> [!NOTE]
> Les expressions de fonction traditionnelles et les fonctions fléchées ont plus de différences que leur syntaxe. Nous présentons leurs différences de comportement plus en détail dans les prochaines sous-sections.

```js-nolint
// Fonction anonyme traditionnelle
(function (a) {
  return a + 100;
});

// 1. Supprimez le mot « function » et placez la flèche entre l'argument et l'accolade ouvrante du corps
(a) => {
  return a + 100;
};

// 2. Supprimez les accolades du corps et le mot « return » — le retour est implicite.
(a) => a + 100;

// 3. Supprimez les parenthèses des paramètres
a => a + 100;
```

Dans l'exemple ci-dessus, les parenthèses autour du paramètre et les accolades autour du corps de la fonction peuvent être omises. Cependant, elles ne peuvent être omises que dans certains cas.

Les parenthèses ne peuvent être omises que si la fonction a un seul paramètre simple. Si elle a plusieurs paramètres, aucun paramètre, ou des paramètres par défaut, déstructurés ou de reste, les parenthèses autour de la liste des paramètres sont obligatoires.

```js
// Fonction anonyme traditionnelle
(function (a, b) {
  return a + b + 100;
});

// Fonction fléchée
(a, b) => a + b + 100;

const a = 4;
const b = 2;

// Fonction anonyme traditionnelle (sans paramètres)
(function () {
  return a + b + 100;
});

// Fonction fléchée (sans paramètres)
() => a + b + 100;
```

Les accolades ne peuvent être omises que si la fonction retourne directement une expression. Si le corps contient des instructions, les accolades sont obligatoires. Dans ce cas, les valeurs de retour doivent être définies explicitement avec le mot-clé `return`. Les fonctions fléchées ne peuvent pas deviner ce que vous voulez retourner ni quand.

```js
// Fonction anonyme traditionnelle
(function (a, b) {
  const morceau = 42;
  return a + b + morceau;
});

// Fonction fléchée
(a, b) => {
  const morceau = 42;
  return a + b + morceau;
};
```

Les fonctions fléchées ne sont pas intrinsèquement associées à un nom. Si la fonction fléchée doit s'appeler elle-même, utilisez plutôt une expression de fonction nommée. Vous pouvez également affecter la fonction fléchée à une variable, ce qui vous permet de vous y référer par cette variable.

```js
// Fonction traditionnelle
function bob(a) {
  return a + 100;
}

// Fonction fléchée
const bob2 = (a) => a + 100;
```

### Corps de la fonction

Les fonctions fléchées peuvent avoir soit un _corps d'expression_, soit le _corps de bloc_ habituel.

Dans un corps d'expression, une seule expression est définie, ce qui devient la valeur de retour implicite. Le corps de bloc est analogue aux corps de fonction traditionnels, où les valeurs de retour doivent être définies explicitement avec le mot-clé `return`. Les fonctions fléchées ne sont pas tenues de retourner une valeur. Si l'exécution du corps de bloc atteint la fin sans rencontrer d'instruction `return`, la fonction retourne `undefined` comme les autres fonctions.

```js
// Corps d'expression
const addition = (a, b) => a + b; // Retourne implicitement a + b

// Bloc du corps
const addition2 = (a, b) => {
  console.log(a, b);
  return a + b; // Doit retourner explicitement une valeur
};

// Ne retourne pas de valeur
const addition3 = (b) => {
  a += b;
  // Pas d'instruction return, donc retourne undefined
};
```

Retourner des littéraux d'objet en utilisant la syntaxe du corps d'expression `(params) => { object: literal }` ne fonctionne pas comme prévu.

```js-nolint example-bad
const func = () => { toto: 1 };
// L'appel de func() retourne undefined !

const func2 = () => { toto: function () {} };
// SyntaxError: function statement requires a name

const func3 = () => { toto() {} };
// SyntaxError: Unexpected token '{'
```

C'est parce que JavaScript ne considère une fonction fléchée comme ayant un corps d'expression que si le jeton suivant la flèche n'est pas une accolade ouvrante, donc le code à l'intérieur des accolades ({}) est analysé comme une séquence d'instructions, où `toto` est une [étiquette](/fr/docs/Web/JavaScript/Reference/Statements/label), et non une clé dans un littéral d'objet.

Pour corriger cela, entourez le littéral d'objet de parenthèses&nbsp;:

```js example-good
const func = () => ({ toto: 1 });
```

### Ne pas utiliser comme méthodes

Les expressions de fonction fléchée ne doivent s'utiliser que pour des fonctions qui ne sont pas des méthodes, car elles n'ont pas leur propre `this`. Voyons ce qui se produit lorsqu'on essaie de les utiliser comme méthodes&nbsp;:

```js
"use strict";

const obj = {
  i: 10,
  b: () => console.log(this.i, this),
  c() {
    console.log(this.i, this);
  },
};

obj.b(); // affiche undefined, Window { /* … */ } (ou l'objet global)
obj.c(); // affiche 10, Object { /* … */ }
```

Un autre exemple impliquant {{JSxRef("Object.defineProperty()")}}&nbsp;:

```js
"use strict";

const obj = {
  a: 10,
};

Object.defineProperty(obj, "b", {
  get: () => {
    console.log(this.a, typeof this.a, this); // undefined 'undefined' Window { /* … */ } (ou l'objet global)
    return this.a + 10; // représente l'objet global 'Window', donc 'this.a' retourne 'undefined'
  },
});
```

Comme le corps d'une [classe](/fr/docs/Web/JavaScript/Reference/Classes) a un contexte `this`, les fonctions fléchées en tant que [champs de classe](/fr/docs/Web/JavaScript/Reference/Classes/Public_class_fields) capturent le contexte `this` de la classe, et le `this` à l'intérieur du corps de la fonction fléchée pointe correctement vers l'instance (ou la classe elle-même, pour les [champs statiques](/fr/docs/Web/JavaScript/Reference/Classes/static)). Cependant, comme il s'agit d'une [fermeture](/fr/docs/Web/JavaScript/Guide/Closures), et non de la liaison propre de la fonction, la valeur de `this` ne change pas en fonction du contexte d'exécution.

```js
class C {
  a = 1;
  methodeAutoAttachee = () => {
    console.log(this.a);
  };
}

const c = new C();
c.methodeAutoAttachee(); // 1
const { methodeAutoAttachee } = c;
methodeAutoAttachee(); // 1
// Si c'est une méthode normale, elle doit être undefined dans ce cas
```

Les propriétés de fonction fléchée sont souvent appelées «&nbsp;méthodes liées automatiquement&nbsp;», car l'équivalent avec des méthodes normales est&nbsp;:

```js
class C {
  a = 1;
  constructor() {
    this.methode = this.methode.bind(this);
  }
  methode() {
    console.log(this.a);
  }
}
```

> [!NOTE]
> Les champs de classe sont définis sur _l'instance_, et non sur le _prototype_, donc chaque création d'instance crée une nouvelle référence de fonction et alloue une nouvelle fermeture, ce qui peut entraîner une utilisation de mémoire plus importante qu'une méthode normale non liée.

Pour des raisons similaires, les méthodes [`call()`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Function/call), [`apply()`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Function/apply) et [`bind()`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Function/bind) ne sont pas utiles lorsqu'elles sont appelées sur des fonctions fléchées, car celles-ci définissent `this` selon la portée où elles sont définies, et la valeur de `this` ne change pas selon la manière dont la fonction est appelée.

### Absence de liaison d'arguments

Les fonctions fléchées n'ont pas leur propre objet [`arguments`](/fr/docs/Web/JavaScript/Reference/Functions/arguments). Ainsi, dans cet exemple, `arguments` fait référence aux arguments de la portée englobante&nbsp;:

```js
function toto(n) {
  const t = () => arguments[0] + n; // L'attribution implicite des arguments de toto. arguments[0] est n
  return t();
}

toto(3); // 3 + 3 = 6
```

Dans la plupart des cas, utiliser des [paramètres du reste](/fr/docs/Web/JavaScript/Reference/Functions/rest_parameters) est une bonne alternative à l'utilisation d'un objet `arguments`.

```js
function toto(n) {
  const t = (...args) => args[0] + n;
  return t(10);
}

toto(1); // 11
```

### Ne pas utiliser comme constructeurs

Les fonctions fléchées ne peuvent pas être utilisées comme constructeurs et déclenchent une erreur lorsqu'elles sont appelées avec {{JSxRef("new")}}. Elles n'ont pas non plus de propriété {{JSxRef("Function/prototype", "prototype")}}.

```js
const Toto = () => {};
const toto = new Toto(); // TypeError: Toto is not a constructor
console.log("prototype" in Toto); // false
```

### Ne pas utiliser comme générateurs

Le mot-clé {{JSxRef("yield")}} ne peut pas être utilisé dans le corps d'une fonction fléchée (sauf lorsqu'il est utilisé dans des fonctions génératrices imbriquées dans la fonction fléchée). Par conséquent, les fonctions fléchées ne peuvent pas être utilisées comme générateurs.

### Saut de ligne avant la flèche

Une fonction fléchée ne peut pas contenir de saut de ligne entre ses paramètres et sa flèche.

```js-nolint example-bad
const fonc = (a, b, c)
  => 1;
// SyntaxError: Unexpected token '=>'
```

Pour la mise en forme, vous pouvez placer le saut de ligne après la flèche ou utiliser des parenthèses/accolades autour du corps de la fonction, comme ci-dessous. Vous pouvez également placer des sauts de ligne entre les paramètres.

```js-nolint
const func = (a, b, c) =>
  1;

const func2 = (a, b, c) => (
  1
);

const func3 = (a, b, c) => {
  return 1;
};

const func4 = (
  a,
  b,
  c,
) => 1;
```

### Priorité de la flèche

Bien que la flèche d'une fonction fléchée [ne soit pas un opérateur](/fr/docs/Web/JavaScript/Reference/Operators#what_are_operators), les fonctions fléchées suivent des règles d'analyse spécifiques qui interagissent différemment avec la [priorité des opérateurs](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence) qu'avec les fonctions ordinaires.

```js-nolint example-bad
let fonctionRappel;

fonctionRappel = fonctionRappel || () => {};
// SyntaxError: invalid arrow-function arguments
```

Comme `=>` a une priorité inférieure à celle de la plupart des opérateurs, des parenthèses sont nécessaires pour éviter que `fonctionRappel || ()` soit analysé comme la liste des arguments de la fonction fléchée.

```js example-good
fonctionRappel = fonctionRappel || (() => {});
```

## Exemples

### Utiliser les fonctions fléchées

```js
// Une fonction fléchée vide retourne undefined
const vide = () => {};

(() => "tototruc")();
// Retourne "tototruc"
// (c'est une expression de fonction immédiatement invoquée)

const simple = (a) => (a > 15 ? 15 : a);
simple(16); // 15
simple(10); // 10

const max = (a, b) => (a > b ? a : b);

// Filtrer et associer facilement les tableaux, etc.
const arr = [5, 6, 13, 0, 1, 18, 23];

const som = arr.reduce((a, b) => a + b);
// 66

const pairs = arr.filter((v) => v % 2 === 0);
// [6, 0, 18]

const double = arr.map((v) => v * 2);
// [10, 12, 26, 0, 2, 36, 46]

// Chaînes de promesses plus concises
promesse
  .then((a) => {
    // …
  })
  .then((b) => {
    // …
  });

// Fonctions fléchées sans paramètres
setTimeout(() => {
  console.log("J'arrive plus tôt");
  setTimeout(() => {
    // code plus profond
    console.log("J'arrive plus tard");
  }, 1);
}, 1);
```

### Utiliser `call`, `bind` et `apply`

Les méthodes {{JSxRef("Function/call", "call()")}}, {{JSxRef("Function/apply", "apply()")}} et {{JSxRef("Function/bind", "bind()")}} fonctionnent comme prévu avec les fonctions traditionnelles, car nous établissons le contexte pour chacune des méthodes&nbsp;:

```js
const obj = {
  nomb: 100,
};

// Définit « nomb » sur globalThis pour montrer que cette valeur N'EST PAS utilisée.
globalThis.nomb = 42;

// Fonction traditionnelle qui agit sur « this »
function ajouter(a, b, c) {
  return this.nomb + a + b + c;
}

console.log(ajouter.call(obj, 1, 2, 3)); // 106
console.log(ajouter.apply(obj, [1, 2, 3])); // 106
const ajouterLie = ajouter.bind(obj);
console.log(ajouterLie(1, 2, 3)); // 106
```

Avec les fonctions fléchées, comme la fonction `ajouter` est créée dans la portée globale `globalThis`, elle considère que `this` est `globalThis`.

```js
const obj = {
  nomb: 100,
};

// Définit « nomb » sur globalThis pour montrer comment cette valeur est récupérée.
globalThis.nomb = 42;

// Fonction fléchée
const ajouter = (a, b, c) => this.nomb + a + b + c;

console.log(ajouter.call(obj, 1, 2, 3)); // 48
console.log(ajouter.apply(obj, [1, 2, 3])); // 48
const ajouterLie = ajouter.bind(obj);
console.log(ajouterLie(1, 2, 3)); // 48
```

Le principal avantage des fonctions fléchées concerne peut-être les méthodes comme {{DOMxRef("Window.setTimeout", "setTimeout()")}} et {{DOMxRef("EventTarget.addEventListener()", "EventTarget.prototype.addEventListener()")}}, qui nécessitent généralement une fermeture, `call()`, `apply()` ou `bind()` pour garantir l'exécution de la fonction dans la portée appropriée.

Avec les expressions de fonction traditionnelles, le code suivant ne fonctionne pas comme prévu&nbsp;:

```js
const obj = {
  compte: 10,
  faireQuelqueChosePlusTard() {
    setTimeout(function () {
      // la fonction s'exécute dans la portée de la fenêtre
      this.compte++;
      console.log(this.compte);
    }, 300);
  },
};

obj.faireQuelqueChosePlusTard(); // affiche « NaN », car la propriété « compte » n'est pas dans la portée de la fenêtre.
```

Avec les fonctions fléchées, la portée de `this` se conserve plus facilement&nbsp;:

```js
const obj = {
  compte: 10,
  faireQuelqueChosePlusTard() {
    // La syntaxe de la méthode lie « this » au contexte de « obj ».
    setTimeout(() => {
      // Comme la fonction fléchée n'a pas sa propre liaison et
      // setTimeout (en tant qu'appel de fonction) ne crée pas de liaison
      // lui-même, le contexte « obj » de la méthode externe est utilisé.
      this.compte++;
      console.log(this.compte);
    }, 300);
  },
};

obj.faireQuelqueChosePlusTard(); // affiche 11
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- Le guide [des fonctions](/fr/docs/Web/JavaScript/Guide/Functions)
- [Les fonctions](/fr/docs/Web/JavaScript/Reference/Functions)
- L'instruction {{JSxRef("Statements/function", "function")}}
- [L'expression `function`](/fr/docs/Web/JavaScript/Reference/Operators/function)
- [ES6 en profondeur&nbsp;: fonctions fléchées <sup>(angl.)</sup>](https://hacks.mozilla.org/2015/06/es6-in-depth-arrow-functions/) sur hacks.mozilla.org (2015)
