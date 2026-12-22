---
title: super
slug: Web/JavaScript/Reference/Operators/super
l10n:
  sourceCommit: 20093e6d064fe1a7efd57e70b99b4af9bb5fa970
---

Le mot-clé **`super`** est utilisé afin d'accéder aux propriétés d'un littéral objet ou du [[Prototype]] d'une classe, ou d'invoquer le constructeur d'une superclasse.

Les expressions `super.prop` et `super[expr]` sont valides dans n'importe quelle [définition de méthode](/fr/docs/Web/JavaScript/Reference/Functions/Method_definitions) au sein des [classes](/fr/docs/Web/JavaScript/Reference/Classes) et des [littéraux objet](/fr/docs/Web/JavaScript/Reference/Operators/Object_initializer). L'expression `super(...args)` est valide dans les constructeurs de classe.

{{InteractiveExample("Démonstration JavaScript&nbsp;: l'expression super", "taller")}}

```js interactive-example
class Toto {
  constructor(name) {
    this.name = name;
  }

  getNameSeparator() {
    return "-";
  }
}

class TotoTruc extends Toto {
  constructor(name, index) {
    super(name);
    this.index = index;
  }

  // N'est pas appelé
  getNameSeparator() {
    return "/";
  }

  getFullName() {
    return this.name + super.getNameSeparator() + this.index;
  }
}

const firstTotoTruc = new TotoTruc("toto", 1);

console.log(firstTotoTruc.name);
// Résultat attendu : "toto"

console.log(firstTotoTruc.getFullName());
// Résultat attendu : "toto-1"
```

## Syntaxe

```js-nolint
super()
super(arg1)
super(arg1, arg2)
super(arg1, arg2, /* …, */ argN)

super.propertyOnParent
super[expression]
```

### Paramètres

- `arg1`, `arg2`, …, `argN`
  - : Chaque argument du constructeur de la superclasse peut être un [argument de décomposition](/fr/docs/Web/JavaScript/Reference/Operators/Spread_syntax) ou une expression avec [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 2 (affectation) ou plus.
- `propertyOnParent`
  - : Le [nom d'identifiant](/fr/docs/Web/JavaScript/Reference/Lexical_grammar#identifiants) de la propriété à accéder.
- `expression`
  - : Une expression avec [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) quelconque. Sa valeur est convertie en clé de propriété (une [chaîne de caractères](/fr/docs/Web/JavaScript/Reference/Global_Objects/String#conversion_en_chaîne_de_caractères) ou un symbole).

### Valeur de retour

Un appel à `super()` retourne l'objet qui devient `this` dans le constructeur dérivé.

Les formes d'accès aux propriétés produisent une référence à la propriété définie dans la chaîne de prototypes, avec le `this` actuel comme récepteur.

## Description

Le mot-clé `super` peut être utilisé de deux manières&nbsp;: comme un «&nbsp;appel de fonction&nbsp;» (`super(...args)`), ou comme une «&nbsp;recherche de propriété&nbsp;» (`super.prop` et `super[expr]`).

> [!NOTE]
> `super` est un mot-clé et ces constructions syntaxiques sont spéciales. `super` n'est pas une variable qui pointe vers l'objet prototype. Tenter de lire `super` lui-même provoque une {{JSxRef("SyntaxError")}}.
>
> ```js-nolint example-bad
> const enfant = {
>   monParent() {
>     console.log(super); // SyntaxError: 'super' keyword unexpected here
>   },
> };
> ```

Dans le corps du [constructeur](/fr/docs/Web/JavaScript/Reference/Classes/constructor) d'une classe dérivée (avec `extends`), le mot-clé `super` peut apparaître comme un «&nbsp;appel de fonction&nbsp;» (`super(...args)`), qui doit être appelé avant que le mot-clé `this` soit utilisé, et avant que le constructeur ne retourne. Il appelle le constructeur de la classe parente et lie les champs publics de la classe parente, après quoi le constructeur de la classe dérivée peut accéder et modifier davantage `this`.

La forme de «&nbsp;recherche de propriété&nbsp;» peut être utilisée pour accéder aux méthodes et propriétés du [[Prototype]] d'un littéral d'objet ou d'une classe. Dans le corps d'une classe, la référence de `super` peut être soit le constructeur de la superclasse lui-même, soit le `prototype` du constructeur, selon que le contexte d'exécution est la création d'une instance ou l'initialisation de la classe. Voir la section Exemples pour plus de détails.

Notez que la référence de `super` est déterminée par la classe ou le littéral d'objet dans lequel `super` a été déclaré, et non par l'objet sur lequel la méthode est appelée. Par conséquent, détacher ou rattacher une méthode ne change pas la référence de `super` à l'intérieur (bien que cela change la référence de {{JSxRef("this")}}). Vous pouvez considérer `super` comme une variable dans la portée de la classe ou du littéral d'objet, sur laquelle les méthodes créent une fermeture. (Mais attention, ce n'est pas réellement une variable, comme expliqué ci-dessus.)

Lors de la définition de propriétés avec `super`, la propriété est définie sur `this` à la place.

## Exemples

### Utiliser `super` dans les classes

Ce morceau de code est tiré de [l'exemple de classes <sup>(angl.)</sup>](https://github.com/GoogleChrome/samples/blob/gh-pages/classes-es6/index.html) ([démonstration en direct <sup>(angl.)</sup>](https://googlechrome.github.io/samples/classes-es6/index.html)). Ici, `super()` est appelé pour éviter de dupliquer les parties du constructeur qui sont communes entre `Rectangle` et `Carre`.

```js
class Rectangle {
  constructor(hauteur, largeur) {
    this.nom = "Rectangle";
    this.hauteur = hauteur;
    this.largeur = largeur;
  }
  direNom() {
    console.log(`Salut, je suis un ${this.nom}.`);
  }
  get aire() {
    return this.hauteur * this.largeur;
  }
  set aire(valeur) {
    this._aire = valeur;
  }
}

class Carre extends Rectangle {
  constructor(longueur) {
    // Ici, il appelle le constructeur de la classe parente avec les longueurs
    // fournies pour la largeur et la hauteur du Rectangle
    super(longueur, longueur);

    // Note : Dans les classes dérivées, super() doit être appelé avant d'utiliser 'this'.
    // Le déplacer en haut lève une ReferenceError.
    this.nom = "Carre";
  }
}
```

### Appeler `super` dans les méthodes statiques

Vous pouvez également appeler `super` dans les méthodes [statiques](/fr/docs/Web/JavaScript/Reference/Classes/static).

```js
class Rectangle {
  static journaliseNbCote() {
    return "J'ai 4 côtés";
  }
}

class Carre extends Rectangle {
  static logDescription() {
    return `${super.journaliseNbCote()} qui sont tous égaux`;
  }
}
Carre.logDescription(); // 'J'ai 4 côtés qui sont tous égaux'
```

### Utiliser `super` dans la déclaration des champs de classe

`super` peut également être utilisé lors de l'initialisation des champs de classe. La référence de `super` dépend du fait que le champ actuel soit un champ d'instance ou un champ statique.

```js
class Base {
  static champStatiqueBase = 90;
  methodeBase() {
    return 10;
  }
}

class Etendu extends Base {
  champEtendu = super.methodeBase(); // 10
  static extendedStaticField = super.champStatiqueBase; // 90
}
```

Notez que les champs d'instance sont définis sur l'instance plutôt que sur le `prototype` du constructeur, donc vous ne pouvez pas utiliser `super` pour accéder au champ d'instance d'une superclasse.

```js example-bad
class Base {
  champBase = 10;
}

class Etendu extends Base {
  champEtendu = super.champBase; // undefined
}
```

Ici, `champEtendu` est `undefined` au lieu de 10, car `champBase` est défini comme une propriété propre de l'instance `Base`, au lieu de `Base.prototype`. `super`, dans ce contexte, ne recherche les propriétés que sur `Base.prototype`, car c'est le [[Prototype]] de `Etendu.prototype`.

### Supprimer les propriétés de `super` lève une erreur

Vous ne pouvez pas utiliser [l'opérateur `delete`](/fr/docs/Web/JavaScript/Reference/Operators/delete) et `super.prop` ou `super[expr]` pour supprimer une propriété d'une superclasse — cela lève une {{JSxRef("ReferenceError")}}.

```js
class Base {
  toto() {}
}
class Derive extends Base {
  supprimer() {
    delete super.toto; // c'est mauvais
  }
}

new Derive().supprimer(); // ReferenceError: invalid delete involving 'super'.
```

### Utiliser `super.prop` dans les littéraux d'objet

`super` peut également être utilisé dans la notation [littéral d'objet](/fr/docs/Web/JavaScript/Reference/Operators/Object_initializer). Dans cet exemple, deux objets définissent une méthode. Dans le second objet, `super` appelle la méthode du premier objet. Cela fonctionne grâce à {{JSxRef("Object.setPrototypeOf()")}} avec lequel nous pouvons définir le prototype de `obj2` sur `obj1`, afin que `super` puisse trouver `methode1` sur `obj1`.

```js
const obj1 = {
  methode1() {
    console.log("méthode 1");
  },
};

const obj2 = {
  methode2() {
    super.methode1();
  },
};

Object.setPrototypeOf(obj2, obj1);
obj2.methode2(); // Journalise "méthode 1"
```

### Méthodes qui lisent `super.prop` ne se comportant pas différemment lorsqu'elles sont liées à d'autres objets

Accéder à `super.x` se comporte comme `Reflect.get(Object.getPrototypeOf(objectLiteral), "x", this)`, ce qui signifie que la propriété est toujours recherchée sur le prototype de la déclaration de l'objet littéral/de la classe, et que le détachement et le rattachement d'une méthode ne change pas la référence de `super`.

```js
class Base {
  obtenirXBase() {
    return 1;
  }
}
class Etendu extends Base {
  obtenirX() {
    return super.obtenirXBase();
  }
}

const e = new Etendu();
console.log(e.obtenirX()); // 1
const { obtenirX } = e;
console.log(obtenirX()); // 1
```

La même chose se produit dans les littéraux d'objet.

```js
const parent1 = { prop: 1 };
const parent2 = { prop: 2 };

const enfant = {
  monParent() {
    console.log(super.prop);
  },
};

Object.setPrototypeOf(enfant, parent1);
enfant.monParent(); // Journalise "1"

const monParent = enfant.monParent;
monParent(); // Journalise toujours "1"

const unAutreEnfant = { __proto__: parent2, monParent };
unAutreEnfant.monParent(); // Journalise toujours "1"
```

Seule la réinitialisation de toute la chaîne d'héritage change la référence de `super`.

```js
class Base {
  obtenirXBase() {
    return 1;
  }
  static obtenirXBaseStatique() {
    return 3;
  }
}
class AutreBase {
  obtenirXBase() {
    return 2;
  }
  static obtenirXBaseStatique() {
    return 4;
  }
}
class Etendu extends Base {
  obtenirX() {
    return super.obtenirXBase();
  }
  static obtenirXStatique() {
    return super.obtenirXBaseStatique();
  }
}

const e = new Etendu();
// Réinitialise l'héritage des instances
Object.setPrototypeOf(Etendu.prototype, AutreBase.prototype);
console.log(e.obtenirX()); // Journalise "2" au lieu de "1", car la chaîne de prototypes a changé
console.log(Etendu.obtenirXStatique()); // Journalise toujours "3", car nous n'avons pas encore modifié la partie statique
// Réinitialiser l'héritage statique
Object.setPrototypeOf(Etendu, AutreBase);
console.log(Etendu.obtenirXStatique()); // Maintenant journalise "4"
```

### Appeler des méthodes depuis `super`

Lors de l'appel de `super.prop` en tant que fonction, la valeur de `this` à l'intérieur de la fonction `prop` est le `this` actuel, et non l'objet vers lequel `super` pointe. Par exemple, l'appel `super.obtenirNom()` journalise `"Etendu"`, bien que le code semble équivalent à `Base.obtenirNom()`.

```js
class Base {
  static obtenirNom() {
    console.log(this.nom);
  }
}

class Etendu extends Base {
  static obtenirNom() {
    super.obtenirNom();
  }
}

Etendu.obtenirNom(); // Journalise "Etendu"
```

Ceci est particulièrement important lors de l'interaction avec les [éléments privés statiques](/fr/docs/Web/JavaScript/Reference/Classes/Private_elements#champs_statiques_privés).

### Définir `super.prop` définit la propriété sur `this` à la place

Définir des propriétés de `super`, comme `super.x = 1`, se comporte comme `Reflect.set(Object.getPrototypeOf(objectLiteral), "x", 1, this)`. C'est l'un des cas où comprendre `super` simplement comme «&nbsp;référence de l'objet prototype&nbsp;» est insuffisant, car il définit en réalité la propriété sur `this` à la place.

```js
class A {}
class B extends A {
  definirX() {
    super.x = 1;
  }
}

const b = new B();
b.definirX();
console.log(b); // B { x: 1 }
console.log(Object.hasOwn(b, "x")); // true
```

`super.x = 1` va chercher le descripteur de propriété de `x` sur `A.prototype` (et invoque les mutateurs définis là-bas), mais la valeur de `this` est définie sur `this`, qui est `b` dans ce contexte. Vous pouvez lire [`Reflect.set`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Reflect/set) pour plus de détails sur le cas où `target` et `receiver` diffèrent.

Cela signifie que, bien que les méthodes qui _lisent_ `super.prop` ne soient généralement pas sensibles aux changements dans le contexte de `this`, celles qui _écrivent_ `super.prop` le sont.

```js example-bad
/* Réutilisation des mêmes déclarations que ci-dessus */

const b2 = new B();
b2.definirX.call(null); // TypeError: Cannot assign to read only property 'x' of object 'null'
```

Cependant, `super.x = 1` consulte toujours le descripteur de propriété de l'objet prototype, ce qui signifie que vous ne pouvez pas réécrire les propriétés non modifiables, et que les accesseurs sont invoqués.

```js
class X {}

// Crée une propriété qui n'est pas modifiable
Object.defineProperty(X.prototype, "prop", {
  configurable: true,
  writable: false,
  value: 1,
});

class Y extends X {
  constructor() {
    super();
  }
  toto() {
    super.prop = 2; // Ne peut pas réécrire la valeur.
  }
}

const y = new Y();
y.toto(); // TypeError: "prop" is read-only
console.log(y.prop); // 1
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [Les classes](/fr/docs/Web/JavaScript/Reference/Classes)
