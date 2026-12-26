---
title: new
slug: Web/JavaScript/Reference/Operators/new
l10n:
  sourceCommit: 20093e6d064fe1a7efd57e70b99b4af9bb5fa970
---

L'opérateur **`new`** permet aux développeur·euse·s de créer une instance d'un type d'objet défini par l'utilisateur·ice ou de l'un des types d'objet intégrés qui possède une fonction constructeur.

{{InteractiveExample("Démonstration JavaScript&nbsp;: l'opérateur new")}}

```js interactive-example
function Car(make, model, year) {
  this.make = make;
  this.model = model;
  this.year = year;
}

const car1 = new Car("Eagle", "Talon TSi", 1993);

console.log(car1.make);
// Résultat attendu : "Eagle"
```

## Syntaxe

```js-nolint
new constructor
new constructor()
new constructor(arg1)
new constructor(arg1, arg2)
new constructor(arg1, arg2, /* …, */ argN)
```

### Paramètres

- `constructor`
  - : Une expression avec [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 17 (accès et appel) ou plus. Lorsque la liste d'arguments est omise, la précédence 16 (`new` sans arguments) est également autorisée. Le résultat doit être un constructeur. Habituellement un identifiant, un [accesseur de propriété](/fr/docs/Web/JavaScript/Reference/Operators/Property_accessors), ou une expression littérale de fonction/classe (le modèle {{Glossary("IIFE")}}). Le [chaînage optionnel](/fr/docs/Web/JavaScript/Reference/Operators/Optional_chaining) et les appels de fonction ne sont pas autorisés&nbsp;: `new x?.y()` est une erreur de syntaxe tandis que `new x()()` est interprété comme `(new x())()`&nbsp;; vous pouvez les mettre explicitement entre parenthèses comme `new (x?.y)()` et `new (x())()` pour contourner le problème.
- `arg1`, `arg2`, …, `argN`
  - : Chaque argument peut être un [argument de décomposition](/fr/docs/Web/JavaScript/Reference/Operators/Spread_syntax) ou une expression avec [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 2 (affectation) ou plus. `new Toto` est équivalent à `new Toto()`, c'est-à-dire que si aucune liste d'arguments n'est définie, `Toto` est appelé sans arguments.

### Valeur de retour

L'objet retourné par `constructor`, ou l'instance nouvellement construite si `constructor` ne retourne pas d'objet.

## Description

Lorsqu'une fonction est appelée avec le mot-clé **`new`**, la fonction est utilisée comme constructeur. `new` effectue les opérations suivantes&nbsp;:

1. Crée un objet JavaScript vierge et simple. Pour plus de commodité, appelons-le `nouvelleInstance`.
2. Pointe le [[Prototype]] de `nouvelleInstance` vers la propriété `prototype` de la fonction constructeur, si le `prototype` est un {{JSxRef("Object")}}. Sinon, `nouvelleInstance` reste un objet simple avec `Object.prototype` comme [[Prototype]].

   > [!NOTE]
   > Les propriétés/objets ajoutés à la propriété `prototype` de la fonction constructeur sont donc accessibles à toutes les instances créées à partir de la fonction constructeur.

3. Exécute la fonction constructeur avec les arguments donnés, en liant `nouvelleInstance` comme contexte {{JSxRef("this")}} (c'est-à-dire que toutes les références à `this` dans la fonction constructeur font maintenant référence à `nouvelleInstance`).
4. Si la fonction constructeur retourne une valeur [qui n'est pas primitive](/fr/docs/Web/JavaScript/Guide/Data_structures#les_valeurs_primitives), cette valeur de retour devient le résultat de toute l'expression `new`. Sinon, si la fonction constructeur ne retourne rien ou retourne une primitive, `nouvelleInstance` est retournée à la place. (Normalement, les constructeurs ne retournent pas de valeur, mais ils peuvent choisir de le faire pour remplacer le processus normal de création d'objet.)

Les [classes](/fr/docs/Web/JavaScript/Reference/Classes) ne peuvent être instanciées qu'avec l'opérateur `new` — tenter d'appeler une classe sans `new` lève une `TypeError`.

Créer un objet avec une fonction constructeur définie par l'utilisateur·ice nécessite deux étapes&nbsp;:

1. Définir le type d'objet en écrivant une fonction qui définit son nom et ses propriétés.
   Par exemple, une fonction constructeur pour créer un objet `Toto` peut ressembler à ceci&nbsp;:

   ```js
   function Toto(truc1, truc2) {
     this.truc1 = truc1;
     this.truc2 = truc2;
   }
   ```

2. Créer une instance de l'objet avec `new`.

   ```js
   const monToto = new Toto("Truc 1", "Truc 2");
   ```

> [!NOTE]
> Un objet peut avoir une propriété qui est elle-même un autre objet. Voir les exemples ci-dessous.

Vous pouvez toujours ajouter une propriété à une instance d'objet précédemment définie. Par exemple, l'instruction `voiture1.couleur = "black"` ajoute une propriété `couleur` à `voiture1` et lui assigne la valeur `"black"`.

Cependant, cela n'affecte aucun autre objet. Pour ajouter la nouvelle propriété à tous les objets du même type, vous devez ajouter la propriété à la propriété `prototype` du constructeur. Cela définit une propriété qui est partagée par tous les objets créés avec cette fonction, plutôt que par une seule instance du type d'objet. Le code suivant ajoute une propriété `couleur` avec la valeur `"couleur d'origine"` à tous les objets de type `Car`, puis écrase cette valeur avec la chaîne de caractères `"noir"` uniquement dans l'objet instance `voiture1`. Pour plus d'informations, voir [prototype](/fr/docs/Learn_web_development/Extensions/Advanced_JavaScript_objects/Object_prototypes).

```js
function Voiture() {}
const voiture1 = new Voiture();
const voiture2 = new Voiture();

console.log(voiture1.couleur); // undefined

Voiture.prototype.couleur = "couleur d'origine";
console.log(voiture1.couleur); // 'couleur d'origine'

voiture1.couleur = "noir";
console.log(voiture1.couleur); // 'noir'

console.log(Object.getPrototypeOf(voiture1).couleur); // 'couleur d'origine'
console.log(Object.getPrototypeOf(voiture2).couleur); // 'couleur d'origine'
console.log(voiture1.couleur); // 'noir'
console.log(voiture2.couleur); // 'couleur d'origine'
```

> [!NOTE]
> Puisque la fonction constructeur peut être invoquée comme n'importe quelle fonction régulière (c'est-à-dire sans l'opérateur `new`), dans ce cas un nouvel objet n'est pas créé et la valeur de `this` est également différente.

Une fonction peut savoir si elle est invoquée avec `new` en vérifiant {{JSxRef("Operators/new.target", "new.target")}}. `new.target` n'est `undefined` que lorsque la fonction est invoquée sans `new`. Par exemple, vous pouvez avoir une fonction qui se comporte différemment lorsqu'elle est appelée par rapport à lorsqu'elle est construite&nbsp;:

```js
function Voiture(couleur) {
  if (!new.target) {
    // Appelée comme fonction.
    return `Voiture ${couleur}`;
  }
  // Appelée avec new.
  this.couleur = couleur;
}

const a = Voiture("rouge"); // a est "Voiture rouge"
const b = new Voiture("rouge"); // b est `Voiture { couleur: "rouge" }`
```

Avant ES6, qui a introduit les [classes](/fr/docs/Web/JavaScript/Reference/Classes), la plupart des objets intégrés de JavaScript sont à la fois appelables et constructibles, bien que beaucoup d'entre eux présentent des comportements différents. Pour n'en citer que quelques-uns&nbsp;:

- {{JSxRef("Array/Array", "Array()")}}, {{JSxRef("Error/Error", "Error()")}} et {{JSxRef("Function/Function", "Function()")}} se comportent de la même manière lorsqu'ils sont appelés comme fonction ou comme constructeur.
- {{JSxRef("Boolean/Boolean", "Boolean()")}}, {{JSxRef("Number/Number", "Number()")}} et {{JSxRef("String/String", "String()")}} convertissent leur argument en le type primitif respectif lorsqu'ils sont appelés, et retournent des objets wrapper lorsqu'ils sont construits.
- {{JSxRef("Date/Date", "Date()")}} retourne une chaîne de caractères représentant la date actuelle lorsqu'elle est appelée, équivalente à `new Date().toString()`.

Après ES6, le langage est plus strict quant à ce qui est constructeur et ce qui est fonction. Par exemple&nbsp;:

- {{JSxRef("Symbol/Symbol", "Symbol()")}} et {{JSxRef("BigInt/BigInt", "BigInt()")}} ne peuvent être appelés qu'absence de `new`. Tenter de les construire lève une `TypeError`.
- {{JSxRef("Proxy/Proxy", "Proxy")}} et {{JSxRef("Map/Map", "Map")}} ne peuvent être construits qu'avec `new`. Tenter de les appeler lève une `TypeError`.

## Exemples

### Type d'objet et instance d'objet

Supposons que vous voulez créer un type d'objet pour les voitures. Vous voulez que ce type d'objet s'appelle `Voiture`, et qu'il ait des propriétés pour la marque, le modèle et l'année.
Pour ce faire, vous écrivez la fonction suivante&nbsp;:

```js
function Voiture(marque, modele, annee) {
  this.marque = marque;
  this.modele = modele;
  this.annee = annee;
}
```

À présent, vous pouvez créer un objet appelé `maVoiture` de la manière suivante&nbsp;:

```js
const maVoiture = new Voiture("Volkswagen", "Golf TDi", 1997);
```

Cette instruction crée l'objet `maVoiture` et assigne les valeurs définies à ses propriétés. La valeur de `maVoiture.marque` est alors la chaîne de caractères «&nbsp;Volkswagen&nbsp;», celle de `maVoiture.annee` est l'entier 1997, et ainsi de suite.

Vous pouvez créer un nombre illimité d'objets `Voiture` en appelant `new`. Par exemple&nbsp;:

```js
const voitureDeKen = new Voiture("Nissan", "300ZX", 1992);
```

### Propriété d'objet qui est elle-même un autre objet

Supposons que vous ayez défini un objet appelé `Personne` de la manière suivante&nbsp;:

```js
function Personne(nom, age, sexe) {
  this.nom = nom;
  this.age = age;
  this.sexe = sexe;
}
```

Et que vous avez ensuite instancié deux nouveaux objets `Personne` de la manière suivante&nbsp;:

```js
const rand = new Personne("Rand McNally", 33, "M");
const ken = new Personne("Ken Jones", 39, "M");
```

Vous pouvez alors réécrire la définition de `Voiture` pour contenir une propriété `proprietaire` qui reçoit un objet `Personne`, comme ceci&nbsp;:

```js
function Voiture(marque, modele, annee, proprietaire) {
  this.marque = marque;
  this.modele = modele;
  this.annee = annee;
  this.proprietaire = proprietaire;
}
```

Pour instancier les nouveaux objets, vous utilisez ensuite&nbsp;:

```js
const voiture1 = new Voiture("Volkswagen", "Golf TDi", 1997, rand);
const voiture2 = new Voiture("Nissan", "300ZX", 1992, ken);
```

Plutôt que de passer une chaîne de caractères littérale ou une valeur entière lors de la création des nouveaux objets, les instructions ci-dessus utilisent les objets `rand` et `ken` comme paramètres pour les propriétaires. Pour connaître le nom du propriétaire de `voiture2`, on peut alors accéder à la propriété suivante&nbsp;:

```js
voiture2.proprietaire.nom;
```

### Utiliser `new` avec les classes

```js
class Personne {
  constructor(nom) {
    this.nom = nom;
  }
  saluer() {
    console.log(`Bonjour, je m'appelle ${this.nom}`);
  }
}

const p = new Personne("Caroline");
p.saluer(); // Bonjour, je m'appelle Caroline
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- L'objet natif {{JSxRef("Function")}}
- La méthode statique {{JSxRef("Reflect.construct()")}}
- L'objet natif {{JSxRef("Object")}}
