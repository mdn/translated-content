---
title: Inférieur strict (<)
slug: Web/JavaScript/Reference/Operators/Less_than
l10n:
  sourceCommit: 20093e6d064fe1a7efd57e70b99b4af9bb5fa970
---

L'opérateur **inférieur strict (`<`)** retourne `true` si son opérande gauche est strictement inférieur à son opérande droit, sinon `false`.

{{InteractiveExample("Démonstration JavaScript&nbsp;: l'opérateur inférieur strict (<)")}}

```js interactive-example
console.log(5 < 3);
// Résultat attendu : false

console.log(3 < 3);
// Résultat attendu : false

// Compare bigint to number
console.log(3n < 5);
// Résultat attendu : true

console.log("aa" < "ab");
// Résultat attendu : true
```

## Syntaxe

```js-nolint
x < y
```

### Paramètres

- `x`
  - : Une expression avec une [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 9 (opérateurs relationnels) ou plus. Sa valeur est convertie en chaîne de caractères, grand entier ou nombre.
- `y`
  - : Une expression avec une [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 10 (décalage binaire) ou plus. Sa valeur est convertie en chaîne de caractères, grand entier ou nombre.

### Valeur de retour

`true` si `x` est inférieur à `y`, sinon `false`.

## Description

Les opérandes sont comparées avec plusieurs étapes de coercition, qui peuvent être résumées comme suit&nbsp;:

- Premièrement, les objets sont [convertis en primitives](/fr/docs/Web/JavaScript/Guide/Data_structures#conversion_en_primitive) en appelant leurs méthodes [`[Symbol.toPrimitive]()`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Symbol/toPrimitive) (avec `"number"` comme indice), {{JSxRef("Object/valueOf", "valueOf()")}} et {{JSxRef("Object/toString", "toString()")}}, dans cet ordre. L'opérande gauche est toujours converti avant l'opérande droit. Notez que bien que `[Symbol.toPrimitive]()` soit appelé avec l'indice `"number"` (ce qui signifie qu'il y a une légère préférence pour que l'objet devienne un nombre), la valeur de retour n'est pas [convertie en nombre](/fr/docs/Web/JavaScript/Reference/Global_Objects/Number#conversion_numérique), car les chaînes de caractères sont toujours traitées de manière spéciale.
- Si les deux valeurs sont des chaînes de caractères, elles sont comparées comme des chaînes de caractères, en fonction des valeurs des unités de code UTF-16 (et non des points de code Unicode) qu'elles contiennent.
- Si une valeur est un grand entier et l'autre une chaîne de caractères, la chaîne de caractères est analysée comme un grand entier. Si l'analyse échoue, la comparaison retourne `false`.
- Ou sinon, JavaScript tente de convertir les types non numériques en nombres&nbsp;:
  - Les valeurs booléennes `true` et `false` sont converties respectivement en 1 et 0.
  - `null` est converti en 0.
  - `undefined` est converti en `NaN`.
  - Les chaînes de caractères sont [converties en nombres](/fr/docs/Web/JavaScript/Reference/Global_Objects/Number#conversion_numérique). Une chaîne de caractères qui ne peut pas être analysée comme un nombre devient `NaN`.
- Si l'une des valeurs est {{JSxRef("NaN")}}, l'opérateur retourne `false`.
- Sinon, les valeurs sont comparées comme des valeurs numériques. Les valeurs de grand entier et de nombre peuvent être comparées ensemble.

Les autres opérateurs, y compris [`>`](/fr/docs/Web/JavaScript/Reference/Operators/Greater_than), [`>=`](/fr/docs/Web/JavaScript/Reference/Operators/Greater_than_or_equal), et [`<=`](/fr/docs/Web/JavaScript/Reference/Operators/Less_than_or_equal), utilisent le même algorithme que `<`. Il y a deux cas où les quatre opérateurs retournent `false`&nbsp;:

- Si l'une des valeurs est convertie en grand entier, tandis que l'autre est convertie en une chaîne de caractères qui ne peut pas être convertie en valeur de grand entier (cela génère une [erreur de syntaxe](/fr/docs/Web/JavaScript/Reference/Errors/Invalid_BigInt_syntax) lorsqu'elle est passée à {{JSxRef("BigInt/BigInt", "BigInt()")}}).
- Si l'une des valeurs est convertie en `NaN`. (Par exemple, des chaînes de caractères qui ne peuvent pas être converties en nombres, ou `undefined`.)

Pour tous les autres cas, les quatre opérateurs ont les relations suivantes&nbsp;:

```js
x < y === !(x >= y);
x <= y === !(x > y);
x > y === y < x;
x >= y === y <= x;
```

> [!NOTE]
> Une différence observable entre `<` et `>` est l'ordre de la coercition, en particulier si la coercition vers un primitif a des effets secondaires. Tous les opérateurs de comparaison convertissent l'opérande gauche avant l'opérande droit.

## Exemples

### Comparaison de chaîne de caractères à chaîne de caractères

```js
"a" < "b"; // true
"a" < "a"; // false
"a" < "3"; // false

"\uD855\uDE51" < "\uFF3A"; // true
```

### Comparaison de chaîne de caractères à nombre

```js
"5" < 3; // false
"3" < 3; // false
"3" < 5; // true

"bonjour" < 5; // false
5 < "bonjour"; // false

"5" < 3n; // false
"3" < 5n; // true
```

### Comparaison de nombre à nombre

```js
5 < 3; // false
3 < 3; // false
3 < 5; // true
```

### Comparaison de nombre à grand entier

```js
5n < 3; // false
3 < 5n; // true
```

### Comparaison de booléen, `null`, `undefined`, `NaN`

```js
true < false; // false
false < true; // true

0 < true; // true
true < 1; // false

null < 0; // false
null < 1; // true

undefined < 3; // false
3 < undefined; // false

3 < NaN; // false
NaN < 3; // false
```

### Comparaison avec effets secondaires

Les comparaisons convertissent toujours leurs opérandes en primitifs. Cela signifie que le même objet peut finir par avoir des valeurs différentes dans une même expression de comparaison. Par exemple, vous pouvez avoir deux valeurs qui sont à la fois supérieures et inférieures à l'autre.

```js
class Mystere {
  static #compteConversion = -1;
  valueOf() {
    Mystere.#compteConversion++;
    // L'opérande gauche est converti en premier, donc cela retourne 0
    // Ensuite, il retourne 1 pour l'opérande droit
    return Mystere.#compteConversion % 2;
  }
}

const l = new Mystere();
const r = new Mystere();
console.log(l < r && r < l);
// true
```

> [!WARNING]
> Cela peut être source de confusion. Si vos objets fournissent une logique de conversion en primitif personnalisée, assurez-vous qu'elle soit _idempotente_&nbsp;: plusieurs conversions doivent retourner la même valeur.

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [Supérieur strict (`>`)](/fr/docs/Web/JavaScript/Reference/Operators/Greater_than)
- [Supérieur ou égal (`>=`)](/fr/docs/Web/JavaScript/Reference/Operators/Greater_than_or_equal)
- [Inférieur ou égal (`<=`)](/fr/docs/Web/JavaScript/Reference/Operators/Less_than_or_equal)
