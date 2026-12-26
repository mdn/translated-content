---
title: Égalité (==)
slug: Web/JavaScript/Reference/Operators/Equality
l10n:
  sourceCommit: 20093e6d064fe1a7efd57e70b99b4af9bb5fa970
---

L'opérateur **d'égalité (`==`)** vérifie si ses deux opérandes sont égaux, retourne un booléen en résultat.
Contrairement à l'opérateur [d'égalité stricte](/fr/docs/Web/JavaScript/Reference/Operators/Strict_equality), il tente de convertir et de comparer des opérandes de types différents.

{{InteractiveExample("Démonstration JavaScript&nbsp;: l'opérateur d'égalité")}}

```js interactive-example
console.log(1 == 1);
// Résultat attendu : true

console.log("hello" == "hello");
// Résultat attendu : true

console.log("1" == 1);
// Résultat attendu : true

console.log(0 == false);
// Résultat attendu : true
```

## Syntaxe

```js-nolint
x == y
```

### Paramètres

- `x`
  - : Une expression avec une [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) de 8 (égalité) ou plus.
- `y`
  - : Une expression avec une [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) de 9 (opérateurs relationnels) ou plus.

### Valeur de retour

`true` si `x` et `y` sont égaux selon [l'égalité faible](/fr/docs/Web/JavaScript/Guide/Equality_comparisons_and_sameness#utiliser_légalité_faible), et `false` sinon.

## Description

Les opérateurs d'égalité (`==` et `!=`) fournissent la sémantique [<i lang="en">IsLooselyEqual</i>](/fr/docs/Web/JavaScript/Guide/Equality_comparisons_and_sameness#utiliser_légalité_faible). Cela peut être résumé approximativement comme suit&nbsp;:

1. Si les opérandes ont le même type, ils sont comparés comme suit&nbsp;:
   - Objet&nbsp;: retourne `true` uniquement si les deux opérandes font référence au même objet.
   - Chaîne de caractères&nbsp;: retourne `true` uniquement si les deux opérandes ont les mêmes caractères dans le même ordre.
   - Nombre&nbsp;: retourne `true` uniquement si les deux opérandes ont la même valeur. `+0` et `-0` sont considérés comme ayant la même valeur. Si l'un des opérandes est `NaN`, retourne `false`&nbsp;; ainsi, `NaN` n'est jamais égal à `NaN`.
   - Booléen&nbsp;: retourne `true` uniquement si les deux opérandes sont `true` ou les deux sont `false`.
   - Grand entier&nbsp;: retourne `true` uniquement si les deux opérandes ont la même valeur.
   - Symbole&nbsp;: retourne `true` uniquement si les deux opérandes font référence au même symbole.
2. Si l'un des opérandes est `null` ou `undefined`, l'autre doit également être `null` ou `undefined` pour retourner `true`. Sinon, retourne `false`.
3. Si l'un des opérandes est un objet et l'autre est un primitif, [convertir l'objet en primitif](/fr/docs/Web/JavaScript/Guide/Data_structures#conversion_en_primitif).
4. À ce stade, les deux opérandes sont convertis en primitifs (l'un des types Chaîne de caractères, Nombre, Booléen, Symbole et Grand entier). Le reste de la conversion se fait au cas par cas.
   - S'ils sont du même type, comparez-les en utilisant l'étape 1.
   - Si l'un des opérandes est un Symbole mais que l'autre ne l'est pas, retourne `false`.
   - Si l'un des opérandes est un Booléen mais que l'autre ne l'est pas, [convertir le booléen en nombre](/fr/docs/Web/JavaScript/Reference/Global_Objects/Number#conversion_numérique)&nbsp;: `true` est converti en 1, et `false` est converti en 0. Ensuite, comparez à nouveau les deux opérandes selon l'égalité faible.
   - Nombre à Chaîne de caractères&nbsp;: [convertir la chaîne de caractères en nombre](/fr/docs/Web/JavaScript/Reference/Global_Objects/Number#conversion_numérique). L'échec de la conversion entraîne `NaN`, ce qui garantit que l'égalité est `false`.
   - Nombre à Grand entier&nbsp;: comparez par leur valeur mathématique. Si le nombre est ±Infinity ou `NaN`, retourne `false`.
   - Chaîne de caractères à Grand entier&nbsp;: convertissez la chaîne de caractères en Grand entier en utilisant le même algorithme que le constructeur {{JSxRef("BigInt/BigInt", "BigInt()")}}. Si la conversion échoue, retourne `false`.

L'égalité faible est _symétrique_&nbsp;: `A == B` a toujours une sémantique identique à `B == A` pour toutes les valeurs de `A` et `B` (sauf pour l'ordre des conversions appliquées).

La différence la plus notable entre cet opérateur et [l'égalité stricte](/fr/docs/Web/JavaScript/Reference/Operators/Strict_equality) (`===`) est que l'opérateur d'égalité stricte n'essaie pas de convertir les types. Au lieu de cela, l'opérateur d'égalité stricte considère toujours que les opérandes de types différents sont différents. L'opérateur d'égalité stricte ne fait essentiellement que l'étape 1, puis retourne `false` pour tous les autres cas.

Il existe une «&nbsp;violation volontaire&nbsp;» de l'algorithme ci-dessus&nbsp;: si l'un des opérandes est {{DOMxRef("document.all")}}, il est traité comme s'il s'agît de `undefined`. Cela signifie que `document.all == null` est `true`, mais `document.all === undefined || document.all === null` est `false`.

## Exemples

### Comparer sans conversion de types

```js
1 == 1; // true
"coucou" == "coucou"; // true
```

### Comparer avec conversion de types

```js
"1" == 1; // true
1 == "1"; // true
0 == false; // true
0 == null; // false
0 == undefined; // false
0 == !!null; // true, voir l'opérateur NON logique
0 == !!undefined; // true, voir l'opérateur NON logique
null == undefined; // true

const nombre1 = new Number(3);
const nombre2 = new Number(3);
nombre1 == 3; // true
nombre1 == nombre2; // false
```

### Comparer des objets

```js
const objet1 = {
  cle: "valeur",
};

const objet2 = {
  cle: "valeur",
};

console.log(objet1 == objet2); // false
console.log(objet1 == objet1); // true
```

### Comparer des chaînes de caractères et des objets `String`

Notez que les chaînes de caractères construites avec `new String()` sont des objets. Si vous comparez l'une d'entre elles avec une chaîne de caractères littérale, l'objet `String` est converti en chaîne de caractères littérale et le contenu est comparé. Cependant, si les deux opérandes sont des objets `String`, ils sont comparés comme des objets et doivent référencer le même objet pour que la comparaison réussisse&nbsp;:

```js
const string1 = "coucou";
const string2 = String("coucou");
const string3 = new String("coucou");
const string4 = new String("coucou");

console.log(string1 == string2); // true
console.log(string1 == string3); // true
console.log(string2 == string3); // true
console.log(string3 == string4); // false
console.log(string4 == string4); // true
```

### Comparer des dates et des chaînes de caractères

```js
const d = new Date("1995-12-17T03:24:00");
const s = d.toString(); // par exemple : "Sun Dec 17 1995 03:24:00 GMT-0800 (Pacific Standard Time)"
console.log(d == s); //true
```

### Comparer des tableaux et des chaînes de caractères

```js
const a = [1, 2, 3];
const b = "1,2,3";
a == b; // true, `a` est converti en chaîne de caractères

const c = [true, 0.5, "salut"];
const d = c.toString(); // "true,0.5,salut"
c == d; // true
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [Inégalité (`!=`)](/fr/docs/Web/JavaScript/Reference/Operators/Inequality)
- [Égalité stricte (`===`)](/fr/docs/Web/JavaScript/Reference/Operators/Strict_equality)
- [Inégalité stricte (`!==`)](/fr/docs/Web/JavaScript/Reference/Operators/Strict_inequality)
