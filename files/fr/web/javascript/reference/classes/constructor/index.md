---
title: constructor
slug: Web/JavaScript/Reference/Classes/constructor
l10n:
  sourceCommit: 389605121ed8ea78cc1878f31bbca6759cc7417d
---

La méthode **`constructor`** est une méthode spéciale d'une [classe](/fr/docs/Web/JavaScript/Reference/Classes) pour créer et initialiser une instance d'objet de cette classe.

> [!NOTE]
> Cette page présente la syntaxe du `constructor`. Pour la propriété `constructor` présente sur tous les objets, voir {{JSxRef("Object.prototype.constructor")}}.

{{InteractiveExample("Démonstration JavaScript&nbsp;: Constructeur class")}}

```js interactive-example
class Polygon {
  constructor() {
    this.name = "Polygone";
  }
}

const poly = new Polygon();

console.log(poly.name);
// Résultat attendu : "Polygone"
```

## Syntaxe

```js-nolint
constructor() { /* … */ }
constructor(argument0) { /* … */ }
constructor(argument0, argument1) { /* … */ }
constructor(argument0, argument1, /* …, */ argumentN) { /* … */ }
```

Il existe quelques restrictions supplémentaires concernant la syntaxe&nbsp;:

- Une méthode de classe qui n'est pas statique et dont le nom n'est pas calculé `constructor` ne peut pas être un [accesseur](/fr/docs/Web/JavaScript/Reference/Functions/get), un [mutateur](/fr/docs/Web/JavaScript/Reference/Functions/set), une [fonction asynchrone](/fr/docs/Web/JavaScript/Reference/Statements/async_function), ou un [générateur](/fr/docs/Web/JavaScript/Reference/Statements/function*).
- Une classe ne peut pas avoir plus d'une méthode `constructor`.

## Description

Un constructeur vous permet de fournir toute initialisation personnalisée qui doit être effectuée avant que toute autre méthode puisse être appelée sur un objet instancié.

```js
class Personne {
  constructor(nom) {
    this.name = nom;
  }

  sePresenter() {
    console.log(`Bonjour, je m'appelle ${this.name}`);
  }
}

const otto = new Personne("Otto");

otto.sePresenter(); // Bonjour, je m'appelle Otto
```

Si vous ne fournissez pas votre propre constructeur, alors un constructeur par défaut est fourni pour vous.
Si votre classe est une classe de base, le constructeur par défaut est vide&nbsp;:

```js-nolint
constructor() {}
```

Si votre classe est une classe dérivée, le constructeur par défaut appelle le constructeur parent, en transmettant tous les arguments qui ont été fournis&nbsp;:

```js-nolint
constructor(...args) {
  super(...args);
}
```

> [!NOTE]
> La différence entre un constructeur explicite comme celui ci-dessus et le constructeur par défaut est que ce dernier n'invoque pas réellement [l'itérateur de tableau](/fr/docs/Web/JavaScript/Reference/Global_Objects/Array/Symbol.iterator) par le biais de [la syntaxe de propagation des arguments](/fr/docs/Web/JavaScript/Reference/Operators/Spread_syntax).

Cela permet à un code comme celui-ci de fonctionner&nbsp;:

```js
class ValidationError extends Error {
  printCustomerMessage() {
    return `La validation a échoué :-( (détails : ${this.message})`;
  }
}

try {
  throw new ValidationError("Numéro de téléphone invalide");
} catch (error) {
  if (error instanceof ValidationError) {
    console.log(error.name); // Il s'agit d'une erreur au lieu de ValidationError !
    console.log(error.printCustomerMessage());
  } else {
    console.log("Erreur inconnue", error);
    throw error;
  }
}
```

La classe `ValidationError` n'a pas besoin d'un constructeur explicite, car elle n'a pas besoin de faire d'initialisation personnalisée.
Le constructeur par défaut se charge alors d'initialiser le parent `Error` à partir de l'argument qui lui est fourni.

Cependant, si vous fournissez votre propre constructeur, et que votre classe dérive d'une certaine classe parente, alors vous devez appeler explicitement le constructeur de la classe parente en utilisant [`super()`](/fr/docs/Web/JavaScript/Reference/Operators/super).
Par exemple&nbsp;:

```js
class ValidationError extends Error {
  constructor(message) {
    super(message); // appelle le constructeur de la classe parent
    this.name = "ValidationError";
    this.code = "42";
  }

  printCustomerMessage() {
    return `La validation a échoué :-( (détails : ${this.message}, code : ${this.code})`;
  }
}

try {
  throw new ValidationError("Numéro de téléphone invalide");
} catch (error) {
  if (error instanceof ValidationError) {
    console.log(error.name); // Maintenant, c'est une ValidationError !
    console.log(error.printCustomerMessage());
  } else {
    console.log("Erreur inconnue", error);
    throw error;
  }
}
```

Utiliser [`new`](/fr/docs/Web/JavaScript/Reference/Operators/new) sur une classe passe par les étapes suivantes&nbsp;:

1. (Si c'est une classe dérivée) Le corps du `constructor` avant l'appel à `super()` est évalué. Cette partie ne doit pas accéder à `this`, car il n'est pas encore initialisé.
2. (Si c'est une classe dérivée) L'appel à `super()` est évalué, ce qui initialise la classe parente selon le même processus.
3. Les [champs](/fr/docs/Web/JavaScript/Reference/Classes/Public_class_fields) de la classe actuelle sont initialisés.
4. Le corps du `constructor` après l'appel à `super()` (ou le corps entier, si c'est une classe de base) est évalué.

Dans le corps de `constructor`, vous pouvez accéder à l'objet créé au travers de [`this`](/fr/docs/Web/JavaScript/Reference/Operators/this) et accéder à la classe qui est appelée avec [`new`](/fr/docs/Web/JavaScript/Reference/Operators/new) par [`new.target`](/fr/docs/Web/JavaScript/Reference/Operators/new.target). Notez que les méthodes (y compris les [accesseurs](/fr/docs/Web/JavaScript/Reference/Functions/get) et les [mutateurs](/fr/docs/Web/JavaScript/Reference/Functions/set)) et la [chaîne de prototypes](/fr/docs/Web/JavaScript/Guide/Inheritance_and_the_prototype_chain) sont déjà initialisées sur `this` avant que le `constructor` ne soit exécuté, donc vous pouvez même accéder aux méthodes de la sous-classe depuis le constructeur de la super-classe. Cependant, si ces méthodes utilisent `this`, le `this` n'est pas encore entièrement initialisé. Cela signifie que la lecture des champs publics de la classe dérivée retourne `undefined`, tandis que la lecture des champs privés résulte en une `TypeError`.

```js example-bad
new (class C extends class B {
  constructor() {
    console.log(this.toto());
  }
} {
  #a = 1;
  toto() {
    return this.#a; // TypeError: Cannot read private member #a from an object whose class did not declare it
    // Ce n'est pas vraiment parce que la classe ne l'a pas déclaré,
    // mais parce que le champ privé n'est pas encore initialisé
    // lorsque le constructeur de la super-classe est en cours d'exécution
  }
})();
```

La méthode `constructor` peut avoir une valeur de retour. Alors que la classe de base peut retourner n'importe quoi depuis son constructeur, la classe dérivée doit retourner un objet ou `undefined`, sinon une {{JSxRef("TypeError")}} est levée.

```js
class ClasseParente {
  constructor() {
    return 1;
  }
}

console.log(new ClasseParente()); // ClasseParente {}
// La valeur de retour est ignorée, car ce n'est pas un objet
// C'est cohérent avec les constructeurs de fonctions

class ClasseEnfant extends ClasseParente {
  constructor() {
    return 1;
  }
}

console.log(new ClasseEnfant()); // TypeError: Derived constructors may only return object or undefined
```

Si le constructeur de la classe parente retourne un objet, cet objet est utilisé comme valeur de `this` sur laquelle les [champs de classe](/fr/docs/Web/JavaScript/Reference/Classes/Public_class_fields) de la classe dérivée sont définis. Cette astuce s'appelle [«&nbsp;surcharge de retour&nbsp;»](/fr/docs/Web/JavaScript/Reference/Classes/Private_elements#retourner_lobjet_surchargé), ce qui permet aux champs d'une classe dérivée (y compris les champs [privés](/fr/docs/Web/JavaScript/Reference/Classes/Private_elements)) d'être définis sur des objets non liés.

La méthode `constructor` suit la syntaxe normale des [méthodes](/fr/docs/Web/JavaScript/Reference/Functions/Method_definitions), donc les [valeurs par défaut des paramètres](/fr/docs/Web/JavaScript/Reference/Functions/Default_parameters), les [paramètres rest](/fr/docs/Web/JavaScript/Reference/Functions/rest_parameters), etc. peuvent tous être utilisés.

```js
class Personne {
  constructor(nom = "Anonyme") {
    this.nom = nom;
  }
  sePresenter() {
    console.log(`Bonjour, je m'appelle ${this.nom}`);
  }
}

const personne = new Personne();
personne.sePresenter(); // Bonjour, je m'appelle Anonyme
```

Le constructeur doit être un nom littéral. Les [propriétés calculées](/fr/docs/Web/JavaScript/Reference/Operators/Object_initializer#noms_de_propriétés_calculés) ne peuvent pas devenir des constructeurs.

```js
class Toto {
  // C'est une propriété calculée. Elle n'est pas considérée comme un constructeur.
  ["constructor"]() {
    console.log("appelé");
    this.a = 1;
  }
}

const toto = new Toto(); // Pas de log
console.log(toto); // Toto {}
toto.constructor(); // Affiche "appelé"
console.log(toto); // Toto { a: 1 }
```

Les méthodes asynchrones qui ne sont pas statiques, les méthodes génératrices et les accesseurs ne peuvent pas avoir le nom non calculé `constructor`. Les champs de classe statiques et d'instance ne peuvent pas non plus avoir le nom non calculé `constructor`. Les noms privés ne peuvent pas s'appeler `#constructor`. Tout membre non statique avec le nom non calculé `constructor` doit être une méthode simple.

## Exemples

### Utiliser le `constructor`

Cet extrait de code est tiré de [l'échantillon de classes <sup>(angl.)</sup>](https://github.com/GoogleChrome/samples/blob/gh-pages/classes-es6/index.html) ([démonstration en direct <sup>(angl.)</sup>](https://googlechrome.github.io/samples/classes-es6/index.html)).

```js
class Carre extends Polygone {
  constructor(longueur) {
    // Ici, on appelle le constructeur de la classe parente avec des
    // longueurs fournies pour la largeur et la hauteur du polygone.
    super(longueur, longueur);
    // NOTE : Dans les classes dérivées, `super()` doit être appelé avant
    // de pouvoir utiliser `this`. Si vous ne le faites pas, cela
    // provoque une ReferenceError.
    this.nom = "Carré";
  }

  get aire() {
    return this.hauteur * this.largeur;
  }

  set aire(valeur) {
    this.hauteur = valeur ** 0.5;
    this.largeur = valeur ** 0.5;
  }
}
```

### Appeler `super` dans un constructeur lié à un prototype différent

`super()` appelle le constructeur qui est le prototype de la classe actuelle. Si vous changez le prototype de la classe actuelle elle-même, `super()` appelle le constructeur qui est le nouveau prototype. Changer le prototype de la propriété `prototype` de la classe actuelle n'affecte pas le constructeur que `super()` appelle.

```js
class Polygone {
  constructor() {
    this.nom = "Polygone";
  }
}

class Rectangle {
  constructor() {
    this.nom = "Rectangle";
  }
}

class Carre extends Polygone {
  constructor() {
    super();
  }
}

// Faire en sorte que Carre étende Rectangle (qui est une classe de base) au lieu de Polygone
Object.setPrototypeOf(Carre, Rectangle);

const nouvelleInstance = new Carre();

// nouvelleInstance est toujours une instance de Polygone, car nous
// n'avons pas changé le prototype de Carre.prototype, donc la chaîne de
// prototypes de nouvelleInstance est toujours
//   nouvelleInstance --> Carre.prototype --> Polygone.prototype
console.log(nouvelleInstance instanceof Polygone); // true
console.log(nouvelleInstance instanceof Rectangle); // false

// Cependant, comme super() appelle Rectangle en tant que constructeur,
// la propriété nom de nouvelleInstance est initialisée avec la logique
// dans Rectangle
console.log(nouvelleInstance.nom); // Rectangle
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- Le guide [pour utiliser les classes](/fr/docs/Web/JavaScript/Guide/Using_classes)
- [Les classes](/fr/docs/Web/JavaScript/Reference/Classes)
- [Blocs d'initialisation statiques](/fr/docs/Web/JavaScript/Reference/Classes/Static_initialization_blocks)
- La déclaration {{JSxRef("Statements/class", "class")}}
- L'opérateur {{JSxRef("Operators/super", "super()")}}
- La propriété {{JSxRef("Object.prototype.constructor")}}
