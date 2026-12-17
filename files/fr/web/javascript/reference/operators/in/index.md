---
title: in
slug: Web/JavaScript/Reference/Operators/in
l10n:
  sourceCommit: 20093e6d064fe1a7efd57e70b99b4af9bb5fa970
---

L'opérateur **`in`** retourne `true` si la propriété définie se trouve dans l'objet défini ou dans sa chaîne de prototypes.

L'opérateur `in` ne peut pas être utilisé pour rechercher des valeurs dans d'autres collections. Pour tester si une certaine valeur existe dans un tableau, utilisez {{JSxRef("Array.prototype.includes()")}}. Pour les ensembles, utilisez {{JSxRef("Set.prototype.has()")}}.

{{InteractiveExample("Démonstration JavaScript&nbsp;: l'opérateur in")}}

```js interactive-example
const car = { make: "Honda", model: "Accord", year: 1998 };

console.log("make" in car);
// Résultat attendu : true

delete car.make;
if ("make" in car === false) {
  car.make = "Suzuki";
}

console.log(car.make);
// Résultat attendu : "Suzuki"
```

## Syntaxe

```js-nolint
prop in object
#prop in object
```

### Paramètres

- `prop`
  - : Une expression avec une [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 9 (opérateurs relationnels) ou plus. Sa valeur est convertie en clé de propriété (une [chaîne de caractères](/fr/docs/Web/JavaScript/Reference/Global_Objects/String#conversion_en_chaîne_de_caractères) ou un symbole).
- `#prop`
  - : Un [identifiant d'élément privé](/fr/docs/Web/JavaScript/Reference/Classes/Private_elements) déclaré dans une classe englobante.
- `object`
  - : Une expression avec une [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 10 (opérateurs de décalage de bits) ou plus qui évalue l'objet à vérifier.

### Valeur de retour

Un booléen indiquant si `object` possède la propriété définie, soit directement, soit par sa chaîne de prototypes. La forme `#prop in object` vérifie si `object` possède lui-même l'élément privé défini.

### Exceptions

- {{JSxRef("TypeError")}}
  - : Levée si `object` n'est pas un objet (c'est-à-dire un type primitif).

## Description

L'opérateur `in` teste si une propriété de type chaîne de caractères ou symbole est présente dans un objet ou sa chaîne de prototypes. Si vous voulez vérifier uniquement les propriétés _non héritées_, utilisez plutôt {{JSxRef("Object.hasOwn()")}}.

Une propriété peut être présente dans un objet mais avoir la valeur `undefined`. Par conséquent, `"x" in obj` n'est pas équivalent à `obj.x !== undefined`. Pour que `in` retourne `false` après l'ajout d'une propriété, utilisez l'opérateur {{JSxRef("delete")}} au lieu de définir la valeur de cette propriété à `undefined`.

Vous pouvez également utiliser l'opérateur `in` pour vérifier si un [champ ou une méthode privée de classe](/fr/docs/Web/JavaScript/Reference/Classes/Private_elements) particulier a été défini dans un objet. L'opérateur retourne `true` si la propriété est définie, et `false` sinon. C'est connu sous le nom de _vérification de marque_, car il retourne `true` si et seulement si l'objet a été créé avec ce constructeur de classe, après quoi vous pouvez accéder en toute sécurité à d'autres éléments privés.

Ceci est une syntaxe spéciale — le côté gauche de l'opérateur `in` est un identifiant de propriété au lieu d'une expression, mais non entre guillemets (car sinon il s'agit d'une propriété de chaîne de caractères, et non d'un élément privé).

Comme l'accès aux éléments privés sur des objets non liés à la classe actuelle déclenche une {{JSxRef("TypeError")}} au lieu de retourner `undefined`, cette syntaxe permet de raccourcir&nbsp;:

```js
class C {
  #x;
  static estC(obj) {
    try {
      obj.#x;
      return true;
    } catch {
      return false;
    }
  }
}
```

Vers&nbsp;:

```js
class C {
  #x;
  static estC(obj) {
    return #x in obj;
  }
}
```

Cela évite également généralement la nécessité de gérer les erreurs simplement pour accéder à un élément privé qui peut ne pas exister.

Cependant, l'opérateur `in` exige toujours que l'élément privé soit déclaré au préalable dans la classe englobante — sinon, il déclenche une {{JSxRef("SyntaxError")}} («&nbsp;<i lang="en">Private field '#x' must be declared in an enclosing class</i>&nbsp;»), la même erreur que lorsque vous essayez d'accéder à un élément privé non déclaré.

```js-nolint example-bad
class C {
  toto() {
    #x in this;
  }
}

new C().toto(); // SyntaxError: Private field '#x' must be declared in an enclosing class
```

## Exemples

### Utilisation simple

Les exemples suivants montrent quelques utilisations de l'opérateur `in`.

```js
// Tableaux
const arbres = ["séquoia", "laurier", "cèdre", "chêne", "érable"];
0 in arbres; // retourne true
3 in arbres; // retourne true
6 in arbres; // retourne false
"bay" in arbres; // retourne false (vous devez définir le numéro d'index, pas la valeur à cet index)
"length" in arbres; // retourne true (length est une propriété de Array)
Symbol.iterator in arbres; // retourne true

// Objets prédéfinis
"PI" in Math; // retourne true

// Custom objects
const maVoiture = { marque: "Honda", modele: "Accord", annee: 1998 };
"marque" in maVoiture; // retourne true
"modele" in maVoiture; // retourne true
```

Vous devez définir un objet du côté droit de l'opérateur `in`. Par exemple, vous pouvez définir une chaîne de caractères créée avec le constructeur `String`, mais vous ne pouvez pas définir un littéral de chaîne de caractères.

```js
const couleur1 = new String("green");
"length" in couleur1; // retourne true

const couleur2 = "coral";
// génère une erreur (couleur2 n'est pas un objet String)
"length" in couleur2;
```

### Utiliser l'opérateur `in` avec des propriétés supprimées ou indéfinies

Si vous supprimez une propriété avec l'opérateur {{JSxRef("delete")}}, l'opérateur `in` retourne `false` pour cette propriété.

```js
const maVoiture = { marque: "Honda", modele: "Accord", annee: 1998 };
delete maVoiture.marque;
"marque" in maVoiture; // retourne false

const arbres = ["séquoia", "laurier", "cèdre", "chêne", "érable"];
delete arbres[3];
3 in arbres; // retourne false
```

Si vous définissez une propriété sur {{JSxRef("undefined")}} mais que vous ne la supprimez pas, l'opérateur `in` retourne true pour cette propriété.

```js
const maVoiture = { marque: "Honda", modele: "Accord", annee: 1998 };
maVoiture.marque = undefined;
"marque" in maVoiture; // retourne true
```

```js
const arbres = ["séquoia", "laurier", "cèdre", "chêne", "érable"];
arbres[3] = undefined;
3 in arbres; // retourne true
```

L'opérateur `in` retourne `false` pour les [emplacements de tableau creux](/fr/docs/Web/JavaScript/Guide/Indexed_collections#tableaux_creux), même si y accéder directement retourne `undefined`.

```js
const vides = new Array(3);
vides[2]; // retourne undefined
2 in vides; // retourne false
```

Pour éviter cela, assurez-vous qu'un nouveau tableau est toujours rempli avec des valeurs non vides ou n'écrivez pas sur des indices au-delà de la fin du tableau.

```js
const vides = new Array(3).fill(undefined);
2 in vides; // retourne true
```

### Propriétés héritées

L'opérateur `in` retourne `true` pour les propriétés dans la chaîne de prototypes. Cela peut être indésirable si vous utilisez des objets pour stocker des paires clé-valeur arbitraires.

```js example-bad
const ages = { alice: 18, bob: 27 };

function aUnePersonne(nom) {
  return nom in ages;
}

aUnePersonne("hasOwnProperty"); // true
```

Vous pouvez utiliser {{JSxRef("Object.hasOwn()")}} pour vérifier si l'objet possède la clé.

```js
const ages = { alice: 18, bob: 27 };

function aUnePersonne(nom) {
  return Object.hasOwn(ages, nom);
}

aUnePersonne("hasOwnProperty"); // false
```

D'une autre manière, vous devez envisager d'utiliser un [objet à prototype nul](/fr/docs/Web/JavaScript/Reference/Global_Objects/Object#objets_avec_prototype_null) ou un tableau de correspondance ({{JSxRef("Map")}}) pour stocker `ages`, afin d'éviter d'autres bogues.

```js example-good
const ages = new Map([
  ["alice", 18],
  ["bob", 27],
]);

function aUnePersonne(nom) {
  return ages.has(nom);
}

aUnePersonne("hasOwnProperty"); // false
```

### Utiliser l'opérateur `in` pour implémenter des vérifications de marque

Le fragment de code ci-dessous démontre une fonction statique qui indique si un objet a été créé avec le constructeur `Personne` et peut donc exécuter d'autres méthodes en toute sécurité.

```js
class Personne {
  #age;
  constructor(age) {
    this.#age = age;
  }
  static estUnePersonne(o) {
    return #age in o;
  }
  differenceAge(autre) {
    return this.#age - autre.#age;
  }
}

const p1 = new Personne(20);
const p2 = new Personne(30);
console.log(p1.differenceAge(p2)); // -10
console.log(Personne.estUnePersonne(p1)); // true

if (Personne.estUnePersonne(p1) && Personne.estUnePersonne(p2)) {
  console.log(p1.differenceAge(p2)); // -10
}
```

Cela permet d'éviter le cas suivant&nbsp;:

```js
const p2 = {};

p1.differenceAge(p2); // TypeError: Cannot read private member #age from an object whose class did not declare it
```

Sans l'opérateur `in`, vous devez utiliser un bloc `try...catch` pour vérifier si l'objet possède l'élément privé.

Vous pouvez également implémenter cela en tant que méthode [`[Symbol.hasInstance]()`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Symbol/hasInstance) de la classe, afin de pouvoir utiliser l'opérateur {{JSxRef("instanceof")}} pour effectuer la même vérification (qui, par défaut, ne vérifie que l'existence de `Person.prototype` dans la chaîne de prototypes de l'objet).

```js
class Personne {
  #age;
  constructor(age) {
    this.#age = age;
  }
  static [Symbol.hasInstance](o) {
    // Teste `this` pour éviter les faux positifs lors de
    // l'appel de `instanceof SubclassOfPerson`
    return this === Personne && #age in o;
  }
  differenceAge(autre) {
    return this.#age - autre.#age;
  }
}

const p1 = new Personne(20);
const p2 = new Personne(30);

if (p1 instanceof Personne && p2 instanceof Personne) {
  console.log(p1.differenceAge(p2)); // -10
}
```

Pour plus d'exemples, voir [Éléments privés](/fr/docs/Web/JavaScript/Reference/Classes/Private_elements) et le [guide des classes](/fr/docs/Web/JavaScript/Guide/Using_classes#champs_privés).

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- L'instruction {{JSxRef("Statements/for...in", "for...in")}}
- L'opérateur {{JSxRef("delete")}}
- La méthode statique {{JSxRef("Object.hasOwn()")}}
- La méthode statique {{JSxRef("Reflect.has()")}}
- [Caractère énumérable des propriétés et rattachement](/fr/docs/Web/JavaScript/Guide/Enumerability_and_ownership_of_properties)
