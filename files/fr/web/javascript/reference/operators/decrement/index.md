---
title: Décrémentation (--)
slug: Web/JavaScript/Reference/Operators/Decrement
l10n:
  sourceCommit: 20093e6d064fe1a7efd57e70b99b4af9bb5fa970
---

L'opérateur de **décrémentation (`--`)** décrémente (soustrait un à) son opérande et retourne la valeur avant ou après le décrément, selon l'endroit où l'opérateur est placé.

{{InteractiveExample("Démonstration JavaScript&nbsp;: l'opérateur de décrémentation (--)")}}

```js interactive-example
let x = 3;
const y = x--;

console.log(`x:${x}, y:${y}`);
// Résultat attendu : "x:2, y:3"

let a = 3;
const b = --a;

console.log(`a:${a}, b:${b}`);
// Résultat attendu : "a:2, b:2"
```

## Syntaxe

```js-nolint
x--
--x
```

### Paramètres

- `x`
  - : Une cible d'affectation valide, telle qu'un [identifiant](/fr/docs/Web/JavaScript/Reference/Lexical_grammar#identifiants) ou un [accesseur de propriété](/fr/docs/Web/JavaScript/Reference/Operators/Property_accessors). Sa valeur actuelle est convertie en [un nombre ou un grand entier](/fr/docs/Web/JavaScript/Guide/Data_structures#conversion_numérique).

### Valeur de retour

Un nombre ou un grand entier. La forme suffixe (`x--`) retourne la valeur numérique avant le décrément. La forme préfixe (`--x`) retourne la valeur après le décrément.

## Description

L'opérateur `--` est surchargé pour deux types d'opérandes&nbsp;: nombre et [grand entier](/fr/docs/Web/JavaScript/Reference/Global_Objects/BigInt). Il commence par [convertir l'opérande en valeur numérique](/fr/docs/Web/JavaScript/Guide/Data_structures#conversion_numérique) et teste son type. Il effectue un décrément de grand entier si l'opérande devient un grand entier&nbsp;; sinon, il effectue un décrément de nombre.

Si utilisé en suffixe, avec l'opérateur après l'opérande (par exemple, `x--`), l'opérateur de décrément décrémente et retourne la valeur avant le décrément.

Si utilisé en préfixe, avec l'opérateur avant l'opérande (par exemple, `--x`), l'opérateur de décrément décrémente et retourne la valeur après le décrément.

L'opérateur de décrément ne peut être appliqué qu'à des opérandes qui sont des références (variables et propriétés d'objet&nbsp;; c'est-à-dire des [cibles d'affectation](/fr/docs/Web/JavaScript/Reference/Operators/Assignment) valides). `--x` lui-même s'évalue à une valeur, et non à une référence, donc vous ne pouvez pas chaîner plusieurs opérateurs de décrément ensemble.

```js-nolint example-bad
--(--x); // SyntaxError: Invalid left-hand side expression in prefix operation
```

## Exemples

### Décrément en suffixe

```js
let x = 3;
const y = x--;
// x est 2 ; y est 3

let x2 = 3n;
const y2 = x2--;
// x2 est 2n ; y2 est 3n
```

### Décrément en préfixe

```js
let x = 3;
const y = --x;
// x est 2 ; y est 2

let x2 = 3n;
const y2 = --x2;
// x2 est 2n ; y2 est 2n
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
- [Incrémentation (`++`)](/fr/docs/Web/JavaScript/Reference/Operators/Increment)
- [Négation unaire (`-`)](/fr/docs/Web/JavaScript/Reference/Operators/Unary_negation)
- [Plus unaire (`+`)](/fr/docs/Web/JavaScript/Reference/Operators/Unary_plus)
