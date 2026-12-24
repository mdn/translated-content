---
title: Négation unaire (-)
slug: Web/JavaScript/Reference/Operators/Unary_negation
l10n:
  sourceCommit: 20093e6d064fe1a7efd57e70b99b4af9bb5fa970
---

L'opérateur de **négation unaire (`-`)** se place devant son opérande et le transforme en son opposé.

{{InteractiveExample("Démonstration JavaScript&nbsp;: l'opérateur de négation unaire (-)")}}

```js interactive-example
const x = 4;
const y = -x;

console.log(y);
// Résultat attendu : -4

const a = "4";
const b = -a;

console.log(b);
// Résultat attendu : -4
```

## Syntaxe

```js-nolint
-x
```

### Paramètres

- `x`
  - : Une expression avec [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 14 (opérateurs préfixes) ou plus. Sa valeur est convertie en [un nombre ou un grand entier](/fr/docs/Web/JavaScript/Guide/Data_structures#conversion_en_nombre).

### Valeur de retour

Un nombre ou un grand entier représentant la valeur numérique négative de `x`.

## Description

L'opérateur `-` est surchargé pour deux types d'opérandes&nbsp;: nombre et [grand entier](/fr/docs/Web/JavaScript/Reference/Global_Objects/BigInt). Il commence par [convertir l'opérande en valeur numérique](/fr/docs/Web/JavaScript/Guide/Data_structures#conversion_en_nombre) et teste son type. Il effectue la négation de grand entier si l'opérande devient un grand entier&nbsp;; sinon, il effectue la négation de nombre.

## Exemples

### Nombres négatifs

```js
const x = 3;
const y = -x;
// y est -3 ; x est 3
```

### Nombres qui ne sont pas négatifs

L'opérateur de négation unaire peut convertir une valeur qui n'est pas un nombre en nombre.

```js
const x = "4";
const y = -x;

// y est -4
```

Les grands entiers peuvent être négatifs en utilisant l'opérateur de négation unaire.

```js
const x = 4n;
const y = -x;

// y est -4n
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
- [Incrément (`++`)](/fr/docs/Web/JavaScript/Reference/Operators/Increment)
- [Décrément (`--`)](/fr/docs/Web/JavaScript/Reference/Operators/Decrement)
- [Plus unaire (`+`)](/fr/docs/Web/JavaScript/Reference/Operators/Unary_plus)
