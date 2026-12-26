---
title: Incrémentation (++)
slug: Web/JavaScript/Reference/Operators/Increment
l10n:
  sourceCommit: 20093e6d064fe1a7efd57e70b99b4af9bb5fa970
---

L'opérateur **d'incrémentation (`++`)** permet d'incrémenter (c'est-à-dire d'ajouter un) à son opérande et de retourner la valeur avant ou après l'incrémentation, selon l'endroit où l'opérateur est placé.

{{InteractiveExample("Démonstration JavaScript&nbsp;: l'opérateur d'incrémentation (++)")}}

```js interactive-example
let x = 3;
const y = x++;

console.log(`x:${x}, y:${y}`);
// Résultat attendu : "x:4, y:3"

let a = 3;
const b = ++a;

console.log(`a:${a}, b:${b}`);
// Résultat attendu : "a:4, b:4"
```

## Syntaxe

```js-nolint
x++
++x
```

### Paramètres

- `x`
  - : Une cible d'affectation valide, telle qu'un [identifiant](/fr/docs/Web/JavaScript/Reference/Lexical_grammar#identifiants) ou un [accesseur de propriété](/fr/docs/Web/JavaScript/Reference/Operators/Property_accessors). Sa valeur actuelle est convertie en [nombre ou grand entier](/fr/docs/Web/JavaScript/Guide/Data_structures#conversion_numérique).

### Valeur de retour

Un nombre ou un grand entier. La forme suffixée (`x++`) retourne la valeur numérique avant l'incrément. La forme préfixée (`++x`) retourne la valeur après l'incrément.

## Description

L'opérateur `++` est surchargé pour deux types d'opérandes&nbsp;: nombre et [grand entier](/fr/docs/Web/JavaScript/Reference/Global_Objects/BigInt). Il commence par [convertir l'opérande en valeur numérique](/fr/docs/Web/JavaScript/Guide/Data_structures#conversion_numérique) et teste son type. Il effectue l'incrément d'un grand entier si l'opérande devient un grand entier&nbsp;; sinon, il effectue l'incrément numérique.

Si utilisé en suffixe, avec l'opérateur après l'opérande (par exemple, `x++`), l'opérateur d'incrémentation incrémente et retourne la valeur avant l'incrément.

Si utilisé en préfixe, avec l'opérateur avant l'opérande (par exemple, `++x`), l'opérateur d'incrémentation incrémente et retourne la valeur après l'incrément.

L'opérateur d'incrémentation ne peut être appliqué qu'à des opérandes qui sont des références (variables et propriétés d'objet&nbsp;; c'est-à-dire des [cibles d'affectation](/fr/docs/Web/JavaScript/Reference/Operators/Assignment) valides). `++x` lui-même évalue une valeur, et non une référence, donc vous ne pouvez pas chaîner plusieurs opérateurs d'incrémentation ensemble.

```js-nolint example-bad
++(++x); // SyntaxError: Invalid left-hand side expression in prefix operation
```

## Exemples

### Incrément en suffixe

```js
let x = 3;
const y = x++;
// x est 4 ; y est 3

let x2 = 3n;
const y2 = x2++;
// x2 est 4n ; y2 est 3n
```

### Incrément en préfixe

```js
let x = 3;
const y = ++x;
// x est 4 ; y est 4

let x2 = 3n;
const y2 = ++x2;
// x2 est 4n ; y2 est 4n
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [Addition (`+`)](/fr/docs/Web/JavaScript/Reference/Operators/Addition)
- [Soustraction (`-`)](/fr/docs/Web/JavaScript/Reference/Operators/Subtraction)
- [Division (`/`)](/fr/docs/Web/JavaScript/Reference/Operators/Division)
- [Multiplication (`*`)](/fr/docs/Web/JavaScript/Reference/Operators/Multiplication)
- [Reste (`%`)](/fr/docs/Web/JavaScript/Reference/Operators/Remainder)
- [Exponentiation (`**`)](/fr/docs/Web/JavaScript/Reference/Operators/Exponentiation)
- [Décrémentation (`--`)](/fr/docs/Web/JavaScript/Reference/Operators/Decrement)
- [Négation unaire (`-`)](/fr/docs/Web/JavaScript/Reference/Operators/Unary_negation)
- [Plus unaire (`+`)](/fr/docs/Web/JavaScript/Reference/Operators/Unary_plus)
