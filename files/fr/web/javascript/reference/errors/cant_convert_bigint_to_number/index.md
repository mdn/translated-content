---
title: "TypeError: can't convert BigInt to number"
slug: Web/JavaScript/Reference/Errors/Cant_convert_BigInt_to_number
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;can't convert BigInt to number&nbsp;» se produit lorsqu'une opération arithmétique porte sur un mélange de valeurs {{JSxRef("BigInt")}} et {{JSxRef("Number")}}.

## Message

```plain
TypeError: Cannot convert a BigInt value to a number (basé sur le moteur V8)
TypeError: Cannot mix BigInt and other types, use explicit conversions (basé sur le moteur V8)
TypeError: BigInts have no unsigned right shift, use >> instead (basé sur le moteur V8)
TypeError: can't convert BigInt to number (Firefox)
TypeError: Conversion from 'BigInt' to 'number' is not allowed. (Safari)
TypeError: Invalid mix of BigInt and other type in addition/multiplication/…. (Safari)
TypeError: BigInt does not support >>> operator (Safari)
```

## Type d'erreur

{{JSxRef("TypeError")}}.

## Quel est le problème ?

Les deux opérandes d'un opérateur arithmétique doivent tous les deux être des grands entiers ou tous les deux être des nombres. Si une opération porte sur un mélange des deux, on ne sait pas si le résultat doit être un grand entier ou un nombre, car les deux cas causent une perte de précision.

L'erreur se produit également lorsqu'un grand entier est implicitement converti en nombre par le processus de [conversion en nombre](/fr/docs/Web/JavaScript/Reference/Global_Objects/Number#conversion_en_nombre). Par exemple, si un grand entier est passé à une méthode intégrée qui attend un nombre.

L'erreur se produit également lorsque [l'opérateur de décalage non signé à droite (`>>>`)](/fr/docs/Web/JavaScript/Reference/Operators/Unsigned_right_shift) est utilisé entre deux valeurs `BigInt`. Dans Firefox, le message est le même&nbsp;: «&nbsp;can't convert BigInt to number&nbsp;».

## Exemples

### Mélanger des nombres et des grands entiers dans des opérations

```js example-bad
const somme = 1n + 1;
// TypeError: can't convert BigInt to number
```

À la place, convertissez explicitement l'un des deux opérandes en grand entier ou en nombre.

```js example-good
const somme = 1n + BigInt(1);
const somme2 = Number(1n) + 1;
```

### Utiliser un décalage à droite non signé sur des grands entiers

```js example-bad
const a = 4n >>> 2n;
// TypeError: can't convert BigInt to number
```

Utilisez un décalage à droite normal à la place.

```js example-good
const a = 4n >> 2n;
```

## Voir aussi

- L'objet natif {{JSxRef("BigInt")}}
