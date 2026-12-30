---
title: this
slug: Web/JavaScript/Reference/Operators/this
l10n:
  sourceCommit: 5d53607e3645a456fce6564424823169157b74b1
---

Le mot-clé **`this`** fait référence au contexte dans lequel un morceau de code, tel que le corps d'une fonction, est censé s'exécuter. Dans la plupart des cas, il est utilisé dans les méthodes d'objet, où `this` fait référence à l'objet auquel la méthode est attachée, permettant ainsi à la même méthode d'être réutilisée sur différents objets.

La valeur de `this` en JavaScript dépend de la manière dont une fonction est invoquée ({{Glossary("binding", "liée")}} à l'exécution), et non de la manière dont elle est définie. Lorsqu'une fonction régulière est invoquée en tant que méthode d'un objet (`obj.method()`), `this` pointe vers cet objet. Lorsqu'elle est invoquée en tant que fonction autonome (non attachée à un objet&nbsp;: `func()`), `this` fait généralement référence à [l'objet global](/fr/docs/Glossary/Global_object) (en mode non strict) ou à `undefined` (en [mode strict](/fr/docs/Web/JavaScript/Reference/Strict_mode)). La méthode {{JSxRef("Function.prototype.bind()")}} peut créer une fonction dont la liaison `this` ne change pas, et les méthodes {{JSxRef("Function.prototype.apply()")}} et {{JSxRef("Function.prototype.call()")}} peuvent également définir la valeur de `this` pour un appel particulier.

Les [fonctions fléchées](/fr/docs/Web/JavaScript/Reference/Functions/Arrow_functions) diffèrent dans leur gestion de `this`&nbsp;: elles héritent de `this` depuis la portée parente au moment où elles sont définies. Ce comportement rend les fonctions fléchées particulièrement utiles pour les fonctions de rappel et la préservation du contexte. Cependant, les fonctions fléchées n'ont pas leur propre liaison `this`. Par conséquent, leur valeur de `this` ne peut pas être définie par les méthodes `bind()`, `apply()` ou `call()`, et elle ne pointe pas non plus vers l'objet courant dans les méthodes d'objet.

{{InteractiveExample("Démonstration JavaScript&nbsp;: l'expression this")}}

```js interactive-example
const test = {
  prop: 42,
  fonc() {
    return this.prop;
  },
};

console.log(test.fonc());
// Résultat attendu : 42
```

## Syntaxe

```js-nolint
this
```

### Valeur

En dehors du mode strict, `this` est toujours une référence à un objet. En mode strict, il peut être n'importe quelle valeur. Pour plus d'informations sur la manière dont la valeur est déterminée, voir la description ci-dessous.

## Description

La valeur de `this` dépend du contexte dans lequel il apparaît&nbsp;: fonction, classe ou global.

### Contexte de fonction

À l'intérieur d'une fonction, la valeur de `this` dépend de la manière dont la fonction est appelée. Pensez à `this` comme à un paramètre caché d'une fonction&nbsp;: tout comme les paramètres déclarés dans la définition de la fonction, `this` est une liaison que le langage crée pour vous lorsque le corps de la fonction est évalué.

Pour une fonction classique (pas une fonction fléchée, une fonction liée, etc.), la valeur de `this` est l'objet sur lequel la fonction est appelée. En d'autres termes, si l'appel de fonction est sous la forme `obj.f()`, alors `this` fait référence à `obj`. Par exemple&nbsp;:

```js
function obtenirThis() {
  return this;
}

const obj1 = { nom: "obj1" };
const obj2 = { nom: "obj2" };

obj1.obtenirThis = obtenirThis;
obj2.obtenirThis = obtenirThis;

console.log(obj1.obtenirThis()); // { nom: 'obj1', obtenirThis: [Function: obtenirThis] }
console.log(obj2.obtenirThis()); // { nom: 'obj2', obtenirThis: [Function: obtenirThis] }
```

Notez comment la fonction est la même, mais en fonction de la manière dont elle est invoquée, la valeur de `this` est différente. C'est analogue à la façon dont fonctionnent les paramètres de fonction.

La valeur de `this` n'est pas l'objet qui possède la fonction en tant que propriété propre, mais l'objet utilisé pour appeler la fonction. Vous pouvez le prouver en appelant une méthode d'un objet dans la [chaîne de prototypes](/fr/docs/Web/JavaScript/Guide/Inheritance_and_the_prototype_chain).

```js
const obj3 = {
  __proto__: obj1,
  nom: "obj3",
};

console.log(obj3.obtenirThis()); // { nom: 'obj3' }
```

La valeur de `this` change toujours en fonction de la manière dont une fonction est appelée, même lorsque la fonction a été définie sur un objet lors de sa création&nbsp;:

```js
const obj4 = {
  nom: "obj4",
  obtenirThis() {
    return this;
  },
};

const obj5 = { nom: "obj5" };

obj5.obtenirThis = obj4.obtenirThis;
console.log(obj5.obtenirThis()); // { nom: 'obj5', obtenirThis: [Function: obtenirThis] }
```

Si la valeur sur laquelle la méthode est accédée est un primitif, `this` est également une valeur primitive — mais uniquement si la fonction est en mode strict.

```js
function obtenirThisStrict() {
  "use strict"; // Entre en mode strict
  return this;
}

// Seulement à titre de démonstration — vous ne devez pas modifier les prototypes intégrés
Number.prototype.obtenirThisStrict = obtenirThisStrict;
console.log(typeof (1).obtenirThisStrict()); // "number"
```

Si la fonction est appelée sans être accédée sur quoi que ce soit, `this` est `undefined` — mais uniquement si la fonction est en mode strict.

```js
console.log(typeof obtenirThisStrict()); // "undefined"
```

En dehors du mode strict, un processus spécial appelé [substitution de `this`](/fr/docs/Web/JavaScript/Reference/Strict_mode#this_sans_substitution) garantit que la valeur de `this` est toujours un objet. Cela signifie&nbsp;:

- Si une fonction est appelée avec `this` défini sur `undefined` ou `null`, `this` est remplacé par {{JSxRef("globalThis")}}.
- Si la fonction est appelée avec `this` défini sur une valeur primitive, `this` est remplacé par l'objet englobant de la valeur primitive.

```js
function obtenirThis() {
  return this;
}

// Seulement à titre de démonstration — vous ne devez pas modifier les prototypes intégrés
Number.prototype.obtenirThis = obtenirThis;
console.log(typeof (1).obtenirThis()); // "object"
console.log(obtenirThis() === globalThis); // true
```

Dans les appels de fonction typiques, `this` est passé implicitement comme un paramètre avec le préfixe de la fonction (la partie avant le point). Vous pouvez également définir explicitement la valeur de `this` en utilisant les méthodes {{JSxRef("Function.prototype.call()")}}, {{JSxRef("Function.prototype.apply()")}} ou {{JSxRef("Reflect.apply()")}}. En utilisant {{JSxRef("Function.prototype.bind()")}}, vous pouvez créer une nouvelle fonction avec une valeur spécifique de `this` qui ne change pas, quel que soit le mode d'appel de la fonction. Lors de l'utilisation de ces méthodes, les règles de substitution de `this` ci-dessus s'appliquent toujours si la fonction n'est pas en mode strict.

#### Fonctions de rappel

Lorsqu'une fonction est passée comme fonction de rappel, la valeur de `this` dépend de la manière dont la fonction de rappel est appelée, ce qui est déterminé par l'implémentation de l'API. Les fonctions de rappel sont _typiquement_ appelées avec une valeur de `this` de `undefined` (appel direct sans l'attacher à un objet), ce qui signifie que si la fonction n'est pas en mode strict, la valeur de `this` est l'objet global ({{JSxRef("globalThis")}}). C'est le cas pour les [méthodes itératives des tableaux](/fr/docs/Web/JavaScript/Reference/Global_Objects/Array#méthodes_itératives), le constructeur {{JSxRef("Promise/Promise", "Promise()")}}, etc.

```js
function journaliserThis() {
  "use strict";
  console.log(this);
}

[1, 2, 3].forEach(journaliserThis); // undefined, undefined, undefined
```

Certaines API permettent de définir une valeur de `this` pour les appels de la fonction de rappel. Par exemple, toutes les méthodes itératives des tableaux et celles qui y sont liées comme {{JSxRef("Set.prototype.forEach()")}} acceptent un paramètre optionnel `thisArg`.

```js
[1, 2, 3].forEach(journaliserThis, { nom: "obj" });
// { nom: 'obj' }, { nom: 'obj' }, { nom: 'obj' }
```

De manière occasionnelle, une fonction de rappel est appelée avec une valeur de `this` autre que `undefined`. Par exemple, le paramètre `reviver` de {{JSxRef("JSON.parse()")}} et le paramètre `replacer` de {{JSxRef("JSON.stringify()")}} sont tous deux appelés avec `this` défini sur l'objet auquel appartient la propriété en cours d'analyse/sérialisation.

#### Fonctions fléchées

Dans les [fonctions fléchées](/fr/docs/Web/JavaScript/Reference/Functions/Arrow_functions), `this` conserve la valeur de `this` du contexte lexical englobant. En d'autres termes, lors de l'évaluation du corps d'une fonction fléchée, le langage ne crée pas de nouvelle liaison `this`.

Par exemple, dans le code global, `this` est toujours `globalThis` indépendamment du mode strict, en raison de la liaison du [contexte global](#contexte_global)&nbsp;:

```js
const objetGlobal = this;
const toto = () => this;
console.log(toto() === objetGlobal); // true
```

Les fonctions fléchées créent une [fermeture](/fr/docs/Web/JavaScript/Guide/Closures) sur la valeur de `this` de leur portée englobante, ce qui signifie que les fonctions fléchées se comportent comme si elles sont «&nbsp;auto-liées&nbsp;» — peu importe comment elles sont invoquées, `this` est lié à ce qu'il est lorsque la fonction est créée (dans l'exemple ci-dessus, l'objet global). Il en va de même pour les fonctions fléchées créées à l'intérieur d'autres fonctions&nbsp;: leur `this` reste celui du contexte lexical englobant. [Voir l'exemple ci-dessous](#this_dans_les_fonctions_fléchées).

De plus, lors de l'invocation de fonctions fléchées avec `call()`, `bind()` ou `apply()`, le paramètre `thisArg` est ignoré. Vous pouvez néanmoins passer d'autres arguments en utilisant ces méthodes.

```js
const obj = { nom: "obj" };

// Tente de définir this en utilisant call
console.log(toto.call(obj) === objetGlobal); // true

// Tente de définir this en utilisant bind
const totoLie = toto.bind(obj);
console.log(totoLie() === objetGlobal); // true
```

#### Constructeurs

Lorsqu'une fonction est utilisée comme constructeur (avec le mot-clé {{JSxRef("new")}}), son `this` est lié au nouvel objet en cours de construction, peu importe sur quel objet la fonction constructeur est appelée. La valeur de `this` devient la valeur de l'expression `new` à moins que le constructeur ne retourne une autre valeur non primitive.

```js
function C() {
  this.a = 37;
}

let o = new C();
console.log(o.a); // 37

function C2() {
  this.a = 37;
  return { a: 38 };
}

o = new C2();
console.log(o.a); // 38
```

Dans le deuxième exemple (`C2`), comme un objet a été retourné pendant la construction, le nouvel objet auquel `this` est lié est ignoré. (Cela rend essentiellement l'instruction `this.a = 37;` du code mort. Ce n'est pas exactement du code mort, car il est exécuté, mais il peut être éliminé sans effets externes.)

#### `super`

Lorsqu'une fonction est invoquée sous la forme `super.method()`, le `this` à l'intérieur de la fonction `method` est la même valeur que le `this` autour de l'appel `super.method()`, et n'est généralement pas égal à l'objet auquel `super` fait référence. Cela s'explique par le fait que `super.method` n'est pas un accès à un membre d'objet comme ceux ci-dessus — c'est une syntaxe spéciale avec des règles de liaison différentes. Pour des exemples, voir la [référence `super`](/fr/docs/Web/JavaScript/Reference/Operators/super#appeler_des_méthodes_depuis_super).

### Contexte de classe

Une [classe](/fr/docs/Web/JavaScript/Reference/Classes) peut être divisée en deux contextes&nbsp;: statique et instance. Les [constructeurs](/fr/docs/Web/JavaScript/Reference/Classes/constructor), les méthodes et les initialisations de champs d'instance ([public](/fr/docs/Web/JavaScript/Reference/Classes/Public_class_fields) ou [privé](/fr/docs/Web/JavaScript/Reference/Classes/Private_elements)) appartiennent au contexte d'instance. Les méthodes [statiques](/fr/docs/Web/JavaScript/Reference/Classes/static), les initialisations de champs statiques et les [blocs d'initialisation statiques](/fr/docs/Web/JavaScript/Reference/Classes/Static_initialization_blocks) appartiennent au contexte statique. La valeur de `this` est différente dans chaque contexte.

Les constructeurs de classe sont toujours appelés avec `new`, donc leur comportement est le même que celui des [constructeurs de fonction](#constructeurs)&nbsp;: la valeur de `this` est la nouvelle instance en cours de création. Les méthodes de classe se comportent comme les méthodes dans les littéraux d'objet&nbsp;: la valeur de `this` est l'objet sur lequel la méthode a été accédée. Si la méthode n'est pas transférée à un autre objet, `this` est généralement une instance de la classe.

Les méthodes statiques ne sont pas des propriétés de `this`. Elles sont des propriétés de la classe elle-même. Par conséquent, elles sont généralement accessibles sur la classe, et `this` est la valeur de la classe (ou d'une sous-classe). Les blocs d'initialisation statiques sont également évalués avec `this` défini sur la classe actuelle.

Les initialisations de champs sont également évaluées dans le contexte de la classe. Les champs d'instance sont évalués avec `this` défini sur l'instance en cours de construction. Les champs statiques sont évalués avec `this` défini sur la classe actuelle. C'est pourquoi les fonctions fléchées dans les initialisations de champs sont [liées à l'instance pour les champs d'instance et à la classe pour les champs statiques](/fr/docs/Web/JavaScript/Reference/Functions/Arrow_functions#ne_pas_utiliser_comme_méthodes).

```js
class C {
  champInstance = this;
  static champStatique = this;
}

const c = new C();
console.log(c.champInstance === c); // true
console.log(C.champStatique === C); // true
```

#### Constructeurs de classes dérivées

Contrairement aux constructeurs de classes de base, les constructeurs dérivés n'ont pas de liaison initiale `this`. Appeler {{JSxRef("Operators/super", "super()")}} crée une liaison `this` dans le constructeur et a essentiellement pour effet d'évaluer la ligne de code suivante, où `Base` est la classe de base&nbsp;:

```js-nolint
this = new Base();
```

> [!WARNING]
> Se référer à `this` avant d'appeler `super()` lève une erreur.

Les classes dérivées ne doivent pas retourner avant d'appeler `super()`, sauf si le constructeur retourne un objet (de sorte que la valeur de `this` est remplacée) ou si la classe n'a pas de constructeur du tout.

```js
class Base {}
class Bon extends Base {}
class AussiBon extends Base {
  constructor() {
    return { a: 5 };
  }
}
class Mauvais extends Base {
  constructor() {}
}

new Bon();
new AussiBon();
new Mauvais(); // ReferenceError: Must call super constructor in derived class before accessing 'this' or returning from derived constructor
```

### Contexte global

Dans le contexte d'exécution global (en dehors de toute fonction ou classe&nbsp;; peut être à l'intérieur de [blocs](/fr/docs/Web/JavaScript/Reference/Statements/block) ou de [fonctions fléchées](#fonctions_fléchées) définies dans la portée globale), la valeur de `this` dépend du contexte d'exécution dans lequel le script s'exécute. Comme pour les [fonctions de rappel](#fonctions_de_rappel), la valeur de `this` est déterminée par l'environnement d'exécution (l'appelant).

Au niveau supérieur d'un script, `this` fait référence à {{JSxRef("globalThis")}} que le mode strict soit activé ou non. Cela correspond généralement au même objet global — par exemple, si le code est placé à l'intérieur d'un élément HTML {{HTMLElement("script")}} et exécuté en tant que script, `this === window`.

> [!NOTE]
> `globalThis` correspond généralement au même concept que l'objet global (c'est-à-dire que l'ajout de propriétés à `globalThis` en fait des variables globales) — c'est le cas pour les navigateurs et Node — mais les environnements d'exécution peuvent fournir une valeur différente pour `globalThis` qui n'est pas liée à l'objet global.

```js
// Dans les navigateurs web, l'objet window est également l'objet global :
console.log(this === window); // true

this.b = "MDN";
console.log(window.b); // "MDN"
console.log(b); // "MDN"
```

Si le code source est chargé en tant que [module](/fr/docs/Web/JavaScript/Guide/Modules) (pour HTML, cela signifie ajouter `type="module"` à la balise `<script>`), `this` est toujours `undefined` au niveau supérieur.

Si le code source est exécuté avec {{JSxRef("eval()")}}, `this` est le même que le contexte englobant pour [une évaluation directe](/fr/docs/Web/JavaScript/Reference/Global_Objects/eval#évaluation_directe_et_indirecte), ou `globalThis` (comme s'il est exécuté dans un script global séparé) pour une évaluation indirecte.

```js
function test() {
  // Évaluation directe
  console.log(eval("this") === this);
  // Évaluation indirecte, non-stricte
  console.log(eval?.("this") === globalThis);
  // Évaluation indirecte, stricte
  console.log(eval?.("'use strict'; this") === globalThis);
}

test.call({ nom: "obj" }); // Journalise 3 "true"
```

Notez que certains codes sources, bien qu'ils ressemblent à la portée globale, sont en réalité encapsulés dans une fonction lors de leur exécution. Par exemple, les modules Node.js CommonJS sont encapsulés dans une fonction et exécutés avec la valeur de `this` définie sur `module.exports`. Les [attributs des gestionnaires d'évènements](#this_dans_un_gestionnaire_dévènement_en_incise) sont exécutés avec `this` défini sur l'élément auquel ils sont attachés.

Les littéraux d'objet ne créent pas de portée `this` — seules les fonctions (méthodes) définies dans l'objet le font. L'utilisation de `this` dans un littéral d'objet hérite de la valeur de la portée environnante.

```js
const obj = {
  a: this,
};

console.log(obj.a === window); // true
```

## Exemples

### `this` dans les contextes de fonction

La valeur du paramètre `this` dépend de la manière dont la fonction est appelée, et non de la manière dont elle est définie.

```js
// Un objet peut être passé comme premier argument à 'call'
// ou 'apply' et 'this' y est lié.
const obj = { a: "Personnalisé" };

// Les variables déclarées avec var deviennent des propriétés de 'globalThis'.
var a = "Global";

function quelThis() {
  return this.a; // 'this' dépend de la manière dont la fonction est appelée
}

quelThis(); // 'Global' ; le paramètre 'this' par défaut est 'globalThis' en mode non strict
obj.quelThis = quelThis;
obj.quelThis(); // 'Personnalisé' ; le paramètre 'this' est lié à obj
```

En utilisant `call()` et `apply()`, vous pouvez passer la valeur de `this` comme si c'est un paramètre explicite.

```js
function additionner(c, d) {
  return this.a + this.b + c + d;
}

const o = { a: 1, b: 3 };

// Le premier argument est lié au paramètre implicite 'this' ; les arguments restants
// sont liés aux paramètres nommés.
additionner.call(o, 5, 7); // 16

// Le premier argument est lié au paramètre implicite 'this' ; le second
// argument est un tableau dont les membres sont liés aux paramètres nommés.
additionner.apply(o, [10, 20]); // 34
```

### `this` et conversion d'objet

En dehors du mode strict, si une fonction est appelée avec une valeur de `this` qui n'est pas un objet, la valeur de `this` est remplacée par un objet. `null` et `undefined` deviennent `globalThis`. Les primitives comme `7` ou `'toto'` sont converties en objet en utilisant le constructeur correspondant, donc le nombre primitif `7` est converti en une classe englobante {{JSxRef("Number")}} et la chaîne de caractères `'toto'` en une classe englobante {{JSxRef("String")}}.

```js
function truc() {
  console.log(Object.prototype.toString.call(this));
}

truc.call(7); // [object Number]
truc.call("toto"); // [object String]
truc.call(undefined); // [object Window]
```

### La méthode `bind()`

Appeler [`f.bind(someObject)`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Function/bind) crée une nouvelle fonction avec le même corps et la même portée que `f`, mais la valeur de `this` est liée de manière permanente au premier argument de `bind`, peu importe comment la fonction est appelée.

```js
function f() {
  return this.a;
}

const g = f.bind({ a: "azerty" });
console.log(g()); // azerty

const h = g.bind({ a: "coucou" }); // la liaison ne fonctionne qu'une seule fois !
console.log(h()); // azerty

const o = { a: 37, f, g, h };
console.log(o.a, o.f(), o.g(), o.h()); // 37 37 azerty azerty
```

### `this` dans les fonctions fléchées

Les fonctions fléchées créent des fermetures sur la valeur de `this` du contexte d'exécution englobant. Dans l'exemple suivant, nous créons `obj` avec une méthode `getThisGetter` qui retourne une fonction qui retourne la valeur de `this`. La fonction retournée est créée comme une fonction fléchée, donc son `this` est lié de manière permanente au `this` de sa fonction englobante. La valeur de `this` à l'intérieur de `getThisGetter` peut être définie lors de l'appel, ce qui définit à son tour la valeur de retour de la fonction retournée. Nous supposons que `getThisGetter` est une fonction non stricte, ce qui signifie qu'elle est contenue dans un script non strict et non imbriquée dans une classe ou une fonction stricte.

```js
const obj = {
  obtenirAccesseurThis() {
    const accesseur = () => this;
    return accesseur;
  },
};
```

Nous pouvons appeler `obtenirAccesseurThis` comme une méthode de `obj`, ce qui lie `this` à `obj` à l'intérieur de son corps. La fonction retournée est assignée à une variable `fn`. Maintenant, lors de l'appel de `fn`, la valeur de `this` retournée est toujours celle définie par l'appel à `obtenirAccesseurThis`, qui est `obj`. Si la fonction retournée n'est pas une fonction fléchée, de tels appels font que la valeur de `this` est `globalThis`, car `obtenirAccesseurThis` est non stricte.

```js
const fn = obj.obtenirAccesseurThis();
console.log(fn() === obj); // true
```

Mais faites attention si vous détachez la méthode de `obj` sans l'appeler, car `obtenirAccesseurThis` est toujours une méthode qui a une valeur de `this` variable. Appeler `fn2()()` dans l'exemple suivant retourne `globalThis`, car il suit le `this` de `fn2()`, qui est `globalThis` puisqu'il est appelé sans être attaché à un objet.

```js
const fn2 = obj.obtenirAccesseurThis;
console.log(fn2()() === globalThis); // true hors du mode strict
```

Ce comportement est très utile lors de la définition de fonctions de rappel. En général, chaque expression de fonction crée sa propre liaison `this`, qui masque la valeur de `this` de la portée supérieure. Maintenant, vous pouvez définir des fonctions comme des fonctions fléchées si vous ne vous souciez pas de la valeur de `this`, et ne créer des liaisons `this` que là où vous en avez besoin (par exemple, dans les méthodes de classe). Voir [exemple avec `setTimeout()`](/fr/docs/Web/JavaScript/Reference/Functions/Arrow_functions#utiliser_call_bind_et_apply).

### `this` avec un accesseur ou un mutateur

`this` dans les accesseurs et les mutateurs est basé sur l'objet sur lequel la propriété est accédée, et non sur l'objet sur lequel la propriété est définie. Une fonction utilisée comme accesseur ou mutateur a son `this` lié à l'objet à partir duquel la propriété est définie ou obtenue.

```js
function som() {
  return this.a + this.b + this.c;
}

const o = {
  a: 1,
  b: 2,
  c: 3,
  get moyenne() {
    return (this.a + this.b + this.c) / 3;
  },
};

Object.defineProperty(o, "som", {
  get: som,
  enumerable: true,
  configurable: true,
});

console.log(o.moyenne, o.som); // 2 6
```

### `this` dans les gestionnaires d'évènements DOM

Lorsque qu'une fonction est utilisée comme gestionnaire d'évènements, son paramètre `this` est lié à l'élément DOM sur lequel l'écouteur est placé (certains navigateurs ne suivent pas cette convention pour les écouteurs ajoutés dynamiquement avec des méthodes autres que {{DOMxRef("EventTarget/addEventListener", "addEventListener()")}}).

```js
// Lorsqu'elle est appelée en tant qu'écouteur, elle rend l'élément concerné bleu
function bluify(e) {
  // Toujours vrai
  console.log(this === e.currentTarget);
  // vrai lorsque currentTarget et target sont le même objet
  console.log(this === e.target);
  this.style.backgroundColor = "#A5D9F3";
}

// Obtenir une liste de tous les éléments du document
const elements = document.getElementsByTagName("*");

// Ajouter bluify en tant qu'écouteur de clic afin que lorsque
// l'élément est cliqué, il devienne bleu
for (const element of elements) {
  element.addEventListener("click", bluify);
}
```

### `this` dans les gestionnaires d'évènements en incise

Quand le code est appelé depuis un [attribut de gestionnaire d'évènements](/fr/docs/Web/HTML/Reference/Attributes#attributs_de_gestionnaire_dévènements) en incise, son `this` est lié à l'élément DOM sur lequel l'écouteur est placé&nbsp;:

```html
<button onclick="alert(this.tagName.toLowerCase());">Afficher this</button>
```

L'alerte ci-dessus affiche `button`. Notez cependant que seul la portée externe a son `this` lié de cette manière&nbsp;:

```html
<button onclick="alert((function () { return this; })());">
  Afficher le this interne
</button>
```

Dans ce cas, le paramètre `this` de la fonction interne est lié à `globalThis` (c'est-à-dire l'objet par défaut hors du mode strict où `this` n'est pas passé dans l'appel).

### Méthodes liées dans les classes

Tout comme pour les fonctions régulières, la valeur de `this` dans les méthodes dépend de la manière dont elles sont appelées. Parfois, il est utile de remplacer ce comportement afin que `this` dans les classes fasse toujours référence à l'instance de la classe. Pour ce faire, liez les méthodes de la classe dans le constructeur&nbsp;:

```js
class Voiture {
  constructor() {
    // Lier direAuRevoir mais pas direBonjour pour montrer la différence
    this.direAuRevoir = this.direAuRevoir.bind(this);
  }

  direBonjour() {
    console.log(`Bonjour de ${this.name}`);
  }

  direAuRevoir() {
    console.log(`Au revoir de ${this.name}`);
  }

  get nom() {
    return "Ferrari";
  }
}

class Oiseau {
  get nom() {
    return "Kiwi";
  }
}

const voiture = new Voiture();
const oiseau = new Oiseau();

// La valeur de `this` dans les méthodes dépend de leur appelant
voiture.direBonjour(); // Bonjour de Ferrari
oiseau.direBonjour = voiture.direBonjour;
oiseau.direBonjour(); // Bonjour de Kiwi

// Pour les méthodes liées, `this` ne dépend pas de l'appelant
oiseau.direAuRevoir = voiture.direAuRevoir;
oiseau.direAuRevoir(); // Au revoir de Ferrari
```

> [!NOTE]
> Les classes sont toujours en mode strict. Appeler des méthodes avec un `this` indéfini lève une erreur si la méthode tente d'accéder à des propriétés sur `this`.
>
> ```js example-bad
> const voitureDireBonjour = voiture.direBonjour;
> voitureDireBonjour(); // TypeError because the 'direBonjour' method tries to access 'this.nom', but 'this' is undefined in strict mode.
> ```

Notez, cependant, que les méthodes liées automatiquement souffrent du même problème que [l'utilisation des fonctions fléchées pour les propriétés de classe](/fr/docs/Web/JavaScript/Reference/Functions/Arrow_functions#ne_pas_utiliser_comme_méthodes)&nbsp;: chaque instance de la classe a sa propre copie de la méthode, ce qui augmente l'utilisation de la mémoire. N'utilisez-le que lorsque c'est absolument nécessaire. Vous pouvez également imiter l'implémentation de [`Intl.DateTimeFormat.prototype.format()`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat/format#utiliser_format_avec_map)&nbsp;: définissez la propriété comme un accesseur qui retourne une fonction liée lorsqu'elle est accédée et la sauvegarde, de sorte que la fonction ne soit créée qu'une seule fois et uniquement lorsque c'est nécessaire.

### `this` dans les instructions `with`

Bien que les instructions {{JSxRef("with")}} soient obsolètes et non disponibles en mode strict, elles constituent toujours une exception aux règles normales de liaison de `this`. Si une fonction est appelée dans une instruction `with` et que cette fonction est une propriété de l'objet de portée, la valeur de `this` est liée à l'objet de portée, comme si le préfixe `obj.` existe.

```js
const obj = {
  toto() {
    return this;
  },
};

with (obj) {
  console.log(toto() === obj); // true
}
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [Le mode strict](/fr/docs/Web/JavaScript/Reference/Strict_mode)
- La propriété globale {{JSxRef("globalThis")}}
