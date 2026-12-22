---
title: Chaînage optionnel (?.)
slug: Web/JavaScript/Reference/Operators/Optional_chaining
l10n:
  sourceCommit: 20093e6d064fe1a7efd57e70b99b4af9bb5fa970
---

L'opérateur de **chaînage optionnel (`?.`)** permet d'accéder à la propriété d'un objet ou d'appeler une fonction. Si l'objet accédé ou la fonction appelée avec cet opérateur est {{JSxRef("undefined")}} ou {{JSxRef("null")}}, l'expression se court-circuite et évalue à {{JSxRef("undefined")}} au lieu de lever une erreur.

{{InteractiveExample("Démonstration JavaScript&nbsp;: le chaînage optionnel (?.)", "taller")}}

```js interactive-example
const adventurer = {
  name: "Alice",
  cat: {
    name: "Dinah",
  },
};

const dogName = adventurer.dog?.name;
console.log(dogName);
// Résultat attendu : undefined

console.log(adventurer.someNonExistentMethod?.());
// Résultat attendu : undefined
```

## Syntaxe

```js-nolint
obj?.prop
obj?.[expr]
func?.(args)
```

### Paramètres

- `obj`
  - : Une expression avec une [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 17 (accès et appel) ou plus élevée.
- `prop`
  - : Le [nom d'identifiant](/fr/docs/Web/JavaScript/Reference/Lexical_grammar#identifiants) de la propriété à accéder.
- `expr`
  - : Une expression avec une [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) quelconque, évaluée uniquement si `obj` n'est ni `null` ni `undefined`. Sa valeur est convertie en clé de propriété (une [chaîne de caractères](/fr/docs/Web/JavaScript/Reference/Global_Objects/String#conversion_en_chaîne_de_caractères) ou un symbole).
- `func`
  - : Une expression avec une [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 17 (accès et appel) ou plus élevée qui évalue à une fonction, `null` ou `undefined`.
- `args`
  - : Les arguments à passer à `func`, évalués uniquement si `func` n'est ni `null` ni `undefined`. Chaque argument peut être un [argument de décomposition](/fr/docs/Web/JavaScript/Reference/Operators/Spread_syntax) ou une expression avec une [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 2 (affectation) ou plus élevée.

### Valeur de retour

`undefined` si `obj` ou `func` est `null` ou `undefined`. Sinon, le résultat de l'accès à la propriété ou de l'appel de fonction.

## Description

L'opérateur `?.` est similaire à l'opérateur de chaînage `.` classique, sauf que, au lieu de provoquer une erreur si une référence est {{Glossary("Nullish", "nulle")}} ({{JSxRef("null")}} ou {{JSxRef("undefined")}}), l'expression s'interrompt avec une valeur de retour `undefined`. Lorsqu'il est utilisé avec des appels de fonction, il retourne `undefined` si la fonction donnée n'existe pas.

Cela permet d'obtenir des expressions plus courtes et plus simples lors de l'accès à des propriétés chaînées lorsque la possibilité existe qu'une référence soit manquante. Cela peut également être utile lors de l'exploration du contenu d'un objet lorsqu'il n'y a aucune garantie connue quant aux propriétés requises.

Par exemple, considérons un objet `obj` qui a une structure imbriquée. Sans le chaînage optionnel, la recherche d'une sous-propriété profondément imbriquée nécessite de valider les références intermédiaires, telles que&nbsp;:

```js
const propImbriquee = obj.premier && obj.premier.second;
```

La valeur de `obj.premier` est confirmée comme étant non `null` (et non `undefined`) avant d'accéder à la valeur de `obj.premier.second`. Cela empêche l'erreur qui se produit si vous accédiez directement à `obj.premier.second` sans tester `obj.premier`.

Il s'agit d'un schéma idiomatique en JavaScript, mais il devient verbeux lorsque la chaîne est longue, et il n'est pas sûr. Par exemple, si `obj.premier` est une valeur {{Glossary("Falsy", "équivalente à faux")}} qui n'est pas `null` ou `undefined`, comme `0`, elle provoque tout de même un court-circuit et fait que `propImbriquee` devienne `0`, ce qui peut n'est pas souhaitable.

Avec l'opérateur de chaînage optionnel (`?.`), cependant, vous n'avez pas besoin de tester explicitement et de court-circuiter en fonction de l'état de `obj.premier` avant d'essayer d'accéder à `obj.premier.second`&nbsp;:

```js
const propImbriquee = obj.premier?.second;
```

En utilisant l'opérateur `?.` au lieu de simplement `.`, JavaScript sait vérifier implicitement que `obj.premier` n'est pas `null` ou `undefined` avant de tenter d'accéder à `obj.premier.second`. Si `obj.premier` est `null` ou `undefined`, l'expression se court-circuite automatiquement, retournant `undefined`.

Ceci équivaut à ce qui suit, sauf que la variable temporaire n'est en fait pas créée&nbsp;:

```js
const temp = obj.premier;
const propImbriquee =
  temp === null || temp === undefined ? undefined : temp.second;
```

Le chaînage optionnel ne peut pas être utilisé sur un objet racine non déclaré, mais peut être utilisé avec un objet racine ayant la valeur `undefined`.

```js example-bad
variableNonDeclaree?.prop; // ReferenceError: variableNonDeclaree is not defined
```

### Chaînage optionnel avec les appels de fonction

Vous pouvez utiliser le chaînage optionnel lorsque vous tentez d'appeler une méthode qui peut ne pas exister.
Ceci peut être utile, par exemple, lors de l'utilisation d'une API dans laquelle une méthode peut être indisponible, soit en raison de l'ancienneté de l'implémentation, soit à cause d'une fonctionnalité qui n'est pas disponible sur l'appareil de l'utilisateur·ice.

L'utilisation du chaînage optionnel avec les appels de fonction fait en sorte que l'expression retourne automatiquement `undefined` au lieu de lancer une exception si la méthode n'est pas trouvée&nbsp;:

```js
const resultat = uneInterface.methodePersonnalisee?.();
```

Cependant, si une propriété portant ce nom existe mais n'est pas une fonction, l'utilisation de `?.` lève toujours une exception {{JSxRef("TypeError")}} «&nbsp;<i lang="en">uneInterface.methodePersonnalisee is not a function</i>&nbsp;».

> [!NOTE]
> Si `uneInterface` elle-même est `null` ou `undefined`, une exception {{JSxRef("TypeError")}} est toujours levée («&nbsp;<i lang="en">uneInterface is null</i>&nbsp;»). Si vous vous attendez à ce que `uneInterface` puisse être `null` ou `undefined`, vous devez utiliser `?.` à cet endroit également&nbsp;: `uneInterface?.methodePersonnalisee?.()`.

`eval?.()` est la manière la plus courte d'entrer en mode [_d'évaluation indirecte_](/fr/docs/Web/JavaScript/Reference/Global_Objects/eval#évaluation_directe_et_indirecte).

### Chaînage optionnel avec des expressions

Vous pouvez également utiliser l'opérateur de chaînage optionnel avec la [notation entre crochets](/fr/docs/Web/JavaScript/Reference/Operators/Property_accessors#notation_avec_crochets), ce qui permet de passer une expression comme nom de propriété&nbsp;:

```js
const nomProp = "x";
const propImbriquee = obj?.[nomProp];
```

Ceci est particulièrement utile pour les tableaux, puisque les indices de tableau doivent être accédés avec des crochets.

```js
function printMagicIndex(arr) {
  console.log(arr?.[42]);
}

printMagicIndex([0, 1, 2, 3, 4, 5]); // undefined
printMagicIndex(); // undefined ; si ça n'utilise pas `?.`, cela lève une exception : "Cannot read properties of undefined (reading '42')"
```

### Chaînage optionnel invalide

Il est invalide d'essayer d'assigner une valeur au résultat d'une expression de chaînage optionnel&nbsp;:

```js-nolint example-bad
const object = {};
object?.property = 1; // SyntaxError: Invalid left-hand side in assignment
```

Les [littéraux de gabarits avec étiquette](/fr/docs/Web/JavaScript/Reference/Template_literals#gabarits_étiquetés) ne peuvent pas être utilisés avec un chaînage optionnel (voir [<i lang="en">SyntaxError: tagged template cannot be used with optional chain</i>](/fr/docs/Web/JavaScript/Reference/Errors/Bad_optional_template))&nbsp;:

```js-nolint example-bad
String?.raw`Bonjour, le monde !`;
String.raw?.`Bonjour, le monde !`; // SyntaxError: Invalid tagged template on optional chain
```

Le constructeur des expressions {{JSxRef("new")}} ne peut pas être un chaînage optionnel (voir [<i lang="en">SyntaxError: new keyword cannot be used with an optional chain</i>](/fr/docs/Web/JavaScript/Reference/Errors/Bad_new_optional))&nbsp;:

```js-nolint example-bad
new Intl?.DateTimeFormat(); // SyntaxError: Invalid optional chain from new expression
new Map?.();
```

### Court-circuiter

Lorsque vous utilisez le chaînage optionnel avec une expression, si l'opérande gauche est `null` ou `undefined`, l'expression n'est pas évaluée. Par exemple&nbsp;:

```js
const objPotentiellementNul = null;
let x = 0;
const prop = objPotentiellementNul?.[x++];

console.log(x); // 0, car x n'a pas été incrémenté
```

Les accès aux propriétés suivants ne sont pas évalués non plus.

```js
const objPotentiellementNul = null;
const prop = objPotentiellementNul?.a.b;
// Cela ne lève pas d'erreur, car l'évaluation s'est déjà arrêtée au
// premier chaînage optionnel
```

Ceci est équivalent à&nbsp;:

```js
const objPotentiellementNul = null;
const prop =
  objPotentiellementNul === null || objPotentiellementNul === undefined
    ? undefined
    : objPotentiellementNul.a.b;
```

Cependant, ce comportement de court-circuit ne se produit que le long d'une «&nbsp;chaîne&nbsp;» continue d'accès aux propriétés. Si vous [regroupez](/fr/docs/Web/JavaScript/Reference/Operators/Grouping) une partie de la chaîne, les accès aux propriétés suivants sont toujours évalués.

```js
const objPotentiellementNul = null;
const prop = (objPotentiellementNul?.a).b;
// TypeError: Cannot read properties of undefined (reading 'b')
```

C'est équivalent à&nbsp;:

```js
const objPotentiellementNul = null;
const temp = objPotentiellementNul?.a;
const prop = temp.b;
```

Sauf que la variable `temp` n'est pas créée.

## Exemples

### Exemple simple

Cet exemple recherche la valeur de la propriété `nom` pour le membre `CSS` dans un tableau associatif lorsqu'il n'existe pas un tel membre. Le résultat est donc `undefined`.

```js
const monTableauAssociatif = new Map();
monTableauAssociatif.set("JS", {
  nom: "Josh",
  desc: "Je maintiens des choses",
});

const barreNom = monTableauAssociatif.get("CSS")?.nom;
```

### Gérer les fonctions de rappel ou gestionnaires d'évènements optionnels

Si vous utilisez des fonctions de rappel ou des méthodes de récupération à partir d'un objet avec un gabarit de [décomposition](/fr/docs/Web/JavaScript/Reference/Operators/Destructuring#décomposer_les_objets), vous pouvez avoir des valeurs inexistantes que vous ne pouvez pas appeler en tant que fonctions à moins d'avoir testé leur existence. En utilisant `?.`, vous pouvez éviter ce test supplémentaire&nbsp;:

```js
// Code écrit sans utiliser le chaînage optionnel
function faireQuelqueChose(auContenu, enErreur) {
  try {
    // Faire quelque chose avec les données
  } catch (err) {
    // Vérifier si enErreur existe réellement
    if (enErreur) {
      enErreur(err.message);
    }
  }
}
```

```js
// Utilise le chaînage optionnel avec les appels de fonction
function faireQuelqueChose(auContenu, enErreur) {
  try {
    // Faire quelque chose avec les données
  } catch (err) {
    enErreur?.(err.message); // Pas d'exception si enErreur est indéfini
  }
}
```

### Empiler l'opérateur de chaînage optionnel

Avec des structures imbriquées, il est possible d'utiliser le chaînage optionnel plusieurs fois&nbsp;:

```js
const client = {
  nom: "Carl",
  details: {
    age: 82,
    lieu: "Chûtes paradisiaques", // L'adresse détaillée est inconnue
  },
};
const villeClient = client.details?.adresse?.ville;

// Cela fonctionne également avec l'appel de fonction en utilisant le chaînage optionnel
const nomClient = client.nom?.getNom?.(); // La méthode n'existe pas, nomClient est indéfini
```

### Combiner avec l'opérateur de coalescence des nuls

[L'opérateur de coalescence des nuls](/fr/docs/Web/JavaScript/Reference/Operators/Nullish_coalescing) peut être utilisé après le chaînage optionnel afin de construire une valeur par défaut lorsqu'aucune n'a été trouvée&nbsp;:

```js
function afficherVilleClient(client) {
  const villeClient = client?.ville ?? "Ville inconnue";
  console.log(villeClient);
}

afficherVilleClient({
  nom: "Nathan",
  ville: "Paris",
}); // "Paris"
afficherVilleClient({
  nom: "Carl",
  details: { age: 82 },
}); // "Ville inconnue"
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [L'opérateur de coalescence des nuls (`??`)](/fr/docs/Web/JavaScript/Reference/Operators/Nullish_coalescing)
