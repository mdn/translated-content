---
title: for...in
slug: Web/JavaScript/Reference/Statements/for...in
l10n:
  sourceCommit: 439a8c053d3b2d4f3af60c06f567418eb8fc2f9a
---

L'instruction **`for...in`** permet d'itérer sur toutes les [propriétés de chaîne de caractères énumérables](/fr/docs/Web/JavaScript/Guide/Enumerability_and_ownership_of_properties) d'un objet (en ignorant les propriétés dont la clé est un [symbole](/fr/docs/Web/JavaScript/Reference/Global_Objects/Symbol)), y compris les propriétés énumérables héritées.

{{InteractiveExample("Démonstration JavaScript&nbsp;: instruction for...in")}}

```js interactive-example
const object = { a: 1, b: 2, c: 3 };

for (const property in object) {
  console.log(`${property}: ${object[property]}`);
}

// Résultat attendu :
// "a: 1"
// "b: 2"
// "c: 3"
```

## Syntaxe

```js-nolint
for (variable in object)
  statement
```

### Paramètres

- `variable`
  - : Reçoit un nom de propriété sous forme de chaîne de caractères à chaque itération. Peut être soit une déclaration avec {{JSxRef("const")}}, {{JSxRef("let")}}, ou {{JSxRef("var")}}, soit une cible [d'affectation](/fr/docs/Web/JavaScript/Reference/Operators/Assignment) (par exemple, une variable déclarée précédemment, une propriété d'objet ou un [modèle de décomposition](/fr/docs/Web/JavaScript/Reference/Operators/Destructuring)). Les variables déclarées avec `var` ne sont pas locales à la boucle, c'est-à-dire qu'elles se trouvent dans la même portée que la boucle `for...in`.
- `object`
  - : Objet dont les propriétés énumérables non symboliques sont parcourues.
- `statement`
  - : Une instruction à exécuter à chaque itération. Peut faire référence à `variable`. Vous pouvez utiliser un [bloc d'instructions](/fr/docs/Web/JavaScript/Reference/Statements/block) pour exécuter plusieurs instructions.

## Description

La boucle itère sur toutes les propriétés énumérables de l'objet lui-même ainsi que celles que l'objet hérite de sa chaîne de prototypes (les propriétés des prototypes les plus proches ont la priorité sur celles des prototypes plus éloignés de l'objet dans sa chaîne de prototypes).

Comme pour les autres instructions de boucle, vous pouvez utiliser des [instructions de contrôle de flux](/fr/docs/Web/JavaScript/Reference/Statements#contrôle_du_flux) à l'intérieur de `statement`&nbsp;:

- {{JSxRef("break")}} arrête l'exécution de `statement` et passe à la première instruction après la boucle.
- {{JSxRef("continue")}} arrête l'exécution de `statement` et passe à l'itération suivante de la boucle.

Une boucle `for...in` itère uniquement sur les propriétés énumérables et non symboliques. Les objets créés à partir de constructeurs intégrés comme `Array` et `Object` ont des propriétés non énumérables héritées de `Array.prototype` et `Object.prototype`, telles que la méthode {{JSxRef("Array/indexOf", "indexOf()")}} de {{JSxRef("Array")}} ou la méthode {{JSxRef("Object/toString", "toString()")}} de {{JSxRef("Object")}}, qui ne sont pas visitées dans la boucle `for...in`.

L'ordre de parcours, selon la spécification ECMAScript moderne, est bien défini et cohérent entre les implémentations. Dans chaque composant de la chaîne de prototypes, toutes les clés entières non négatives (celles qui peuvent être des indices de tableau) sont parcourues en premier dans l'ordre croissant de leur valeur, puis les autres clés de chaîne de caractères dans l'ordre chronologique croissant de création des propriétés.

La partie `variable` de `for...in` accepte tout ce qui peut apparaître avant l'opérateur `=`. Vous pouvez utiliser {{JSxRef("const")}} pour déclarer la variable tant qu'elle n'est pas réassignée dans le corps de la boucle (elle peut changer entre les itérations, car ce sont deux variables distinctes). Sinon, vous pouvez utiliser {{JSxRef("let")}}. Vous pouvez utiliser la [décomposition](/fr/docs/Web/JavaScript/Reference/Operators/Destructuring) pour affecter plusieurs variables locales, ou utiliser un accesseur de propriété comme `for (x.y in iterable)` pour affecter la valeur à une propriété d'objet. Cependant, {{JSxRef("using")}} et {{JSxRef("Statements/await_using", "await using")}} ne sont pas autorisés, car la variable est toujours une chaîne de caractères alors que ces déclarations nécessitent un objet jetable.

Une [syntaxe héritée](/fr/docs/Web/JavaScript/Reference/Deprecated_and_obsolete_features#instructions) permet aux déclarations `var` de la variable de boucle d'avoir une initialisation. Cela lève une [erreur de syntaxe](/fr/docs/Web/JavaScript/Reference/Errors/Invalid_for-in_initializer) en mode strict. Hors mode strict, l'initialisation est évaluée une fois et sa valeur est affectée à la variable de boucle avant le début de l'itération.

### Supprimer, ajouter ou modifier des propriétés

`for...in` visite les clés de propriété de la manière suivante&nbsp;:

1. Il récupère d'abord toutes les clés de chaîne de caractères propres de l'objet actuel, d'une manière très similaire à {{JSxRef("Object.getOwnPropertyNames()")}}.
2. Pour chaque clé, si aucune chaîne de caractères avec la même valeur n'a jamais été visitée, le [descripteur de propriété est récupéré](/fr/docs/Web/JavaScript/Reference/Global_Objects/Reflect/getOwnPropertyDescriptor) et la propriété n'est visitée que si elle est énumérable. Cependant, cette chaîne de caractères de propriété est marquée comme visitée même si elle n'est pas énumérable.
3. Ensuite, l'objet actuel est remplacé par son prototype, et le processus est répété.

Cela signifie&nbsp;:

- Toute propriété ajoutée à l'objet actuellement visité pendant l'itération n'est pas visitée, car toutes les propriétés propres de l'objet actuel ont déjà été enregistrées au préalable.
- Si plusieurs objets de la chaîne de prototypes ont une propriété portant le même nom, seul le premier est pris en compte, et il n'est visité que s'il est énumérable. S'il n'est pas énumérable, aucune autre propriété portant le même nom plus haut dans la chaîne de prototypes n'est visitée, même si elles sont énumérables.

En général, il est préférable de ne pas ajouter, modifier ou supprimer des propriétés de l'objet pendant l'itération, autre que la propriété actuellement visitée. La spécification permet explicitement à l'implémentation de ne pas suivre l'algorithme ci-dessus dans l'un des cas suivants&nbsp;:

- La chaîne de prototypes de l'objet est modifiée pendant l'itération.
- Une propriété est supprimée de l'objet ou de sa chaîne de prototypes pendant l'itération.
- Une propriété est ajoutée à la chaîne de prototypes de l'objet pendant l'itération.
- L'énumérabilité d'une propriété est modifiée pendant l'itération.

Dans ces cas, les implémentations peuvent se comporter différemment de ce à quoi vous vous attendez, voire différemment les unes des autres.

### Itération des tableaux et `for...in`

Les indices de tableau ne sont que des propriétés énumérables avec des noms entiers et sont par ailleurs identiques aux propriétés d'objet générales. La boucle `for...in` parcourt toutes les clés entières avant de parcourir les autres clés, et dans un ordre strictement croissant, ce qui rend le comportement de `for...in` proche de l'itération normale des tableaux. Cependant, la boucle `for...in` retourne toutes les propriétés énumérables, y compris celles avec des noms non entiers et celles qui sont héritées. Contrairement à `for...of`, `for...in` utilise l'énumération des propriétés au lieu de l'itérateur du tableau. Dans les [tableaux creux](/fr/docs/Web/JavaScript/Guide/Indexed_collections#tableaux_creux), `for...of` visite les emplacements vides, mais `for...in` ne le fait pas.

Il est préférable d'utiliser une boucle {{JSxRef("for")}} avec un indice numérique, {{JSxRef("Array.prototype.forEach()")}}, ou la boucle {{JSxRef("Statements/for...of", "for...of")}}, car elles retournent l'indice sous forme de nombre au lieu d'une chaîne de caractères, et évitent également les propriétés non-indicielles.

### Itérer uniquement les propriétés propres

Si vous ne voulez considérer que les propriétés attachées à l'objet lui-même, et non à ses prototypes, vous pouvez utiliser l'une des techniques suivantes&nbsp;:

- {{JSxRef("Object.keys()")}}
- {{JSxRef("Object.getOwnPropertyNames()")}}

`Object.keys` retourne une liste des propriétés propres énumérables de type chaîne de caractères, tandis que `Object.getOwnPropertyNames` contient également les propriétés non énumérables.

De nombreux guides de style et analyseurs JavaScript recommandent de ne pas utiliser `for...in`, car il itère sur l'ensemble de la chaîne de prototypes, ce qui est rarement ce que l'on souhaite, et peut être confondu avec la boucle `for...of` plus largement utilisée. `for...in` est le plus souvent utilisé à des fins de débogage, étant un moyen facile de vérifier les propriétés d'un objet (en les affichant dans la console ou autrement). Dans les situations où les objets sont utilisés comme des paires clé-valeur ad hoc, `for...in` permet de vérifier si l'une de ces clés contient une valeur particulière.

## Exemples

### Utiliser `for...in`

La boucle `for...in` ci-dessous itère sur toutes les propriétés énumérables de l'objet qui ne sont pas des symboles et affiche une chaîne de caractères contenant les noms des propriétés et leurs valeurs.

```js
const obj = { a: 1, b: 2, c: 3 };

for (const prop in obj) {
  console.log(`obj.${prop} = ${obj[prop]}`);
}

// Affiche :
// "obj.a = 1"
// "obj.b = 2"
// "obj.c = 3"
```

### Itérer les propriétés propres

La fonction suivante illustre l'utilisation de {{JSxRef("Object.hasOwn()")}}&nbsp;: les propriétés héritées ne sont pas affichées.

```js
const triangle = { a: 1, b: 2, c: 3 };

function TriangleColore() {
  this.couleur = "red";
}

TriangleColore.prototype = triangle;

const obj = new TriangleColore();

for (const prop in obj) {
  if (Object.hasOwn(obj, prop)) {
    console.log(`obj.${prop} = ${obj[prop]}`);
  }
}

// Affiche :
// "obj.couleur = red"
```

### Modification concurrente

> [!WARNING]
> Vous ne devez pas écrire ce genre de code vous-même. Il est uniquement inclus ici pour illustrer le comportement de `for...in` dans certains cas particuliers.

Les propriétés ajoutées à l'objet courant pendant l'itération ne sont jamais visitées&nbsp;:

```js
const obj = { a: 1, b: 2 };

for (const prop in obj) {
  console.log(`obj.${prop} = ${obj[prop]}`);
  obj.c = 3;
}

// Affiche :
// obj.a = 1
// obj.b = 2
```

Les propriétés masquées ne sont visitées qu'une seule fois&nbsp;:

```js
const proto = { a: 1 };
const obj = { __proto__: proto, a: 2 };

for (const prop in obj) {
  console.log(`obj.${prop} = ${obj[prop]}`);
}

// Affiche :
// obj.a = 2

Object.defineProperty(obj, "a", { enumerable: false });

for (const prop in obj) {
  console.log(`obj.${prop} = ${obj[prop]}`);
}
// N'affiche rien, car la première propriété « a » visitée n'est pas énumérable.
```

De plus, considérez les cas suivants, où le comportement n'est pas défini et les implémentations tendent à diverger de l'algorithme défini&nbsp;:

Modification du prototype pendant l'itération&nbsp;:

```js
const obj = { a: 1, b: 2 };

for (const prop in obj) {
  console.log(`obj.${prop} = ${obj[prop]}`);
  Object.setPrototypeOf(obj, { c: 3 });
}
```

Suppression d'une propriété pendant l'itération&nbsp;:

```js
const obj = { a: 1, b: 2, c: 3 };

// Supprime une propriété avant qu'elle ne soit visitée
for (const prop in obj) {
  console.log(`obj.${prop} = ${obj[prop]}`);
  delete obj.c;
}

const obj2 = { a: 1, b: 2, c: 3 };

// Supprime une propriété après qu'elle a été visitée
for (const prop in obj2) {
  console.log(`obj2.${prop} = ${obj2[prop]}`);
  delete obj2.a;
}
```

Les propriétés énumérables ajoutées au prototype pendant l'itération&nbsp;:

```js
const proto = {};
const obj = { __proto__: proto, a: 1, b: 2 };

for (const prop in obj) {
  console.log(`obj.${prop} = ${obj[prop]}`);
  proto.c = 3;
}
```

Modification de l'énumérabilité d'une propriété pendant l'itération&nbsp;:

```js
const obj = { a: 1, b: 2, c: 3 };

for (const prop in obj) {
  console.log(`obj.${prop} = ${obj[prop]}`);
  Object.defineProperty(obj, "c", { enumerable: false });
}
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- L'instruction {{JSxRef("Statements/for...of", "for...of")}}
- L'instruction {{JSxRef("Statements/for", "for")}}
- [L'énumérabilité et le caractère propriétaire des propriétés](/fr/docs/Web/JavaScript/Guide/Enumerability_and_ownership_of_properties)
- La méthode statique {{JSxRef("Object.getOwnPropertyNames()")}}
- La méthode statique {{JSxRef("Object.hasOwn()")}}
- La méthode {{JSxRef("Array.prototype.forEach()")}}
