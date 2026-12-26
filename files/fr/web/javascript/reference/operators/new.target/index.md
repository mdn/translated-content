---
title: new.target
slug: Web/JavaScript/Reference/Operators/new.target
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

La méta-propriété **`new.target`** permet de détecter si une fonction ou un constructeur a été appelé avec l'opérateur {{JSxRef("new")}}. Dans les constructeurs et les fonctions invoquées avec l'opérateur {{JSxRef("new")}}, `new.target` retourne une référence au constructeur ou à la fonction sur laquelle `new` a été appelé. Dans les appels de fonction normaux, `new.target` est {{JSxRef("undefined")}}.

{{InteractiveExample("Démonstration JavaScript&nbsp;: new.target")}}

```js interactive-example
function Toto() {
  if (!new.target) {
    throw new TypeError("l'appel du constructeur Toto sans new est invalide");
  }
}

try {
  Toto();
} catch (e) {
  console.log(e);
  // Résultat attendu : TypeError: l'appel du constructeur Toto sans new est invalide
}
```

## Syntaxe

```js-nolint
new.target
```

### Valeur

`new.target` est garanti d'être une fonction constructible ou `undefined`.

- Dans les constructeurs de classes, il fait référence à la classe sur laquelle `new` a été appelé, ce qui peut être une sous-classe du constructeur actuel, car les sous-classes appellent transitivement le constructeur de la super-classe avec [`super()`](/fr/docs/Web/JavaScript/Reference/Operators/super).
- Dans les fonctions ordinaires, si la fonction est construite directement avec {{JSxRef("new")}}, `new.target` fait référence à la fonction elle-même. Si la fonction est appelée sans `new`, `new.target` est {{JSxRef("undefined")}}. Les fonctions peuvent être utilisées comme classe de base pour [`extends`](/fr/docs/Web/JavaScript/Reference/Classes/extends), auquel cas `new.target` peut faire référence à la sous-classe.
- Si un constructeur (classe ou fonction) est appelé par {{JSxRef("Reflect.construct()")}}, alors `new.target` fait référence à la valeur passée en tant que `newTarget` (qui par défaut est `target`).
- Dans [les fonctions fléchées](/fr/docs/Web/JavaScript/Reference/Functions/Arrow_functions), `new.target` est hérité du contexte englobant. Si la fonction fléchée n'est pas définie à l'intérieur d'une autre classe ou fonction qui possède une {{Glossary("binding", "liaison")}} `new.target`, alors une erreur de syntaxe est levée.
- Dans [les blocs d'initialisation statiques](/fr/docs/Web/JavaScript/Reference/Classes/Static_initialization_blocks), `new.target` est {{JSxRef("undefined")}}.

## Description

La syntaxe `new.target` se compose du mot-clé `new`, suivi d'un point puis de l'identifiant `target`. Comme `new` est un [mot réservé](/fr/docs/Web/JavaScript/Reference/Lexical_grammar#mots_réservés) et non un identifiant, il ne s'agit pas d'un [accesseur de propriété](/fr/docs/Web/JavaScript/Reference/Operators/Property_accessors), mais d'une syntaxe d'expression spéciale.

La méta-propriété `new.target` est disponible dans tous les corps de fonctions/classes&nbsp;; utiliser `new.target` en dehors des fonctions ou des classes est une erreur de syntaxe.

## Exemples

### `new.target` dans les appels de fonction

Dans les appels normaux de fonction (par opposition aux appels de fonction constructeur), `new.target` est {{JSxRef("undefined")}}. Cela permet de détecter si une fonction a été appelée avec {{JSxRef("new")}} en tant que constructeur.

```js
function Toto() {
  if (!new.target) throw "Toto() doit être appelé avec new";
  console.log("Toto instancié avec new");
}

new Toto(); // affiche "Toto instancié avec new" dans la console
Toto(); // lève l'exception avec "Toto doit être appelé avec new"
```

### `new.target` dans les constructeurs

Dans les constructeurs de classe, `new.target` fait référence au constructeur qui a été directement invoqué par `new`. C'est également le cas si le constructeur se trouve dans une classe parente et a été délégué depuis un constructeur enfant. `new.target` pointe vers la classe sur laquelle `new` a été appelé. Par exemple, lorsque `b` a été initialisé avec `new B()`, le nom de `B` a été affiché&nbsp;; et de même, dans le cas de `a`, le nom de la classe `A` a été affiché.

```js
class A {
  constructor() {
    console.log(new.target.name);
  }
}

class B extends A {
  constructor() {
    super();
  }
}

const a = new A(); // affiche "A"
const b = new B(); // affiche "B"
```

### `new.target` avec `Reflect.construct()`

Avant {{JSxRef("Reflect.construct()")}} ou les classes, il était courant d'implémenter l'héritage en passant la valeur de {{JSxRef("this")}}, et en laissant le constructeur de base la modifier.

```js example-bad
function Base() {
  this.name = "Base";
}

function Etendue() {
  // La seule façon de faire fonctionner le constructeur Base() sur la
  // valeur existante `this` au lieu d'un nouvel objet que `new` crée.
  Base.call(this);
  this.otherProperty = "Étendue";
}

Object.setPrototypeOf(Etendue.prototype, Base.prototype);
Object.setPrototypeOf(Etendue, Base);

console.log(new Etendue()); // Étendue { name: 'Base', otherProperty: 'Étendue' }
```

Cependant, {{JSxRef("Function/call", "call()")}} et {{JSxRef("Function/apply", "apply()")}} appellent en réalité la fonction au lieu de la _construire_, donc `new.target` a la valeur `undefined`. Cela signifie que si `Base()` vérifie si elle est construite avec `new`, une erreur est levée, ou elle peut se comporter de manière inattendue. Par exemple, vous ne pouvez pas étendre {{JSxRef("Map/Map", "Map")}} de cette manière, car le constructeur `Map()` ne peut pas être appelé sans `new`.

Tous les constructeurs natifs construisent directement toute la chaîne de prototypes de la nouvelle instance en lisant `new.target.prototype`. Donc, pour s'assurer que (1) `Base` est construit avec `new`, et (2) `new.target` pointe vers la sous-classe au lieu de `Base` lui-même, nous devons utiliser {{JSxRef("Reflect.construct()")}}.

```js
function MeilleurTableauAssociatif(entrees) {
  // Appelle le constructeur de la classe de base, mais en définissant
  // `new.target` sur la sous-classe, afin que l'instance créée ait la
  // chaîne de prototypes correcte.
  return Reflect.construct(Map, [entrees], MeilleurTableauAssociatif);
}

MeilleurTableauAssociatif.prototype.upsert = function (cle, actions) {
  if (this.has(cle)) {
    this.set(cle, actions.update(this.get(cle)));
  } else {
    this.set(cle, actions.insert());
  }
};

Object.setPrototypeOf(MeilleurTableauAssociatif.prototype, Map.prototype);
Object.setPrototypeOf(MeilleurTableauAssociatif, Map);

const tableauAssociatif = new MeilleurTableauAssociatif([["a", 1]]);
tableauAssociatif.upsert("a", {
  update: (valeur) => valeur + 1,
  insert: () => 1,
});
console.log(tableauAssociatif.get("a")); // 2
```

> [!NOTE]
> Dans les faits, en raison de l'absence de `Reflect.construct()`, il n'est pas possible de sous-classer correctement les objets intégrés (comme la sous-classe [`Error`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Error#types_derreur_personnalisés)) lors de la transpilation vers du code pré-ES6.

Cependant, si vous écrivez du code ES6, il est préférable d'utiliser les classes et `extends`, car c'est plus lisible et moins sujet aux erreurs.

```js
class MeilleurTableauAssociatif extends Map {
  // Le constructeur est omis, car il s'agit simplement de celui par défaut

  upsert(cle, actions) {
    if (this.has(cle)) {
      this.set(cle, actions.update(this.get(cle)));
    } else {
      this.set(cle, actions.insert());
    }
  }
}

const tableauAssociatif = new MeilleurTableauAssociatif([["a", 1]]);
tableauAssociatif.upsert("a", {
  update: (valeur) => valeur + 1,
  insert: () => 1,
});
console.log(tableauAssociatif.get("a")); // 2
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [Les fonctions](/fr/docs/Web/JavaScript/Reference/Functions)
- [Les classes](/fr/docs/Web/JavaScript/Reference/Classes)
- L'opérateur {{JSxRef("new")}}
- Le mot-clé {{JSxRef("this")}}
