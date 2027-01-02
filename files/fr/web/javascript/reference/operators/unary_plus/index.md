---
title: Plus unaire (+)
slug: Web/JavaScript/Reference/Operators/Unary_plus
l10n:
  sourceCommit: 20093e6d064fe1a7efd57e70b99b4af9bb5fa970
---

L'opérateur de **plus unaire (`+`)** précède son opérande et évalue son
opérande en essayant de [le convertir en nombre](/fr/docs/Web/JavaScript/Reference/Global_Objects/Number#conversion_en_nombre) si ce n'est pas déjà une valeur numérique.

{{InteractiveExample("Démonstration JavaScript&nbsp;: l'opérateur plus unaire (+)", "taller")}}

```js interactive-example
const x = 1;
const y = -1;

console.log(+x);
// Résultat attendu : 1

console.log(+y);
// Résultat attendu : -1

console.log(+"");
// Résultat attendu : 0

console.log(+true);
// Résultat attendu : 1

console.log(+false);
// Résultat attendu : 0

console.log(+"hello");
// Résultat attendu : NaN
```

## Syntaxe

```js-nolint
+x
```

### Paramètres

- `x`
  - : Une expression avec [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) 14 (opérateurs préfixes) ou plus.

### Valeur de retour

La valeur de `x` [convertie en nombre](/fr/docs/Web/JavaScript/Reference/Global_Objects/Number#conversion_en_nombre).

## Description

Bien que la négation unaire (`-`) puisse également être utilisée pour convertir des valeurs non-numériques, le plus unaire est le moyen le plus rapide et le plus recommandé pour convertir quelque chose en nombre, car il n'effectue aucune autre opération sur le nombre.

Le plus unaire effectue exactement les mêmes étapes que la [conversion en nombre](/fr/docs/Web/JavaScript/Reference/Global_Objects/Number#conversion_en_nombre) normale utilisée par la plupart des méthodes intégrées qui attendent des nombres. Il peut convertir les représentations textuelles d'entiers et de flottants, ainsi que les valeurs non textuelles `true`, `false` et `null`. Les entiers au format décimal et hexadécimal (préfixés par `0x`) sont pris en charge. Les nombres négatifs sont pris en charge (mais pas pour l'hexadécimal). S'il ne peut pas analyser une valeur particulière, il retourne {{JSxRef("NaN")}}. Contrairement aux autres opérateurs arithmétiques, qui fonctionnent à la fois avec des nombres et des [grands entiers](/fr/docs/Web/JavaScript/Reference/Global_Objects/BigInt), l'utilisation de l'opérateur `+` sur des valeurs de grand entier lève une {{JSxRef("TypeError")}}.

## Exemples

### Utiliser avec des nombres

```js
const x = 1;
const y = -1;

console.log(+x);
// 1
console.log(+y);
// -1
```

### Utiliser avec des valeurs qui ne sont pas des nombres

```js-nolint
+true  // 1
+false // 0
+null  // 0
+[]    // 0
+function (val) { return val; } // NaN
+1n    // lève TypeError: Cannot convert BigInt value to number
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
- [Négation unaire (`-`)](/fr/docs/Web/JavaScript/Reference/Operators/Unary_negation)
