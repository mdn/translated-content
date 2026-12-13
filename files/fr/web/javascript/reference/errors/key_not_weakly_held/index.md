---
title: "TypeError: WeakSet key/WeakMap value 'x' must be an object or an unregistered symbol"
slug: Web/JavaScript/Reference/Errors/Key_not_weakly_held
l10n:
  sourceCommit: 17c7ffbf1741f892054e4d210689388d787737ae
---

L'exception JavaScript «&nbsp;WeakSet key (or WeakMap value) 'x' must be an object or an unregistered symbol&nbsp;» se produit lorsqu'une valeur de type invalide est utilisée comme clé dans un {{JSxRef("WeakSet")}} ou comme valeur dans un {{JSxRef("WeakMap")}}.

## Message

```plain
TypeError: Invalid value used as weak map key (basé sur le moteur V8)
TypeError: WeakMap key 1 must be an object or an unregistered symbol (Firefox)
TypeError: WeakMap keys must be objects or non-registered symbols (Safari)

TypeError: Invalid value used in weak set (basé sur le moteur V8)
TypeError: WeakSet value 1 must be an object or an unregistered symbol (Firefox)
TypeError: WeakSet values must be objects or non-registered symbols (Safari)
```

## Type d'erreur

{{JSxRef("TypeError")}}.

## Quel est le problème ?

{{JSxRef("WeakSet")}} et {{JSxRef("WeakMap")}} exigent que les clés puissent être _collectées par le ramasse-miettes_. Seuls les objets et les symboles non enregistrés (c'est-à-dire les [symboles](/fr/docs/Web/JavaScript/Reference/Global_Objects/Symbol) non retournés par {{JSxRef("Symbol.for()")}}) sont valides. Pour plus d'informations, voir [Gestion de la mémoire](/fr/docs/Web/JavaScript/Guide/Memory_management#weakmaps_et_weaksets). Si vous souhaitez ajouter des clés qui sont des chaînes de caractères, des nombres ou d'autres valeurs primitives, vous devez les stocker dans un `Set` ou un `Map` classique à la place.

## Exemples

### Cas invalides

```js example-bad
new WeakSet().add(1); // TypeError
new WeakMap().set(1, {}); // TypeError
new WeakSet([1]); // TypeError
new WeakMap([[1, {}]]); // TypeError
```

### Cas valides

```js example-good
new WeakSet().add({}); // OK
new WeakMap().set({}, 1); // OK

new Set([1]); // OK
new Map([[1, {}]]); // OK
```

## Voir aussi

- [La gestion de la mémoire](/fr/docs/Web/JavaScript/Guide/Memory_management)
- L'objet natif {{JSxRef("WeakSet")}}
- L'objet natif {{JSxRef("WeakMap")}}
- L'objet natif {{JSxRef("Set")}}
- L'objet natif {{JSxRef("Map")}}
