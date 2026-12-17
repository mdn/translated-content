---
title: "Intl.Locale : méthode getWeekInfo()"
short-title: getWeekInfo()
slug: Web/JavaScript/Reference/Global_Objects/Intl/Locale/getWeekInfo
l10n:
  sourceCommit: ce52c645165d849cbe3bee97c35ee1ad6877ed8e
---

La méthode **`getWeekInfo()`** des instances de {{JSxRef("Intl.Locale")}} retourne des informations sur la semaine pour la locale, telles que le premier jour de la semaine et les jours de week-end.

> [!NOTE]
> Dans certaines versions de certains navigateurs, cette méthode était implémentée en tant que propriété d'accès appelée `weekInfo`. Cependant, comme elle retourne un nouvel objet à chaque accès, elle est maintenant implémentée en tant que méthode pour éviter la situation où `locale.weekInfo === locale.weekInfo` retourne `false`. Consultez le [tableau de compatibilité des navigateurs](#compatibilité_des_navigateurs) pour plus de détails.

## Syntaxe

```js-nolint
getWeekInfo()
```

### Paramètres

Aucun.

### Valeur de retour

Un objet représentant les informations sur la semaine associées aux données de la locale définies dans les [éléments de semaine de l'UTS 35 <sup>(angl.)</sup>](https://www.unicode.org/reports/tr35/tr35-dates.html#Date_Patterns_Week_Elements), selon ses [préférences régionales](/fr/docs/Web/JavaScript/Reference/Global_Objects/Intl/Locale#préférences_régionales). Il possède les propriétés suivantes&nbsp;:

- `firstDay`
  - : Un entier compris entre 1 (lundi) et 7 (dimanche) indiquant le premier jour de la semaine pour la locale. Couramment 1, 5, 6 ou 7. Si la `Locale` possède déjà une valeur {{JSxRef("Intl/Locale/firstDayOfWeek", "firstDayOfWeek")}} définie, alors `firstDay` correspond au même jour représenté sous forme de nombre.
- `weekend`
  - : Un tableau d'entiers compris entre 1 et 7 indiquant les jours de week-end pour la locale. C'est généralement continu, car l'UTS 35 stocke `weekendStart` et `weekendEnd` à la place.
- `minimalDays` {{Deprecated_Inline}} {{Non-standard_Inline}}
  - : Un entier compris entre 1 et 7 (couramment 1 et 4) indiquant le nombre minimal de jours requis dans la première semaine d'un mois ou d'une année, pour les calculs de semaine de l'année ou de semaine du mois (par exemple, la 20e semaine de l'année). Par exemple, dans le calendrier [ISO 8601](https://fr.wikipedia.org/wiki/ISO_8601), la première semaine d'une année doit comporter au moins 4 jours dans cette année, donc si le 1er janvier est un vendredi, samedi ou dimanche, il est numéroté comme faisant partie de la dernière semaine de l'année précédente.

    > [!NOTE]
    > Cette propriété a été supprimée de la spécification et est en cours de suppression des navigateurs, car les utilisateur·ice·s s'attendent généralement à ce que les règles ISO soient appliquées indépendamment de la locale.

## Exemples

### Obtenir les informations sur la semaine

La méthode `getWeekInfo()` retourne les informations sur la semaine pour une `Locale` donnée. Pour des exemples de définition explicite de `firstDayOfWeek`, voir les [exemples de `firstDayOfWeek`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Intl/Locale/firstDayOfWeek#examples).

```js
const he = new Intl.Locale("he"); // Hébreu (Israël)
console.log(he.getWeekInfo()); // { firstDay: 7, weekend: [5, 6] }

const af = new Intl.Locale("af"); // Afrikaans (Afrique du Sud)
console.log(af.getWeekInfo()); // { firstDay: 7, weekend: [6, 7] }

const enGB = new Intl.Locale("en-GB"); // Anglais (Royaume-Uni)
console.log(enGB.getWeekInfo()); // { firstDay: 1, weekend: [6, 7] }

const arAF = new Intl.Locale("ar-AF"); // Arabe (Afghanistan)
console.log(arAF.getWeekInfo()); // { firstDay: 6, weekend: [4, 5] }

const dvMV = new Intl.Locale("dv-MV"); // Divehi (Maldives)
console.log(dvMV.getWeekInfo()); // { firstDay: 5, weekend: [6, 7] }
```

### Surcharger la région

Les sous-balises d'extension `rg` et `sd` modifient les [préférences régionales](/fr/docs/Web/JavaScript/Reference/Global_Objects/Intl/Locale#préférences_régionales), ce qui peut entraîner le retour d'informations sur la semaine différentes alors que le nom de base reste le même.

```js
const enUS = new Intl.Locale("en-US");
console.log(enUS.getWeekInfo()); // { firstDay: 7, weekend: [6, 7] }

const enUSInUK = new Intl.Locale("en-US-u-rg-gbzzzz");
console.log(enUSInUK.getWeekInfo()); // { firstDay: 1, weekend: [6, 7] }

const enScot = new Intl.Locale("en-u-sd-gbsct");
console.log(enScot.getWeekInfo()); // { firstDay: 1, weekend: [6, 7] }
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- L'objet natif {{JSxRef("Intl.Locale")}}
