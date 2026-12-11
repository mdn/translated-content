---
title: "RangeError: precision is out of range"
slug: Web/JavaScript/Reference/Errors/Precision_range
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;precision is out of range&nbsp;» se produit lorsqu'un nombre en dehors de l'intervalle autorisé est passé à `toExponential`, `toFixed` ou `toPrecision`.

## Message

```plain
RangeError: toExponential() argument must be between 0 and 100 (basé sur le moteur V8 & Safari)
RangeError: toFixed() digits argument must be between 0 and 100 (basé sur le moteur V8 & Safari)
RangeError: toPrecision() argument must be between 1 and 100 (basé sur le moteur V8 & Safari)
RangeError: precision -1 out of range (Firefox)
```

## Type d'erreur

{{JSxRef("RangeError")}}.

## Quel est le problème ?

Un argument dont la précision est en dehors de l'intervalle valide a été utilisé pour une de ces méthodes&nbsp;:

- {{JSxRef("Number.prototype.toExponential()")}}, qui exige que les arguments soient compris entre 0 et 100, inclus.
- {{JSxRef("Number.prototype.toFixed()")}}, qui exige que les arguments soient compris entre 0 et 100, inclus.
- {{JSxRef("Number.prototype.toPrecision()")}}, qui exige que les arguments soient compris entre 1 et 100, inclus.

## Exemples

### Cas invalides

```js example-bad
(77.1234).toExponential(-1); // RangeError
(77.1234).toExponential(101); // RangeError

(2.34).toFixed(-100); // RangeError
(2.34).toFixed(1001); // RangeError

(1234.5).toPrecision(-1); // RangeError
(1234.5).toPrecision(101); // RangeError
```

### Cas valides

```js example-good
(77.1234).toExponential(4); // 7.7123e+1
(77.1234).toExponential(2); // 7.71e+1

(2.34).toFixed(1); // 2.3
(2.35).toFixed(1); // 2.4 (notez que cela arrondit vers le haut dans ce cas)

(5.123456).toPrecision(5); // 5.1235
(5.123456).toPrecision(2); // 5.1
(5.123456).toPrecision(1); // 5
```

## Voir aussi

- La méthode {{JSxRef("Number.prototype.toExponential()")}}
- La méthode {{JSxRef("Number.prototype.toFixed()")}}
- La méthode {{JSxRef("Number.prototype.toPrecision()")}}
