---
title: L'objet arguments
slug: Web/JavaScript/Reference/Functions/arguments
l10n:
  sourceCommit: 389605121ed8ea78cc1878f31bbca6759cc7417d
---

**`arguments`** est un objet semblable à un tableau, accessible à l'intérieur des [fonctions](/fr/docs/Web/JavaScript/Guide/Functions), qui contient les valeurs des arguments passés à cette fonction.

{{InteractiveExample("Démonstration JavaScript&nbsp;: L'objet arguments")}}

```js interactive-example
function func1(a, b, c) {
  console.log(arguments[0]);
  // Résultat attendu : 1

  console.log(arguments[1]);
  // Résultat attendu : 2

  console.log(arguments[2]);
  // Résultat attendu : 3
}

func1(1, 2, 3);
```

## Description

> [!NOTE]
> Dans le code moderne, il est recommandé de privilégier les [paramètres du reste](/fr/docs/Web/JavaScript/Reference/Functions/rest_parameters).

L'objet `arguments` est une variable locale disponible dans toutes les fonctions qui ne sont pas des [fonctions fléchées](/fr/docs/Web/JavaScript/Reference/Functions/Arrow_functions). Vous pouvez accéder aux arguments d'une fonction à l'intérieur de celle-ci en utilisant son objet `arguments`. Il contient une entrée pour chaque argument passé à la fonction, l'indice de la première entrée commençant à `0`.

Par exemple, si une fonction reçoit 3 arguments, vous pouvez y accéder comme suit&nbsp;:

```js
arguments[0]; // premier argument
arguments[1]; // deuxième argument
arguments[2]; // troisième argument
```

L'objet `arguments` est utile pour les fonctions appelées avec plus d'arguments qu'elles ne sont formellement déclarées pour en accepter, appelées [_fonctions variadiques_ <sup>(angl.)</sup>](https://en.wikipedia.org/wiki/Variadic_function), comme {{JSxRef("Math.min()")}}. Cet exemple de fonction accepte un nombre quelconque d'arguments de type chaîne de caractères et retourne le plus long&nbsp;:

```js
function chaineLaPlusLongue() {
  let plusLongue = "";
  if (arguments.length === 0) {
    throw new TypeError("Au moins une chaîne de caractères est requise");
  }
  for (const arg of arguments) {
    if (arg.length > plusLongue.length) {
      plusLongue = arg;
    }
  }
  return plusLongue;
}
```

Vous pouvez utiliser {{JSxRef("Functions/arguments/length", "arguments.length")}} pour compter combien d'arguments ont été passés à la fonction. Si vous voulez plutôt compter combien de paramètres une fonction est déclarée pour accepter, inspectez la propriété {{JSxRef("Function/length", "length")}} de cette fonction.

### Affecter aux indices

Chaque indice d'argument peut également être défini ou réaffecté&nbsp;:

```js
arguments[1] = "nouvelle valeur";
```

Les fonctions qui ne sont pas en mode strict et qui n'ont que des paramètres simples (c'est-à-dire sans paramètres rest, par défaut ou déstructurés) synchronisent la nouvelle valeur des paramètres avec l'objet `arguments`, et inversement&nbsp;:

```js
function fonc(a) {
  arguments[0] = 99; // la mise à jour de arguments[0] met également à jour a
  console.log(a);
}
fonc(10); // 99

function fonc2(a) {
  a = 99; // la mise à jour de a met également à jour arguments[0]
  console.log(arguments[0]);
}
fonc2(10); // 99
```

Les fonctions non strictes qui _reçoivent_ des paramètres [du reste](/fr/docs/Web/JavaScript/Reference/Functions/rest_parameters), [par défaut](/fr/docs/Web/JavaScript/Reference/Functions/Default_parameters) ou [déstructurés](/fr/docs/Web/JavaScript/Reference/Operators/Destructuring) ne synchronisent pas les nouvelles valeurs affectées aux paramètres dans le corps de la fonction avec l'objet `arguments`. Au lieu de cela, l'objet `arguments` dans les fonctions non strictes avec des paramètres complexes reflète toujours les valeurs passées à la fonction lorsque celle-ci a été appelée.

```js
function foncParDefaut(a = 55) {
  arguments[0] = 99; // la mise à jour de arguments[0] ne met pas non plus à jour a
  console.log(a);
}
foncParDefaut(10); // 10

function foncParDefaut2(a = 55) {
  a = 99; // la mise à jour de a ne met pas non plus à jour arguments[0]
  console.log(arguments[0]);
}
foncParDefaut2(10); // 10

// Un paramètre par défaut qui n'est pas suivi
function foncParDefaut3(a = 55) {
  console.log(arguments[0]);
  console.log(arguments.length);
}
foncParDefaut3(); // undefined; 0
```

C'est le même comportement que toutes les [fonctions en mode strict](/fr/docs/Web/JavaScript/Reference/Strict_mode#making_eval_and_arguments_simpler) présentent, quel que soit le type de paramètres qui leur sont passés. Autrement dit, affecter de nouvelles valeurs aux paramètres dans le corps de la fonction n'affecte jamais l'objet `arguments`, et affecter de nouvelles valeurs aux indices de `arguments` n'affecte pas non plus la valeur des paramètres, même lorsque la fonction n'a que des paramètres simples.

> [!NOTE]
> Vous ne pouvez pas écrire une directive `"use strict";` dans le corps d'une définition de fonction qui accepte des paramètres du reste, par défaut ou déstructurés. Le faire entraîne [une erreur de syntaxe](/fr/docs/Web/JavaScript/Reference/Errors/Strict_non_simple_params).

### `arguments` est un objet de type tableau

`arguments` est un objet de type tableau, ce qui signifie que `arguments` a une propriété {{JSxRef("Functions/arguments/length", "length")}} et des propriétés indexées à partir de zéro, mais il ne possède pas les méthodes intégrées de {{JSxRef("Array")}} comme {{JSxRef("Array/forEach", "forEach()")}} ou {{JSxRef("Array/map", "map()")}}. Cependant, il peut être converti en un véritable `Array`, en utilisant l'une des méthodes {{JSxRef("Array/slice", "slice()")}}, {{JSxRef("Array.from()")}}, ou [la syntaxe de déstructuration](/fr/docs/Web/JavaScript/Reference/Operators/Spread_syntax).

```js
const args = Array.prototype.slice.call(arguments);
// ou
const args = Array.from(arguments);
// ou
const args = [...arguments];
```

Pour les cas d'utilisation courants, l'utiliser comme un objet de type tableau est suffisant, car il est à la fois [itérable](/fr/docs/Web/JavaScript/Reference/Functions/arguments/Symbol.iterator) et possède `length` et des indices numériques. Par exemple, {{JSxRef("Function.prototype.apply()")}} accepte des objets de type tableau.

```js
function midpoint() {
  return (
    (Math.min.apply(null, arguments) + Math.max.apply(null, arguments)) / 2
  );
}

console.log(midpoint(3, 1, 4, 1, 5)); // 3
```

## Propriétés

- {{JSxRef("Functions/arguments/callee", "arguments.callee")}} {{Deprecated_Inline}}
  - : Référence à la fonction en cours d'exécution à laquelle appartiennent les arguments. Interdit en mode strict.
- {{JSxRef("Functions/arguments/length", "arguments.length")}}
  - : Le nombre d'arguments qui ont été passés à la fonction.
- [`arguments[Symbol.iterator]()`](/fr/docs/Web/JavaScript/Reference/Functions/arguments/Symbol.iterator)
  - : Retourne un nouvel [itérateur de tableau](/fr/docs/Web/JavaScript/Reference/Global_Objects/Array/Symbol.iterator) qui contient les valeurs pour chaque indice de `arguments`.

## Exemples

### Définir une fonction qui concatène plusieurs chaînes de caractères

Cet exemple définit une fonction qui concatène plusieurs chaînes de caractères. Le seul argument formel de la fonction est une chaîne de caractères qui contient les caractères séparant les éléments à concaténer.

```js
function monConcateneur(separateur) {
  const args = Array.prototype.slice.call(arguments, 1);
  return args.join(separateur);
}
```

Vous pouvez passer autant d'arguments que vous le souhaitez à cette fonction. Elle retourne une liste de chaînes de caractères en utilisant chaque argument de la liste&nbsp;:

```js
monConcateneur(", ", "rouge", "orange", "bleu");
// "rouge, orange, bleu"

monConcateneur(" ; ", "éléphant", "girafe", "lion", "guépard");
// "éléphant; girafe; lion; guépard"

monConcateneur(". ", "sauge", "basilic", "origan", "poivre", "persil");
// "sauge. basilic. origan. poivre. persil"
```

### Définir une fonction qui crée des listes HTML

Cet exemple définit une fonction qui crée une chaîne de caractères contenant du code HTML pour une liste. Le seul argument formel de la fonction est une chaîne de caractères qui vaut `"u"` si la liste doit être [non ordonnée (à puces)](/fr/docs/Web/HTML/Reference/Elements/ul), ou `"o"` si la liste doit être [ordonnée (numérotée)](/fr/docs/Web/HTML/Reference/Elements/ol). La fonction est définie comme suit&nbsp;:

```js
function liste(typeListe) {
  let html = `<${typeListe}l><li>`;
  const elements = Array.prototype.slice.call(arguments, 1);
  html += elements.join("</li><li>");
  html += `</li></${typeListe}l>`; // fin de la liste
  return html;
}
```

Vous pouvez passer un nombre quelconque d'arguments à cette fonction, et elle ajoute chaque argument comme élément d'une liste du type indiqué. Par exemple&nbsp;:

```js
liste("u", "Un", "Deux", "Trois");
// "<ul><li>Un</li><li>Deux</li><li>Trois</li></ul>"
```

### Utiliser `typeof` avec `arguments`

L'opérateur {{JSxRef("typeof")}} retourne `'object'` lorsqu'il est utilisé avec `arguments`&nbsp;:

```js
console.log(typeof arguments); // 'object'
```

Le type des arguments individuels peut être déterminé en indexant `arguments`&nbsp;:

```js
console.log(typeof arguments[0]); // retourne le type du premier argument
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- Le guide [des fonctions](/fr/docs/Web/JavaScript/Guide/Functions)
- [Les fonctions](/fr/docs/Web/JavaScript/Reference/Functions)
- [Les paramètres du reste](/fr/docs/Web/JavaScript/Reference/Functions/rest_parameters)
