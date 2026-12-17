---
title: Classes
slug: Web/JavaScript/Reference/Classes
l10n:
  sourceCommit: 389605121ed8ea78cc1878f31bbca6759cc7417d
---

Les classes sont un modèle pour créer des objets. Elles encapsulent des données avec du code pour travailler sur ces données. Les classes en JS sont basées sur les [prototypes](/fr/docs/Web/JavaScript/Guide/Inheritance_and_the_prototype_chain) mais possèdent également une syntaxe et une sémantique qui leur sont propres.

Pour plus d'exemples et d'explications, voir le guide [Utiliser des classes](/fr/docs/Web/JavaScript/Guide/Using_classes).

## Description

### Définir des classes

Les classes sont en fait des «&nbsp;[fonctions](/fr/docs/Web/JavaScript/Reference/Functions) spéciales&nbsp;», et tout comme on peut définir des [expressions de fonctions](/fr/docs/Web/JavaScript/Reference/Operators/function) et des [déclarations de fonctions](/fr/docs/Web/JavaScript/Reference/Statements/function), une classe peut être définie de deux manières&nbsp;: par [expression de classe](/fr/docs/Web/JavaScript/Reference/Operators/class) ou par [déclaration de classe](/fr/docs/Web/JavaScript/Reference/Statements/class).

```js
// Déclaration
class Rectangle {
  constructor(hauteur, largeur) {
    this.hauteur = hauteur;
    this.largeur = largeur;
  }
}

// Expression ; la classe est anonyme mais assignée à une variable
const Rectangle = class {
  constructor(hauteur, largeur) {
    this.hauteur = hauteur;
    this.largeur = largeur;
  }
};

// Expression ; la classe a son propre nom
const Rectangle = class Rectangle2 {
  constructor(hauteur, largeur) {
    this.hauteur = hauteur;
    this.largeur = largeur;
  }
};
```

Comme les expressions de fonctions, les expressions de classes peuvent être anonymes ou avoir un nom différent de la variable à laquelle elles sont assignées. Cependant, contrairement aux déclarations de fonctions, les déclarations de classes ont les mêmes restrictions de [zone morte temporelle](/fr/docs/Web/JavaScript/Reference/Statements/let#zone_morte_temporelle_tdz) que `let` ou `const` et se comportent comme si elles ne sont pas [remontées](/fr/docs/Web/JavaScript/Guide/Using_classes#remontée_des_déclarations_de_classe).

### Corps d'une classe

Le corps d'une classe est la partie contenue entre les accolades `{}`. C'est dans cette partie que l'on définit les membres de la classe, tels que les méthodes ou le constructeur.

Le corps d'une classe est exécuté en [mode strict](/fr/docs/Web/JavaScript/Reference/Strict_mode) même sans la directive `"use strict"`.

Un élément de classe peut être caractérisé par trois aspects&nbsp;:

- Type&nbsp;: Accesseur, mutateur, méthode ou champ
- Emplacement&nbsp;: Statique ou instance
- Visibilité&nbsp;: Publique ou privée

Ensemble, ils donnent 16 combinaisons possibles. Pour diviser la référence de manière plus logique et éviter le chevauchement du contenu, les différents éléments sont présentés en détail sur différentes pages&nbsp;:

- [Définitions de méthode](/fr/docs/Web/JavaScript/Reference/Functions/Method_definitions)
  - : Méthode d'instance publique
- [Accesseurs](/fr/docs/Web/JavaScript/Reference/Functions/get)
  - : Accesseur d'instance publique
- [Mutateurs](/fr/docs/Web/JavaScript/Reference/Functions/set)
  - : Mutateur d'instance publique
- [Champs de classe publics](/fr/docs/Web/JavaScript/Reference/Classes/Public_class_fields)
  - : Champ d'instance publique
- [`static`](/fr/docs/Web/JavaScript/Reference/Classes/static)
  - : Méthode, accesseur, mutateur et champ statique public
- [Éléments privés](/fr/docs/Web/JavaScript/Reference/Classes/Private_elements)
  - : Tout ce qui est privé

> [!NOTE]
> Les éléments privés ont la restriction selon laquelle tous les noms privés déclarés dans la même classe doivent être uniques, sauf pour une paire accesseur/mutateur où les deux sont statiques ou les deux sont d'instance. Toutes les autres propriétés publiques n'ont pas cette restriction — vous pouvez avoir plusieurs propriétés publiques avec le même nom, et la dernière écrase les autres. C'est le même comportement que dans les [initialisations d'objet](/fr/docs/Web/JavaScript/Reference/Operators/Object_initializer#noms_de_propriété_dupliqués).

De plus, il existe deux syntaxes spéciales pour les éléments de classe&nbsp;: [`constructor`](#constructor) et [blocs d'initialisation statiques](#blocs_dinitialisation_statiques), avec leurs propres références.

#### Constructeur

La méthode {{JSxRef("Classes/constructor", "constructor")}} est une méthode spéciale qui permet de créer et d'initialiser un objet créé avec une classe. Il ne peut y avoir qu'une seule méthode spéciale avec le nom «&nbsp;constructor&nbsp;» dans une classe — une {{JSxRef("SyntaxError")}} est levée si la classe contient plus d'une occurrence d'une méthode `constructor`.

Un constructeur peut utiliser le mot-clé [`super`](/fr/docs/Web/JavaScript/Reference/Operators/super) pour appeler le constructeur de la superclasse.

Vous pouvez créer des propriétés d'instance à l'intérieur du constructeur&nbsp;:

```js
class Rectangle {
  constructor(hauteur, largeur) {
    this.hauteur = hauteur;
    this.largeur = largeur;
  }
}
```

D'une autre manière, si les valeurs de vos propriétés d'instance ne dépendent pas des arguments du constructeur, vous pouvez les définir comme des [champs de classe](#déclarations_de_champs).

#### Blocs d'initialisation statiques

Les [blocs d'initialisation statiques](/fr/docs/Web/JavaScript/Reference/Classes/Static_initialization_blocks) permettent une initialisation flexible des [propriétés statiques](#méthodes_et_champs_statiques), y compris l'évaluation des instructions lors de l'initialisation, tout en donnant accès à la portée privée.

Plusieurs blocs statiques peuvent être déclarés, et ceux-ci peuvent être entrelacés avec la déclaration de champs et de méthodes statiques (tous les éléments statiques sont évalués dans l'ordre de déclaration).

#### Méthodes

Les méthodes sont définies sur le prototype de chaque instance de classe et sont partagées par toutes les instances. Les méthodes peuvent être des fonctions simples, des fonctions asynchrones, des fonctions génératrices ou des fonctions génératrices asynchrones. Pour plus d'informations, voir [définitions de méthode](/fr/docs/Web/JavaScript/Reference/Functions/Method_definitions).

```js
class Rectangle {
  constructor(hauteur, largeur) {
    this.hauteur = hauteur;
    this.largeur = largeur;
  }
  // Accesseur
  get aire() {
    return this.calculerAire();
  }
  // Méthode
  calculerAire() {
    return this.hauteur * this.largeur;
  }
  *obtenirCotes() {
    yield this.hauteur;
    yield this.largeur;
    yield this.hauteur;
    yield this.largeur;
  }
}

const carre = new Rectangle(10, 10);

console.log(carre.aire); // 100
console.log([...carre.obtenirCotes()]); // [10, 10, 10, 10]
```

#### Méthodes et champs statiques

Le mot-clé {{JSxRef("Classes/static", "static")}} permet de définir une méthode ou un champ statique pour une classe. Les propriétés statiques (champs et méthodes) sont définies sur la classe elle-même plutôt que sur chaque instance. Les méthodes statiques sont souvent utilisées pour créer des fonctions utilitaires pour une application, tandis que les champs statiques sont utiles pour les caches, la configuration fixe ou toute autre donnée qui n'a pas besoin d'être répliquée sur les instances.

```js
class Point {
  constructor(x, y) {
    this.x = x;
    this.y = y;
  }

  static nomAffiche = "Point";
  static distance(a, b) {
    const dx = a.x - b.x;
    const dy = a.y - b.y;

    return Math.hypot(dx, dy);
  }
}

const p1 = new Point(5, 5);
const p2 = new Point(10, 10);
p1.nomAffiche; // undefined
p1.distance; // undefined
p2.nomAffiche; // undefined
p2.distance; // undefined

console.log(Point.nomAffiche); // "Point"
console.log(Point.distance(p1, p2)); // 7.0710678118654755
```

#### Déclarations de champs

Avec la syntaxe de déclaration des champs de classe, l'exemple du [constructeur](#constructor) peut être écrit comme suit&nbsp;:

```js
class Rectangle {
  hauteur = 0;
  largeur;
  constructor(hauteur, largeur) {
    this.hauteur = hauteur;
    this.largeur = largeur;
  }
}
```

Les champs de classe sont similaires aux propriétés d'objet, et non aux variables, donc on n'utilise pas de mots-clés tels que `const` pour les déclarer. En JavaScript, les [éléments privés](#éléments_privés) utilisent une syntaxe d'identifiant spéciale, donc les mots-clés modificateurs comme `public` et `private` ne doivent pas être utilisés non plus.

Comme on le voit ci-dessus, les champs peuvent être déclarés avec ou sans valeur par défaut. Les champs sans valeur par défaut ont pour valeur `undefined`. En déclarant les champs à l'avance, les définitions de classes deviennent plus auto-documentées, et les champs sont toujours présents, ce qui aide à l'optimisation.

Voir [champs de classe publics](/fr/docs/Web/JavaScript/Reference/Classes/Public_class_fields) pour plus d'informations.

#### Éléments privés

En utilisant des champs privés, la définition peut être affinée comme suit.

```js
class Rectangle {
  #hauteur = 0;
  #largeur;
  constructor(hauteur, largeur) {
    this.#hauteur = hauteur;
    this.#largeur = largeur;
  }
}
```

C'est une erreur de référencer des champs privés depuis l'extérieur de la classe&nbsp;; ils ne peuvent être lus ou écrits que dans le corps de la classe.
En définissant des éléments qui ne sont pas visibles depuis l'extérieur de la classe, vous vous assurez que les utilisateur·ice·s de vos classes ne peuvent pas dépendre des détails internes, qui peuvent changer d'une version à l'autre.

Les champs privés ne peuvent être déclarés qu'à l'avance dans une déclaration de champ. Ils ne peuvent pas être créés ultérieurement en leur affectant une valeur, comme le peuvent les propriétés normales.

Les méthodes et accesseurs privés peuvent également être définis en utilisant la même syntaxe que leurs homologues publics, mais avec un identifiant commençant par `#`.

Pour plus d'informations, voir [éléments privés](/fr/docs/Web/JavaScript/Reference/Classes/Private_elements).

### Héritage

Le mot-clé {{JSxRef("Classes/extends", "extends")}} est utilisé dans les _déclarations de classe_ ou les _expressions de classe_ pour créer une classe en tant qu'enfant d'un autre constructeur (soit une classe, soit une fonction).

```js
class Animal {
  constructor(nom) {
    this.nom = nom;
  }

  parler() {
    console.log(`${this.nom} fait du bruit.`);
  }
}

class Chien extends Animal {
  constructor(nom) {
    super(nom); // appelle le constructeur de la super classe et passe le paramètre nom
  }

  parler() {
    console.log(`${this.nom} aboie.`);
  }
}

const d = new Chien("Chance");
d.parler(); // Chance aboie.
```

Si un constructeur est présent dans la sous-classe, il doit d'abord appeler `super()` avant d'utiliser `this`. Le mot-clé {{JSxRef("Operators/super", "super")}} peut également être utilisé pour appeler les méthodes correspondantes de la super classe.

```js
class Chat {
  constructor(nom) {
    this.nom = nom;
  }

  parler() {
    console.log(`${this.nom} fait du bruit.`);
  }
}

class Lion extends Chat {
  parler() {
    super.parler();
    console.log(`${this.nom} rugit.`);
  }
}

const l = new Lion("Samuel");
l.parler();
// Samuel fait du bruit.
// Samuel rugit.
```

### Ordre d'évaluation

Lorsqu'une [déclaration de `class`](/fr/docs/Web/JavaScript/Reference/Statements/class) ou une [expression de `class`](/fr/docs/Web/JavaScript/Reference/Operators/class) est évaluée, ses différents composants sont évalués dans l'ordre suivant&nbsp;:

1. La clause {{JSxRef("Classes/extends", "extends")}}, si présente, est évaluée en premier. Elle doit évaluer à une fonction constructeur valide ou à `null`, sinon une {{JSxRef("TypeError")}} est levée.
2. La méthode {{JSxRef("Classes/constructor", "constructor")}} est extraite, remplacée par une implémentation par défaut si `constructor` n'est pas présente. Cependant, comme la définition de `constructor` n'est qu'une définition de méthode, cette étape n'est pas observable.
3. Les clés de propriété des éléments de la classe sont évaluées dans l'ordre de déclaration. Si la clé de propriété est calculée, l'expression calculée est évaluée, avec la valeur de `this` définie sur la valeur de `this` entourant la classe (et non sur la classe elle-même). Aucune des valeurs de propriété n'est encore évaluée.
4. Les méthodes et accesseurs sont installés dans l'ordre de déclaration. Les méthodes et accesseurs d'instance sont installés sur la propriété `prototype` de la classe actuelle, et les méthodes et accesseurs statiques sont installés sur la classe elle-même. Les méthodes et accesseurs d'instance privés sont sauvegardés pour être installés directement sur l'instance plus tard. Cette étape n'est pas observable.
5. La classe est maintenant initialisée avec le prototype défini par `extends` et l'implémentation définie par `constructor`. Pour toutes les étapes ci-dessus, si une expression évaluée tente d'accéder au nom de la classe, une {{JSxRef("ReferenceError")}} est levée parce que la classe n'est pas encore initialisée.
6. Les valeurs des éléments de classe sont évaluées dans l'ordre de déclaration&nbsp;:
   - Pour chaque [champ d'instance](/fr/docs/Web/JavaScript/Reference/Classes/Public_class_fields) (public ou privé), son expression d'initialisation est sauvegardée. L'initialisation est évaluée lors de la création de l'instance, au début du constructeur (pour les classes de base) ou immédiatement avant que l'appel à `super()` ne retourne (pour les classes dérivées).
   - Pour chaque [champ statique](/fr/docs/Web/JavaScript/Reference/Classes/static) (public ou privé), son initialisation est évaluée avec `this` défini sur la classe elle-même, et la propriété est créée sur la classe.
   - Les [blocs d'initialisation statiques](/fr/docs/Web/JavaScript/Reference/Classes/Static_initialization_blocks) sont évalués avec `this` défini sur la classe elle-même.
7. La classe est maintenant entièrement initialisée et peut être utilisée comme fonction constructeur.

Pour savoir comment les instances sont créées, voir la référence {{JSxRef("Classes/constructor", "constructor")}}.

## Exemples

### Lier `this` avec les méthodes d'instance et statiques

Lorsqu'une méthode statique ou d'instance est appelée sans valeur pour {{JSxRef("this")}}, par exemple en assignant la méthode à une variable puis en l'appelant, la valeur de `this` est `undefined` à l'intérieur de la méthode. Ce comportement est le même même si la directive [`"use strict"`](/fr/docs/Web/JavaScript/Reference/Strict_mode) n'est pas présente, car le code à l'intérieur du corps de la `class` est toujours exécuté en mode strict.

```js
class Animal {
  parler() {
    return this;
  }
  static manger() {
    return this;
  }
}

const obj = new Animal();
obj.parler(); // l'objet Animal
const parler = obj.parler;
parler(); // undefined

Animal.manger(); // classe Animal
const manger = Animal.manger;
manger(); // undefined
```

Si nous réécrivons ce qui précède en utilisant la syntaxe traditionnelle basée sur les fonctions en mode non strict, alors les appels de méthode `this` sont automatiquement liés à {{JSxRef("globalThis")}}. En mode strict, la valeur de `this` reste `undefined`.

```js
function Animal() {}

Animal.prototype.parler = function () {
  return this;
};

Animal.manger = function () {
  return this;
};

const obj = new Animal();
const parler = obj.parler;
parler(); // objet global (hors mode strict)

const manger = Animal.manger;
manger(); // objet global (hors mode strict)
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- Le guide [pour utiliser les classes](/fr/docs/Web/JavaScript/Guide/Using_classes)
- L'instruction [`class`](/fr/docs/Web/JavaScript/Reference/Statements/class)
- [L'expression `class`](/fr/docs/Web/JavaScript/Reference/Operators/class)
- [Les fonctions](/fr/docs/Web/JavaScript/Reference/Functions)
- [ES6 en profondeur&nbsp;: Classes <sup>(angl.)</sup>](https://hacks.mozilla.org/2015/07/es6-in-depth-classes/) sur hacks.mozilla.org (2015)
