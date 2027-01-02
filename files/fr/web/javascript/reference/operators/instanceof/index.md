---
title: instanceof
slug: Web/JavaScript/Reference/Operators/instanceof
l10n:
  sourceCommit: 20093e6d064fe1a7efd57e70b99b4af9bb5fa970
---

L'opérateur **`instanceof`** permet de tester si la propriété `prototype` d'un constructeur apparaît quelque part dans la chaîne de prototypes d'un objet. La valeur de retour est un booléen. Son comportement peut être personnalisé avec [`Symbol.hasInstance`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Symbol/hasInstance).

{{InteractiveExample("Démonstration JavaScript&nbsp;: l'opérateur instanceof")}}

```js interactive-example
function Car(make, model, year) {
  this.make = make;
  this.model = model;
  this.year = year;
}
const auto = new Car("Honda", "Accord", 1998);

console.log(auto instanceof Car);
// Résultat attendu : true

console.log(auto instanceof Object);
// Résultat attendu : true
```

## Syntaxe

```js-nolint
object instanceof constructor
```

### Paramètres

- `object`
  - : Une expression avec [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#table) 9 (opérateurs relationnels) ou plus dont la valeur est testée.
- `constructor`
  - : Une expression avec [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#table) 10 (décalage binaire) ou plus qui évalue le constructeur à tester ou un objet avec une méthode [`[Symbol.hasInstance]()`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Symbol/hasInstance).

### Valeur de retour

Un booléen indiquant si `constructor` considère `object` comme une instance. Pour un constructeur ordinaire avec le comportement par défaut, cela vérifie si `constructor.prototype` apparaît dans la chaîne de prototypes de `object`.

### Exceptions

- {{JSxRef("TypeError")}}
  - : Levée si `constructor` n'est pas un objet. Si `constructor` n'a pas de méthode [`[Symbol.hasInstance]()`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Symbol/hasInstance), il doit également être une fonction.

## Description

L'opérateur `instanceof` teste la présence de `constructor.prototype` dans la chaîne de prototypes de `object`. Cela signifie généralement (bien que [pas toujours](#surcharger_le_comportement_de_instanceof)) que `object` a été construit avec `constructor`.

```js
// définition des constructeurs
function C() {}
function D() {}

const o = new C();

// true, car : Object.getPrototypeOf(o) === C.prototype
o instanceof C;

// false, car D.prototype n'existe pas dans la chaîne de prototype de o
o instanceof D;

o instanceof Object; // true, car :
C.prototype instanceof Object; // true

// Réassignation de `constructor.prototype` : vous devez
// rarement faire ça en pratique.
C.prototype = {};
const o2 = new C();

o2 instanceof C; // true

// false, car C.prototype n'existe plus dans
// la chaîne de prototype de o
o instanceof C;

D.prototype = new C(); // ajoute C à la liaison [[Prototype]] de D
const o3 = new D();
o3 instanceof D; // true
o3 instanceof C; // true, car C.prototype est maintenant dans la chaîne de prototype de o3
```

Notez que la valeur retournée par un test `instanceof` peut changer si `constructor.prototype` est réassigné après la création de l'objet (ce qui est généralement déconseillé). Elle peut également être modifiée en changeant le prototype de `object` à l'aide de {{JSxRef("Object.setPrototypeOf()")}}.

Les classes se comportent de la même manière, car elles possèdent également la propriété `prototype`.

```js
class A {}
class B extends A {}

const o1 = new A();
// true, car Object.getPrototypeOf(o1) === A.prototype
o1 instanceof A;
// false, car B.prototype n'existe pas dans la chaîne de prototype de o1
o1 instanceof B;

const o2 = new B();
// true, car Object.getPrototypeOf(Object.getPrototypeOf(o2)) === A.prototype
o2 instanceof A;
// true, car Object.getPrototypeOf(o2) === B.prototype
o2 instanceof B;
```

Pour les [fonctions liées](/fr/docs/Web/JavaScript/Reference/Global_Objects/Function/bind), `instanceof` recherche la propriété `prototype` sur la fonction cible, puisque les fonctions liées n'ont pas de `prototype`.

```js
class Base {}
const BaseLiee = Base.bind(null, 1, 2);
console.log(new Base() instanceof BaseLiee); // true
```

### `instanceof` et `Symbol.hasInstance`

Si `constructor` possède une méthode {{JSxRef("Symbol.hasInstance()")}}, cette méthode est appelée en priorité, avec `object` comme seul argument et `constructor` comme `this`.

```js
// Cette classe permet aux objets simples d'être déguisés en instances de
// cette classe, tant que l'objet possède un certain indicateur comme
// propriété.
class Forgeable {
  static isInstanceFlag = Symbol("isInstanceFlag");

  static [Symbol.hasInstance](obj) {
    return Forgeable.isInstanceFlag in obj;
  }
}

const obj = { [Forgeable.isInstanceFlag]: true };
console.log(obj instanceof Forgeable); // true
```

Comme toutes les fonctions héritent de `Function.prototype` par défaut, la plupart du temps, la méthode [`Function.prototype[Symbol.hasInstance]()`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Function/Symbol.hasInstance) définit le comportement de `instanceof` lorsque le côté droit est une fonction. Consultez la page {{JSxRef("Symbol.hasInstance")}} pour l'algorithme exact de `instanceof`.

### `instanceof` et les multiples contextes

Les environnements d'exécution JavaScript (fenêtres, cadres, etc.) sont chacun dans leur propre _contexte_. Cela signifie qu'ils ont des objets intégrés différents (objet global différent, constructeurs différents, etc.). Cela peut entraîner des résultats inattendus. Par exemple, `[] instanceof window.frames[0].Array` retourne `false`, car `Array.prototype !== window.frames[0].Array.prototype` et les tableaux dans le contexte actuel héritent du premier.

Cela peut ne pas sembler logique au premier abord, mais pour les scripts traitant de plusieurs cadres ou fenêtres, et passant des objets d'un contexte à un autre avec des fonctions, c'est un problème valide et important. Par exemple, vous pouvez vérifier en toute sécurité si un objet donné est en fait un tableau en utilisant {{JSxRef("Array.isArray()")}}, sans tenir compte du contexte dont il provient.

Par exemple, pour vérifier si un {{DOMxRef("Node")}} est un {{DOMxRef("SVGElement")}} dans un contexte différent, vous pouvez utiliser `myNode instanceof myNode.ownerDocument.defaultView.SVGElement`.

## Exemples

### Utiliser `instanceof` avec `String`

L'exemple suivant montre le comportement de `instanceof` avec les objets `String`.

```js
const litteralChaineDeCaracteres = "C'est un littéral de chaîne de caractères";
const objetChaineDeCaracteres = new String(
  "La chaîne de caractères créée avec le constructeur",
);

litteralChaineDeCaracteres instanceof String; // false, une chaîne de caractères primitive n'est pas un String
objetChaineDeCaracteres instanceof String; // true

litteralChaineDeCaracteres instanceof Object; // false, une chaîne de caractères primitive n'est pas un Object
objetChaineDeCaracteres instanceof Object; // true

objetChaineDeCaracteres instanceof Date; // false
```

### Utiliser `instanceof` avec `Map`

L'exemple suivant montre le comportement de `instanceof` avec les objets `Map`.

```js
const monTableauDeCorrespondance = new Map();

monTableauDeCorrespondance instanceof Map; // true
monTableauDeCorrespondance instanceof Object; // true
monTableauDeCorrespondance instanceof String; // false
```

### Objets créés avec `Object.create()`

L'exemple suivant montre le comportement de `instanceof` avec les objets créés en utilisant {{JSxRef("Object.create()")}}.

```js
function Forme() {}

function Rectangle() {
  Forme.call(this); // appelle le constructeur parent.
}

Rectangle.prototype = Object.create(Forme.prototype);

Rectangle.prototype.constructor = Rectangle;

const rect = new Rectangle();

rect instanceof Object; // true
rect instanceof Forme; // true
rect instanceof Rectangle; // true
rect instanceof String; // false

const litteralObjet = {};
const objetNul = Object.create(null);
objetNul.name = "Mon objet";

litteralObjet instanceof Object; // true, chaque littéral d'objet a Object.prototype comme prototype
({}) instanceof Object; // true, c'est le même cas que ci-dessus
objetNul instanceof Object; // false, le prototype est la fin de la chaîne de prototypes (null)
```

### Démontrer que `maVoiture` est de type `Voiture` et de type `Object`

Le code suivant crée un type d'objet `Voiture` et une instance de ce type d'objet, `maVoiture`. L'opérateur `instanceof` démontre que l'objet `maVoiture` est de type `Voiture` et de type `Object`.

```js
function Voiture(marque, modele, annee) {
  this.marque = marque;
  this.modele = modele;
  this.annee = annee;
}
const maVoiture = new Voiture("Honda", "Accord", 1998);
const a = maVoiture instanceof Voiture; // returns true
const b = maVoiture instanceof Object; // returns true
```

### N'est pas une `instanceof`

Pour tester si un objet n'est pas une instance (`instanceof`) d'un constructeur spécifique, vous pouvez faire&nbsp;:

```js
if (!(maVoiture instanceof Voiture)) {
  // Faire quelque chose, par exemple :
  // maVoiture = new Voiture(maVoiture)
}
```

Ceci est très différent de&nbsp;:

```js-nolint example-bad
if (!maVoiture instanceof Voiture) {
  // code inaccessible
}
```

C'est toujours `false`. (`!maVoiture` est évalué avant `instanceof`, donc vous essayez toujours de savoir si un booléen est une instance de `Voiture`).

### Surcharger le comportement de `instanceof`

Un piège courant de l'utilisation de `instanceof` est de croire que, si `x instanceof C`, alors `x` a été créé en utilisant `C` comme constructeur. Ce n'est pas vrai, car `x` peut être directement assigné avec `C.prototype` comme prototype. Dans ce cas, si votre code lit les [champs privés](/fr/docs/Web/JavaScript/Reference/Classes/Private_elements) de `C` à partir de `x`, cela échoue toujours&nbsp;:

```js
class C {
  #valeur = "toto";
  static obtenirValeur(x) {
    return x.#valeur;
  }
}

const x = { __proto__: C.prototype };

if (x instanceof C) {
  console.log(C.obtenirValeur(x)); // TypeError: Cannot read private member #valeur from an object whose class did not declare it
}
```

Pour éviter cela, vous pouvez surcharger le comportement de `instanceof` en ajoutant une méthode `Symbol.hasInstance` à `C`, afin qu'elle effectue une vérification de marque avec {{JSxRef("in")}}&nbsp;:

```js
class C {
  #valeur = "toto";

  static [Symbol.hasInstance](x) {
    return #valeur in x;
  }

  static obtenirValeur(x) {
    return x.#valeur;
  }
}

const x = { __proto__: C.prototype };

if (x instanceof C) {
  // Ne s'exécute pas, car x n'est pas un C
  console.log(C.obtenirValeur(x));
}
```

Notez que vous voulez limiter ce comportement à la classe actuelle&nbsp;; sinon, cela entraîne des faux positifs pour les sous-classes&nbsp;:

```js
class D extends C {}
console.log(new C() instanceof D); // true ; car D hérite de [Symbol.hasInstance] depuis C
```

Vous pouvez le faire en vérifiant que `this` est le constructeur actuel&nbsp;:

```js
class C {
  #value = "toto";

  static [Symbol.hasInstance](x) {
    return this === C && #value in x;
  }
}

class D extends C {}
console.log(new C() instanceof D); // false
console.log(new C() instanceof C); // true
console.log({ __proto__: C.prototype } instanceof C); // false
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- L'opérateur {{JSxRef("typeof")}}
- La propriété statique {{JSxRef("Symbol.hasInstance")}}
- La méthode {{JSxRef("Object.prototype.isPrototypeOf()")}}
