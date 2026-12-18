---
title: extends
slug: Web/JavaScript/Reference/Classes/extends
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

Le mot-clé **`extends`** est utilisé dans les [déclarations](/fr/docs/Web/JavaScript/Reference/Statements/class) et [expressions de classes](/fr/docs/Web/JavaScript/Reference/Operators/class) pour créer une classe qui est une sous-classe d'une autre classe.

{{InteractiveExample("Démonstration JavaScript&nbsp;: Étendre une classe", "taller")}}

```js interactive-example
class DateFormatter extends Date {
  getFormattedDate() {
    const months = [
      "Jan",
      "Feb",
      "Mar",
      "Apr",
      "May",
      "Jun",
      "Jul",
      "Aug",
      "Sep",
      "Oct",
      "Nov",
      "Dec",
    ];
    return `${this.getDate()}-${months[this.getMonth()]}-${this.getFullYear()}`;
  }
}

console.log(new DateFormatter("August 19, 1975 23:15:30").getFormattedDate());
// Résultat attendu : "19-Aug-1975"
```

## Syntaxe

```js-nolint
class ChildClass extends ParentClass { /* … */ }
```

- `ParentClass`
  - : Une expression qui évalue à une fonction constructeur (y compris une classe) ou à `null`.

## Description

Le mot-clé `extends` peut être utilisé pour créer des sous-classes de classes personnalisées ainsi que d'objets natifs.

Tout constructeur qui peut être appelé avec {{JSxRef("new")}} et qui possède la propriété [`prototype`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Function/prototype) peut être candidat pour la classe parente. Les deux conditions doivent être remplies — par exemple, les [fonctions liées](/fr/docs/Web/JavaScript/Reference/Global_Objects/Function/bind) et {{JSxRef("Proxy")}} peuvent être construits, mais elles n'ont pas de propriété `prototype`, donc elles ne peuvent pas être sous-classées.

```js
function ClasseAncienStyle() {
  this.unePropriete = 1;
}
ClasseAncienStyle.prototype.uneMethode = function () {};

class ClasseEnfant extends ClasseAncienStyle {}

class ClasseModerne {
  unePropriete = 1;
  uneMethode() {}
}

class UneClasseEnfant extends ClasseModerne {}
```

La propriété `prototype` de la `ClasseParente` doit être un {{JSxRef("Object")}} ou [`null`](/fr/docs/Web/JavaScript/Reference/Operators/null), mais vous vous en souciez rarement en pratique, car un `prototype` non objet ne se comporte pas correctement de toute façon. (Il est ignoré par l'opérateur {{JSxRef("new")}}.)

```js
function ClasseParente() {}
ClasseParente.prototype = 3;

class ClasseEnfant extends ClasseParente {}
// Uncaught TypeError: Class extends value does not have valid prototype property 3

console.log(Object.getPrototypeOf(new ClasseParente()));
// [Object: null prototype] {}
// N'est pas réellement un nombre !
```

`extends` définit le prototype à la fois pour `ClasseEnfant` et `ClasseEnfant.prototype`.

|                                 | Prototype de `ClasseEnfant` | Prototype de `ClasseEnfant.prototype` |
| ------------------------------- | --------------------------- | ------------------------------------- |
| `extends` clause absente        | `Function.prototype`        | `Object.prototype`                    |
| [`extends null`](#étendre_null) | `Function.prototype`        | `null`                                |
| `extends ClasseParente`         | `ClasseParente`             | `ClasseParente.prototype`             |

```js
class ClasseParente {}
class ClasseEnfant extends ClasseParente {}

// Permet l'héritage des propriétés statiques
Object.getPrototypeOf(ClasseEnfant) === ClasseParente;
// Permet l'héritage des propriétés d'instance
Object.getPrototypeOf(ClasseEnfant.prototype) === ClasseParente.prototype;
```

Le côté droit de `extends` n'a pas besoin d'être un identifiant. Vous pouvez utiliser n'importe quelle expression qui évalue à un constructeur. C'est souvent utile pour créer des [mixins](#mix-ins). La valeur de `this` dans l'expression `extends` est le `this` entourant la définition de la classe, et se référer au nom de la classe est une {{JSxRef("ReferenceError")}}, car la classe n'est pas encore initialisée. {{JSxRef("Operators/await", "await")}} et {{JSxRef("Operators/yield", "yield")}} fonctionnent comme prévu dans cette expression.

```js
class UneClasse extends class {
  constructor() {
    console.log("Classe de base");
  }
} {
  constructor() {
    super();
    console.log("Classe dérivée");
  }
}

new UneClasse();
// Classe de base
// Classe dérivée
```

Le constructeur de la classe de base peut retourner n'importe quelle valeur, mais celui de la classe dérivée doit retourner un objet ou `undefined`, faute de quoi une {{JSxRef("TypeError")}} est levée.

```js
class ClasseParente {
  constructor() {
    return 1;
  }
}

console.log(new ClasseParente()); // ClasseParente {}
// La valeur de retour est ignorée, car ce n'est pas un objet
// Ce comportement correspond à celui des constructeurs de fonctions

class ClasseEnfant extends ClasseParente {
  constructor() {
    super();
    return 1;
  }
}

console.log(new ClasseEnfant()); // TypeError: Derived constructors may only return object or undefined
```

Si le constructeur de la classe parente retourne un objet, cet objet sert de valeur `this` à la classe dérivée lors de l'initialisation des [champs de classe](/fr/docs/Web/JavaScript/Reference/Classes/Public_class_fields). Cette technique est appelée [«&nbsp;remplacement de la valeur de retour&nbsp;»](/fr/docs/Web/JavaScript/Reference/Classes/Private_elements#retourner_un_objet_surchargé), et permet de définir les champs d'une classe dérivée (y compris les champs [privés](/fr/docs/Web/JavaScript/Reference/Classes/Private_elements)) sur des objets sans lien avec cette classe.

### Sous-classer les classes natives

> [!WARNING]
> Le comité de standardisation estime désormais que le mécanisme de création de sous-classes des objets natifs des versions précédentes de la spécification est trop complexe et a des conséquences non négligeables sur les performances et la sécurité. Les nouvelles méthodes natives tiennent moins compte des sous-classes, et les équipes qui développent les moteurs [étudient la possibilité de supprimer certains mécanismes de création de sous-classes <sup>(angl.)</sup>](https://github.com/tc39/proposal-rm-builtin-subclassing). Envisagez la composition plutôt que l'héritage pour enrichir les objets natifs.

Voici quelques comportements auxquels vous pouvez vous attendre lorsque vous étendez une classe&nbsp;:

- Lorsque vous appelez une méthode statique de fabrique (comme {{JSxRef("Promise.resolve()")}} ou {{JSxRef("Array.from()")}}) sur une sous-classe, l'instance retournée est toujours une instance de cette sous-classe.
- Lorsque vous appelez une méthode d'instance qui retourne une nouvelle instance (comme {{JSxRef("Promise.prototype.then()")}} ou {{JSxRef("Array.prototype.map()")}}) sur une sous-classe, l'instance retournée est toujours une instance de cette sous-classe.
- Les méthodes d'instance tentent de déléguer à un ensemble minimal de méthodes primitives lorsque c'est possible. Par exemple, pour une sous-classe de {{JSxRef("Promise")}}, la surcharge de {{JSxRef("Promise/then", "then()")}} modifie automatiquement le comportement de {{JSxRef("Promise/catch", "catch()")}}&nbsp;; pour une sous-classe de {{JSxRef("Map")}}, la surcharge de {{JSxRef("Map/set", "set()")}} modifie automatiquement le comportement du constructeur {{JSxRef("Map/Map", "Map()")}}.

Cependant, la mise en œuvre correcte de ces comportements demande des efforts importants.

- Le premier comportement exige que la méthode statique lise la valeur de [`this`](/fr/docs/Web/JavaScript/Reference/Operators/this) pour obtenir le constructeur qui crée l'instance retournée. Cela signifie que `[p1, p2, p3].map(Promise.resolve)` déclenche une erreur, car le `this` dans `Promise.resolve` vaut `undefined`. Un moyen de corriger cela consiste à revenir à la classe de base si `this` n'est pas un constructeur, comme le fait {{JSxRef("Array.from()")}}, mais la classe de base reste alors traitée comme un cas particulier.
- Le deuxième comportement exige que la méthode d'instance lise [`this.constructor`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Object/constructor) pour obtenir la fonction constructeur. Cependant, `new this.constructor()` peut casser du code ancien, car la propriété `constructor` est modifiable et configurable, sans aucune protection. C'est pourquoi de nombreuses méthodes natives qui copient des éléments utilisent plutôt la propriété [`[Symbol.species]`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Symbol/species) du constructeur (qui retourne par défaut `this`, le constructeur lui-même). Toutefois, `[Symbol.species]` permet d'exécuter du code arbitraire et de créer des instances de tout type, ce qui soulève un problème de sécurité et complique beaucoup la création de sous-classes.
- Le troisième comportement entraîne l'exécution visible de code personnalisé, ce qui complique la mise en œuvre de nombreuses optimisations. Par exemple, si le constructeur `Map()` reçoit un itérable contenant _x_ éléments, il doit appeler visiblement la méthode `set()` _x_ fois, au lieu de simplement copier les éléments dans son stockage interne.

Ces problèmes ne concernent pas uniquement les classes natives. Pour vos propres classes, vous devez probablement prendre les mêmes décisions. Cependant, l'optimisation et la sécurité comptent davantage pour les classes natives. Les nouvelles méthodes natives construisent toujours la classe de base et appellent aussi peu de méthodes personnalisées que possible. Pour sous-classer des classes natives tout en obtenant les comportements décrits ci-dessus, vous devez surcharger toutes les méthodes dont le comportement par défaut est directement défini. L'ajout de méthodes à la classe de base peut également casser la sémantique de votre sous-classe, car celle-ci les hérite par défaut. Il vaut donc mieux étendre les classes natives par [_composition_](#avoiding_inheritance).

### Étendre `null`

`extends null` a été conçu pour permettre de créer facilement des [objets qui n'héritent pas de `Object.prototype`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Object#objet_avec_prototype_null). Cependant, faute de décision tranchée sur l'appel éventuel de `super()` dans le constructeur, il n'est pas possible en pratique de construire une telle classe avec un constructeur qui ne retourne pas d'objet. [Le comité TC39 travaille à réactiver cette fonctionnalité <sup>(angl.)</sup>](https://github.com/tc39/ecma262/pull/1321).

```js
new (class extends null {})();
// TypeError: Super constructor null of anonymous class is not a constructor

new (class extends null {
  constructor() {}
})();
// ReferenceError: Must call super constructor in derived class before accessing 'this' or returning from derived constructor

new (class extends null {
  constructor() {
    super();
  }
})();
// TypeError: Super constructor null of anonymous class is not a constructor
```

À la place, vous devez retourner explicitement une instance depuis le constructeur.

```js
class ClasseNulle extends null {
  constructor() {
    // Utiliser new.target permet aux classes dérivées de
    // disposer de la chaîne de prototypes correcte
    return Object.create(new.target.prototype);
  }
}

const proto = Object.getPrototypeOf;
console.log(proto(proto(new ClasseNulle()))); // null
```

## Exemples

### Utiliser `extends`

Le premier exemple crée une classe appelée `Carre` à partir d'une classe appelée `Polygone`. Cet exemple est extrait de cette [démonstration en direct <sup>(angl.)</sup>](https://googlechrome.github.io/samples/classes-es6/index.html) [(source) <sup>(angl.)</sup>](https://github.com/GoogleChrome/samples/blob/gh-pages/classes-es6/index.html).

```js
class Carre extends Polygone {
  constructor(longueur) {
    // Ici, il appelle le constructeur de la classe parente avec les longueurs
    // fournies pour la largeur et la hauteur du Polygone
    super(longueur, longueur);
    // Note : Dans les classes dérivées, super() doit être appelé avant d'utiliser 'this'.
    // L'omission de cet appel provoque une erreur de référence.
    this.nom = "Carré";
  }

  get aire() {
    return this.hauteur * this.largeur;
  }
}
```

### Étendre des objets simples

Les classes ne peuvent pas étendre des objets ordinaires (non constructibles). Si vous voulez hériter d'un objet ordinaire en rendant toutes les propriétés de cet objet disponibles sur les instances héritées, vous pouvez utiliser à la place {{JSxRef("Object.setPrototypeOf()")}}&nbsp;:

```js
const Animal = {
  parler() {
    console.log(`${this.nom} fait du bruit.`);
  },
};

class Chien {
  constructor(nom) {
    this.nom = nom;
  }
}

Object.setPrototypeOf(Chien.prototype, Animal);

const d = new Chien("Chance");
d.parler(); // Chance fait du bruit.
```

### Étendre les objets natifs

Cet exemple étend l'objet natif {{JSxRef("Date")}}. Cet exemple est extrait de cette [démonstration en direct <sup>(angl.)</sup>](https://googlechrome.github.io/samples/classes-es6/index.html) [(source) <sup>(angl.)</sup>](https://github.com/GoogleChrome/samples/blob/gh-pages/classes-es6/index.html).

```js-nolint
class MaDate extends Date {
  getFormattedDate() {
    const mois = [
      "Jan", "Feb", "Mar", "Apr", "May", "Jun",
      "Jul", "Aug", "Sep", "Oct", "Nov", "Dec",
    ];
    return `${this.getDate()}-${mois[this.getMonth()]}-${this.getFullYear()}`;
  }
}
```

### Étendre `Object`

Tous les objets JavaScript héritent par défaut de `Object.prototype`, donc écrire `extends Object` semble redondant à première vue. La seule différence par rapport à ne pas écrire `extends` du tout est que le constructeur lui-même hérite des méthodes statiques de `Object`, telles que {{JSxRef("Object.keys()")}}. Cependant, comme aucune méthode statique de `Object` n'utilise la valeur `this`, il n'y a toujours aucune valeur à hériter de ces méthodes statiques.

Le constructeur {{JSxRef("Object/Object", "Object()")}} traite de manière spéciale le scénario de sous-classe. S'il est appelé implicitement avec [`super()`](/fr/docs/Web/JavaScript/Reference/Operators/super), il initialise toujours un nouvel objet avec `new.target.prototype` comme prototype. Toute valeur passée à `super()` est ignorée.

```js
class C extends Object {
  constructor(v) {
    super(v);
  }
}

console.log(new C(1) instanceof Number); // false
console.log(C.keys({ a: 1, b: 2 })); // [ 'a', 'b' ]
```

Comparez ce comportement avec celui d'une enveloppe personnalisée qui ne traite pas spécialement les sous-classes&nbsp;:

```js
function MonObjet(v) {
  return new Object(v);
}
class D extends MonObjet {
  constructor(v) {
    super(v);
  }
}
console.log(new D(1) instanceof Number); // true
```

### Espèces

Vous pouvez vouloir retourner des objets {{JSxRef("Array")}} dans votre classe de tableaux dérivée `MonTableau`. Le modèle d'espèce permet de remplacer les constructeurs par défaut.

Par exemple, lorsque vous utilisez des méthodes telles que {{JSxRef("Array.prototype.map()")}} qui retournent le constructeur par défaut, vous voulez que ces méthodes retournent un objet `Array` parent plutôt qu'un objet `MonTableau`. Le symbole {{JSxRef("Symbol.species")}} vous permet de le faire&nbsp;:

```js
class MonTableau extends Array {
  // Remplace l'espèce par le constructeur Array parent
  static get [Symbol.species]() {
    return Array;
  }
}

const a = new MonTableau(1, 2, 3);
const associe = a.map((x) => x * x);

console.log(associe instanceof MonTableau); // false
console.log(associe instanceof Array); // true
```

Ce comportement est mis en œuvre par de nombreuses méthodes natives de copie. Pour connaître les limites de cette fonctionnalité, consultez la section sur la [création de sous-classes de classes natives](#sous-classer_les_classes_natives).

### Mix-ins

Les sous-classes abstraites ou <i lang="en">mix-ins</i> sont des modèles pour les classes. Une classe ne peut avoir qu'une seule superclasse, donc l'héritage multiple à partir de classes utilitaires, par exemple, n'est pas possible. La fonctionnalité doit être fournie par la superclasse.

Une fonction ayant une superclasse en entrée et une sous-classe étendant cette superclasse en sortie peut être &utilisée pour implémenter des <i lang="en">mix-ins</i>&nbsp;:

```js
const calculatorMixin = (Base) =>
  class extends Base {
    calc() {}
  };

const randomizerMixin = (Base) =>
  class extends Base {
    randomize() {}
  };
```

Une classe qui utilise ces mix-ins peut alors être écrite ainsi&nbsp;:

```js
class Toto {}
class Truc extends calculatorMixin(randomizerMixin(Toto)) {}
```

### Éviter l'héritage

L'héritage est une relation de couplage très forte en programmation orientée objet. Cela signifie que tous les comportements de la classe de base sont hérités par la sous-classe par défaut, ce qui n'est pas toujours ce que vous souhaitez. Par exemple, considérez l'implémentation d'un `TableauAssociatifLectureSeule`&nbsp;:

```js
class TableauAssociatifLectureSeule extends Map {
  set() {
    throw new TypeError(
      "Un tableau associatif en lecture seule doit être défini au moment de la construction.",
    );
  }
}
```

Il s'avère que `TableauAssociatifLectureSeule` n'est pas constructible, car le constructeur [`Map()`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Map/Map) appelle la méthode `set()` de l'instance.

```js
const m = new TableauAssociatifLectureSeule([["a", 1]]); // TypeError: A read-only map must be set at construction time.
```

Vous pouvez contourner ce problème en utilisant un indicateur privé pour signaler si l'instance est en cours de construction. Cependant, un problème plus important de cette conception est qu'elle enfreint le [principe de substitution de Liskov <sup>(angl.)</sup>](https://en.wikipedia.org/wiki/Liskov_substitution_principle), selon lequel une sous-classe doit pouvoir remplacer sa superclasse. Si une fonction attend un objet `Map`, elle doit aussi pouvoir utiliser un objet `TableauAssociatifLectureSeule`, ce qui échoue ici.

L'héritage mène souvent au [problème du cercle et de l'ellipse <sup>(angl.)</sup>](https://en.wikipedia.org/wiki/Circle%E2%80%93ellipse_problem), car aucun des deux types ne correspond parfaitement au comportement de l'autre, bien qu'ils partagent de nombreux traits. En général, sauf très bonne raison d'utiliser l'héritage, il vaut mieux utiliser la composition. La composition signifie qu'une classe référence un objet d'une autre classe et n'utilise cet objet que comme détail d'implémentation.

```js
class TableauAssociatifLectureSeule {
  #donnee;
  constructor(valeurs) {
    this.#donnee = new Map(valeurs);
  }
  get(cle) {
    return this.#donnee.get(cle);
  }
  has(cle) {
    return this.#donnee.has(cle);
  }
  get size() {
    return this.#donnee.size;
  }
  *keys() {
    yield* this.#donnee.keys();
  }
  *values() {
    yield* this.#donnee.values();
  }
  *entries() {
    yield* this.#donnee.entries();
  }
  *[Symbol.iterator]() {
    yield* this.#donnee[Symbol.iterator]();
  }
}
```

Dans ce cas, la classe `TableauAssociatifLectureSeule` n'est pas une sous-classe de `Map`, mais elle implémente encore la plupart des mêmes méthodes. Cela signifie davantage de duplication de code, mais aussi que la classe `TableauAssociatifLectureSeule` ne dépend pas fortement de la classe `Map` et ne cesse pas facilement de fonctionner si la classe `Map` change, ce qui évite les [problèmes sémantiques de la création de sous-classes de classes natives](#sous-classer_les_classes_natives). Par exemple, si la classe `Map` ajoute une nouvelle méthode utilitaire, telle que [`getOrInsert()` <sup>(angl.)</sup>](https://github.com/tc39/proposal-upsert), qui n'appelle pas `set()`, la classe `TableauAssociatifLectureSeule` perd son caractère de lecture seule si elle n'est pas également mise à jour pour remplacer `getOrInsert()`. De plus, les objets `TableauAssociatifLectureSeule` n'ont pas du tout de méthode `set`, ce qui est plus précis que de déclencher une erreur à l'exécution.

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- Le guide [pour utiliser les classes](/fr/docs/Web/JavaScript/Guide/Using_classes)
- [Les classes](/fr/docs/Web/JavaScript/Reference/Classes)
- La méthode {{JSxRef("Classes/constructor", "constructor")}}
- La déclaration {{JSxRef("Statements/class", "class")}}
- L'opérateur {{JSxRef("Operators/super", "super")}}
