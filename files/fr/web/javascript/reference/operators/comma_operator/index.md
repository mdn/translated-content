---
title: L'opérateur virgule (,)
slug: Web/JavaScript/Reference/Operators/Comma_operator
l10n:
  sourceCommit: 20093e6d064fe1a7efd57e70b99b4af9bb5fa970
---

L'opérateur **virgule (`,`)** évalue chacun de ses opérandes (de la gauche vers la droite) et retourne la valeur du dernier opérande. C'est couramment utilisé pour fournir plusieurs mises à jour à l'instruction {{JSxRef("for")}} dans sa partie finale.

{{InteractiveExample("Démonstration JavaScript&nbsp;: l'opérateur virgule (,)")}}

```js interactive-example
let x = 1;

x = (x++, x);

console.log(x);
// Résultat attendu : 2

x = (2, 3);

console.log(x);
// Résultat attendu : 3
```

## Syntaxe

```js-nolint
expr1, expr2, expr3/* , … */
```

### Paramètres

- `expr1`
  - : Une expression de n'importe quelle [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau), y compris une autre expression virgule.
- `expr2`, `expr3`, …
  - : Une ou plusieurs expressions avec une [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 2 (affectation) ou plus, évaluées de gauche à droite.

### Valeur de retour

La valeur de la dernière expression.

## Description

Vous pouvez utiliser l'opérateur virgule lorsque vous souhaitez inclure plusieurs expressions dans un emplacement qui nécessite une seule expression. L'utilisation la plus courante de cet opérateur est de fournir plusieurs mises à jour dans une boucle `for`. Pour un idiome permettant plusieurs _instructions_ dans un emplacement qui nécessite une seule expression, vous pouvez utiliser une {{Glossary("IIFE")}}.

Parce que toutes les expressions sauf la dernière sont évaluées puis ignorées, ces expressions doivent avoir des effets secondaires pour être utiles. Les expressions courantes qui ont des effets secondaires sont les affectations, les appels de fonction et les opérateurs [`++`](/fr/docs/Web/JavaScript/Reference/Operators/Increment) et [`--`](/fr/docs/Web/JavaScript/Reference/Operators/Decrement). D'autres peuvent également avoir des effets secondaires si elles invoquent des [accesseurs](/fr/docs/Web/JavaScript/Reference/Functions/get) ou déclenchent des [conversions de type](/fr/docs/Web/JavaScript/Guide/Data_structures#conversion_de_type).

L'opérateur virgule a la [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) la plus basse de tous les opérateurs. Si vous souhaitez incorporer une expression jointe par des virgules dans une expression plus grande, vous devez la mettre entre parenthèses.

L'opérateur virgule est complètement différent des virgules utilisées comme séparateurs syntaxiques dans d'autres emplacements, qui incluent&nbsp;:

- Les éléments dans les initialisations de tableau (`[1, 2, 3]`)
- Les propriétés dans les [initialisations d'objet](/fr/docs/Web/JavaScript/Reference/Operators/Object_initializer) (`{ a: 1, b: 2 }`)
- Les paramètres dans les [déclarations de fonction](/fr/docs/Web/JavaScript/Reference/Statements/function)/expressions (`function f(a, b) { … }`)
- Les arguments dans les appels de fonction (`f(1, 2)`)
- Les listes de {{Glossary("Binding", "liaison")}} dans les déclarations {{JSxRef("let")}}, {{JSxRef("const")}}, ou {{JSxRef("var")}} (`const a = 1, b = 2;`)
- Les listes d'importation dans les déclarations {{JSxRef("Statements/import", "import")}} (`import { a, b } from "c";`)
- Les listes d'exportation dans les déclarations {{JSxRef("Statements/export", "export")}} (`export { a, b };`)

En fait, bien que certains de ces emplacements acceptent presque toutes les expressions, ils n'acceptent pas les expressions jointes par des virgules, car c'est ambigu avec les séparateurs syntaxiques de virgules. Dans ce cas, vous devez mettre l'expression jointe par des virgules entre parenthèses. Par exemple, ce qui suit est une déclaration `const` qui déclare deux variables, où la virgule n'est pas l'opérateur virgule&nbsp;:

```js-nolint
const a = 1, b = 2;
```

C'est différent du cas suivant, où `b = 2` est une [expression d'affectation](/fr/docs/Web/JavaScript/Reference/Operators/Assignment), et non une déclaration. La valeur de `a` est `2`, la valeur de retour de l'affectation, tandis que la valeur `1` est ignorée&nbsp;:

```js-nolint
const a = (1, b = 2);
```

Les opérateurs virgule ne peuvent pas apparaître comme [virgules finales](/fr/docs/Web/JavaScript/Reference/Trailing_commas).

## Exemples

### Utiliser l'opérateur virgule dans une boucle `for`

Si `a` est un tableau à 2 dimensions avec 10 éléments de chaque côté, le code suivant utilise l'opérateur virgule pour incrémenter `i` et décrémenter `j` en même temps, affichant ainsi les valeurs des éléments diagonaux du tableau&nbsp;:

```js
const a = Array.from({ length: 10 }, () =>
  Array.from({ length: 10 }, Math.random),
); // Un tableau 10×10 de nombres aléatoires

for (let i = 0, j = 9; i <= 9; i++, j--) {
  console.log(`a[${i}][${j}] = ${a[i][j]}`);
}
```

### Utiliser l'opérateur virgule pour joindre des affectations

Comme les virgules ont la [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence) la plus basse — encore plus basse que l'affectation — les virgules peuvent être utilisées pour joindre plusieurs expressions d'affectation. Dans l'exemple suivant, `a` est défini sur la valeur de `b = 3` (qui est 3). Ensuite, l'expression `c = 4` est évaluée et son résultat devient la valeur de retour de l'ensemble de l'expression virgule.

```js-nolint
let a, b, c;

a = b = 3, c = 4; // Retourne 4
console.log(a); // 3 (le plus à gauche)

let x, y, z;

x = (y = 5, z = 6); // Retourne 6
console.log(x); // 6 (le plus à droite)
```

### Traiter puis retourner

Un autre exemple que l'on peut faire avec l'opérateur virgule est de traiter avant de retourner. Comme indiqué, seul le dernier élément est retourné mais tous les autres sont également évalués. Ainsi, on peut faire&nbsp;:

```js-nolint
function maFonc() {
  let x = 0;

  return (x += 1, x); // équivalent à return ++x;
}
```

Ceci est particulièrement utile pour les [fonctions fléchées](/fr/docs/Web/JavaScript/Reference/Functions/Arrow_functions) sur une seule ligne. L'exemple suivant utilise un seul {{JSxRef("Array/map", "map()")}} pour obtenir à la fois la somme d'un tableau et les carrés de ses éléments, ce qui nécessite autrement deux itérations, une avec {{JSxRef("Array/reduce", "reduce()")}} et une avec `map()`&nbsp;:

```js
let som = 0;
const carres = [1, 2, 3, 4, 5].map((x) => ((som += x), x * x));
console.log(carres); // [1, 4, 9, 16, 25]
console.log(som); // 15
```

### Ignorer la liaison de référence

L'opérateur virgule retourne toujours la dernière expression comme une _valeur_ au lieu d'une _référence_. Cela entraîne la perte de certaines informations contextuelles, telles que la liaison de {{JSxRef("this")}}. Par exemple, un accès à une propriété retourne une référence à la fonction, qui se souvient également de l'objet sur lequel elle est accédée, de sorte que l'appel de la propriété fonctionne correctement. Si la méthode est retournée à partir d'une expression virgule, la fonction est appelée comme s'il s'agit d'une nouvelle valeur de fonction, et `this` est `undefined` en mode strict ou l'objet global en mode non strict.

L'exemple suivant s'exécute hors mode strict&nbsp;:

```js-nolint
const obj = {
  value: "obj",
  method() {
    console.log(this.value);
  },
};

obj.method(); // "obj"
(obj.method)(); // "obj" (l'opérateur de regroupement retourne toujours la référence)
(0, obj.method)(); // undefined (l'opérateur virgule retourne une nouvelle valeur)
```

Vous pouvez entrer dans [une évaluation indirecte](/fr/docs/Web/JavaScript/Reference/Global_Objects/eval#évaluation_directe_et_indirecte) avec cette technique, car eval direct nécessite que l'appel de fonction se fasse sur la référence à la fonction `eval()`.

```js-nolint
globalThis.isDirectEval = false;

{
  const isDirectEval = true;
  console.log(eval("isDirectEval")); // true
  console.log((eval)("isDirectEval")); // true (l'opérateur de regroupement retourne toujours une référence à `eval`)
  console.log((0, eval)("isDirectEval")); // false (l'opérateur virgule retourne une nouvelle valeur)
}
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- L'instruction {{JSxRef("for")}}
- L'entrée de glossaire {{Glossary("IIFE")}}
