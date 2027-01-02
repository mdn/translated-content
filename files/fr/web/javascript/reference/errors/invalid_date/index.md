---
title: "RangeError: invalid date"
slug: Web/JavaScript/Reference/Errors/Invalid_date
l10n:
  sourceCommit: 7d4628c5144f459ddb081a3e58d0e56f0c2db673
---

L'exception JavaScript «&nbsp;invalid date&nbsp;» se produit lorsqu'une tentative de conversion d'une date invalide en chaîne de caractères ISO est effectuée.

## Message

```plain
RangeError: Invalid time value (basé sur le moteur V8)
RangeError: invalid date (Firefox)
RangeError: Invalid Date (Safari)
```

## Type d'erreur

{{JSxRef("RangeError")}}.

## Quel est le problème ?

Vous essayez de convertir une [date invalide](/fr/docs/Web/JavaScript/Reference/Global_Objects/Date#lepoch_les_horodatages_et_la_date_invalide) en chaîne de caractères ISO en appelant la méthode {{JSxRef("Date/toISOString", "toISOString()")}}.

Une _date invalide_ est produite lorsque vous tentez d'analyser une chaîne de caractères de date invalide ou de définir un horodatage en dehors des limites. Les dates invalides provoquent généralement le retour de {{JSxRef("NaN")}} ou d'autres valeurs spéciales pour toutes les méthodes de date. Cependant, ces dates n'ont pas de représentations valides en chaîne de caractères ISO, donc une erreur est levée lorsque vous tentez de le faire.

> [!NOTE]
> {{JSxRef("Date/toJSON", "toJSON()")}} ne lève pas cette erreur. Elle vérifie si la date est finie avant de la formater, et retourne `null` pour une date invalide au lieu d'appeler `toISOString()`. {{JSxRef("JSON.stringify()")}}, qui appelle `toJSON()`, sérialise donc une date invalide en `null` plutôt que de lever une exception.

## Exemples

### Cas invalides

```js example-bad
const invalide = new Date("rien");
invalide.toISOString(); // RangeError: invalid date
```

Cependant, la plupart des autres méthodes retournent des valeurs spéciales&nbsp;:

```js example-bad
invalide.toString(); // "Invalid Date"
invalide.getDate(); // NaN
invalide.toJSON(); // null
JSON.stringify({ date: invalide }); // '{"date":null}'
```

Pour plus de détails, consulter la documentation sur {{JSxRef("Date.parse()")}}.

### Cas valides

```js example-good
new Date("05 October 2011 14:48 UTC").toISOString(); // "2011-10-05T14:48:00.000Z"
new Date(1317826080).toISOString(); // "2011-10-05T14:48:00.000Z"
```

## Voir aussi

- L'objet natif {{JSxRef("Date")}}
- La méthode {{JSxRef("Date.prototype.parse()")}}
- La méthode {{JSxRef("Date.prototype.toISOString()")}}
