---
title: "Intl.Locale : méthode getNumberingSystems()"
short-title: getNumberingSystems()
slug: Web/JavaScript/Reference/Global_Objects/Intl/Locale/getNumberingSystems
l10n:
  sourceCommit: ce52c645165d849cbe3bee97c35ee1ad6877ed8e
---

La méthode **`getNumberingSystems()`** des instances de {{JSxRef("Intl.Locale")}} retourne un tableau contenant un seul identifiant de [système de numération <sup>(angl.)</sup>](https://en.wikipedia.org/wiki/Numeral_system) pour cette locale.

> [!NOTE]
> Dans certaines versions de certains navigateurs, cette méthode était implémentée comme une propriété d'accesseur appelée `numberingSystems`. Cependant, comme elle retourne un nouveau tableau à chaque accès, elle est maintenant implémentée comme une méthode pour éviter la situation où `locale.numberingSystems === locale.numberingSystems` retourne `false`. Consultez le [tableau de compatibilité des navigateurs](#compatibilité_des_navigateurs) pour plus de détails.

## Syntaxe

```js-nolint
getNumberingSystems()
```

### Paramètres

Aucun.

### Valeur de retour

Un tableau contenant une seule chaîne de caractères représentant le système de numération par défaut pour la `Locale`. Si la `Locale` possède déjà une valeur {{JSxRef("Intl/Locale/numberingSystem", "numberingSystem")}} définie, alors le tableau retourné contient cette seule valeur.

Pour une liste des types de systèmes de numération pris en charge, voir [`Intl.supportedValuesOf()`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Intl/supportedValuesOf#types_de_systèmes_de_numération_pris_en_charge).

## Exemples

### Obtenir les systèmes de numération utilisés et pris en charge

Si l'objet `Locale` ne possède pas déjà un `numberingSystem`, `getNumberingSystems()` retourne le système de numération par défaut pour la `Locale` donnée. Pour des exemples de définition explicite d'un `numberingSystem`, voir les [exemples de `numberingSystem`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Intl/Locale/numberingSystem#exemples).

```js
const arEG = new Intl.Locale("ar-EG");
console.log(arEG.getNumberingSystems()); // ["arab"]
```

```js
const ja = new Intl.Locale("ja");
console.log(ja.getNumberingSystems()); // ["latn"]
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- L'objet natif {{JSxRef("Intl.Locale")}}
- La propriété {{JSxRef("Intl.Locale.prototype.numberingSystem")}}
- [Détails du standard Unicode sur les systèmes de numération <sup>(angl.)</sup>](https://github.com/unicode-org/cldr/blob/master/common/supplemental/numberingSystems.xml)
