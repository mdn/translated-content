---
title: Accesseurs de propriétés
slug: Web/JavaScript/Reference/Operators/Property_accessors
l10n:
  sourceCommit: 20093e6d064fe1a7efd57e70b99b4af9bb5fa970
---

Les **accesseurs de propriété** permettent d'accéder aux propriétés d'un objet en utilisant la notation avec un point ou la notation avec des crochets.

{{InteractiveExample("Démonstration JavaScript&nbsp;: Accesseurs de propriétés", "taller")}}

```js interactive-example
const person1 = {};
person1["firstName"] = "Mario";
person1["lastName"] = "Rossi";

console.log(person1.firstName);
// Résultat attendu : "Mario"

const person2 = {
  firstName: "Jean",
  lastName: "Biche",
};

console.log(person2["lastName"]);
// Résultat attendu : "Biche"
```

## Syntaxe

```js-nolint
object.propertyName
object[expression]
object.#privateProperty
```

### Paramètres

- `object`
  - : Une expression avec [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 17 (accès et appel) ou plus dont la propriété est accédée.
- `propertyName`
  - : Le [nom d'identifiant](/fr/docs/Web/JavaScript/Reference/Lexical_grammar#identifiants) de la propriété à accéder.
- `expression`
  - : Une expression de n'importe quelle [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau). Sa valeur est convertie en clé de propriété (une [chaîne de caractères](/fr/docs/Web/JavaScript/Reference/Global_Objects/String#conversion_en_chaîne_de_caractères) ou un symbole).
- `#privateProperty`
  - : Un [identifiant d'élément privé](/fr/docs/Web/JavaScript/Reference/Classes/Private_elements) déclaré dans une classe englobante.

### Valeur de retour

Une référence à la propriété ou à l'élément privé défini. La lecture de cette référence donne sa valeur.

## Description

Une façon de voir un objet est comme un _tableau associatif_ (tel que <i lang="en">map</i>, <i lang="en">dictionary</i>, <i lang="en">hash</i>, <i lang="en">lookup table</i>). Les _clés_ de ce tableau sont les noms des [propriétés](/fr/docs/Glossary/Property/JavaScript) de l'objet.

Il existe deux façons d'accéder aux propriétés&nbsp;: la _notation avec point_ et la _notation avec crochets_.

### Notation avec point

Dans la syntaxe `object.propertyName`, le `propertyName` doit être un [identifiant](/fr/docs/Web/JavaScript/Reference/Lexical_grammar#identifiants) JavaScript valide, qui peut également être un [mot réservé](/fr/docs/Web/JavaScript/Reference/Lexical_grammar#mots-clés). Par exemple, `object.$1` est valide, tandis que `object.1` ne l'est pas.

```js
const variable = object.propertyName;
object.propertyName = value;
```

```js
const object = {};
object.$1 = "toto";
console.log(object.$1); // 'toto'
```

```js-nolint example-bad
const object = {};
object.1 = "truc"; // SyntaxError
console.log(object.1); // SyntaxError
```

Ici, la méthode nommée `createElement` est récupérée depuis `document` et est appelée.

```js
document.createElement("pre");
```

Si vous utilisez une méthode sur un littéral numérique, et que le littéral numérique n'a ni exposant ni point décimal, vous devez laisser un ou plusieurs {{Glossary("Whitespace", "espaces")}} avant le point précédant l'appel de méthode, afin que le point ne soit pas interprété comme un point décimal.

```js-nolint
77 .toExponential();
// ou
77
.toExponential();
// ou
(77).toExponential();
// ou
77..toExponential();
// ou
77.0.toExponential();
// car 77. === 77.0, pas d'ambiguïté
```

De plus, les [éléments privés](/fr/docs/Web/JavaScript/Reference/Classes/Private_elements) ne peuvent être accessibles qu'en utilisant la notation avec point à l'intérieur de la classe qui les définit.

### Notation avec crochets

Dans la syntaxe `object[expression]`, le `expression` doit évaluer à une chaîne de caractères ou à un [symbole](/fr/docs/Web/JavaScript/Reference/Global_Objects/Symbol) représentant le nom de la propriété. Ainsi, il peut s'agir de n'importe quel littéral de chaîne de caractères, par exemple `'1toto'`, `'!truc!'` ou même `' '` (un espace).

```js
const variable = object[propertyName];
object[propertyName] = value;
```

Cela fait exactement la même chose que l'exemple précédent.

```js
document["createElement"]("pre");
```

Un espace avant la notation avec crochets est autorisé.

```js-nolint
document ["createElement"]("pre");
```

Passer des expressions qui évaluent à un nom de propriété fait la même chose que de passer directement le nom de la propriété.

```js
const cle = "nom";
const getKey = () => "nom";
const Obj = { nom: "Michel" };

Obj["nom"]; // retourne "Michel"
Obj[cle]; // évalue à Obj["nom"], et retourne "Michel"
Obj[getKey()]; // évalue à Obj["nom"], et retourne "Michel"
```

Cependant, faites attention à l'utilisation des crochets pour accéder à des propriétés dont les noms sont fournis par des entrées externes. Cela peut rendre votre code vulnérable aux [attaques par injection d'objet <sup>(angl.)</sup>](https://github.com/eslint-community/eslint-plugin-security/blob/main/docs/the-dangers-of-square-bracket-notation.md).

### Noms de propriétés

Chaque nom de propriété est une chaîne de caractères ou un [symbole](/fr/docs/Web/JavaScript/Reference/Global_Objects/Symbol). Toute autre valeur, y compris un nombre, est convertie en chaîne de caractères. Cela affiche `'valeur'`, puisque `1` est converti en `'1'`.

```js
const objet = {};
objet["1"] = "valeur";
console.log(objet[1]);
```

Cela affiche également `'valeur'`, puisque `toto` et `truc` sont tous deux convertis en la même chaîne de caractères (`"[object Object]"`).

```js
const toto = { propUnique: 1 };
const truc = { propUnique: 2 };
const objet = {};
objet[toto] = "valeur";
console.log(objet[truc]);
```

### Lier les méthodes

Il est courant, lorsqu'on parle des propriétés d'un objet, de faire une distinction entre propriétés et méthodes. Cependant, la distinction propriété/méthode n'est guère plus qu'une convention. Une méthode est une propriété qui peut être appelée (par exemple, si elle contient une référence à une instance de {{JSxRef("Function")}} comme valeur).

Une méthode n'est pas liée à l'objet dont elle est une propriété. Plus précisément, `this` n'est pas fixé dans une méthode et ne fait pas nécessairement référence à l'objet contenant la méthode. Au lieu de cela, `this` est «&nbsp;transmis&nbsp;» par l'appel de fonction. Voir [la référence pour `this`](/fr/docs/Web/JavaScript/Reference/Operators/this).

## Exemples

### La notation entre crochets et `eval()`

Les débutant·e·s en JavaScript font souvent l'erreur d'utiliser {{JSxRef("eval()")}} là où la notation entre crochets peut être utilisée à la place.

Par exemple, la syntaxe suivante est souvent rencontrée dans de nombreux scripts.

```js
const x = eval(`document.forms.form_name.elements.${strFormControl}.value`);
```

`eval()` est lent et doit être évité autant que possible. De plus, `strFormControl` doit contenir un identifiant, ce qui n'est pas nécessaire pour les noms et les `id` des contrôles de formulaire. Il est préférable d'utiliser la notation entre crochets à la place&nbsp;:

```js
const x = document.forms.form_name.elements[strFormControl].value;
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- L'objet natif {{JSxRef("Object")}}
- La méthode statique {{JSxRef("Object.defineProperty()")}}
- [Chaînage optionnel (`?.`)](/fr/docs/Web/JavaScript/Reference/Operators/Optional_chaining)
