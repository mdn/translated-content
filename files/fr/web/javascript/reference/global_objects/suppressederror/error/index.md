---
title: "SuppressedError : propriété error"
short-title: error
slug: Web/JavaScript/Reference/Global_Objects/SuppressedError/error
l10n:
  sourceCommit: 9de14917b151f7db567a65d44c2685cea754b12a
---

La propriété de données **`error`** d'une instance de {{JSxRef("SuppressedError")}} contient une référence à l'erreur qui a provoqué la suppression.

## Valeur

N'importe quelle valeur. Comme pour {{JSxRef("Error/cause", "cause")}}, vous ne pouvez pas supposer qu'il s'agit d'une instance de {{JSxRef("Error")}}, même si c'est généralement le cas.

{{js_property_attributes(1, 0, 1)}}

## Exemples

### Utiliser la propriété `error`

```js
try {
  throw new SuppressedError(
    new Error("Nouvelle erreur"),
    new Error("Erreur originale"),
    "Bonjour",
  );
} catch (e) {
  console.log(e.error); // Error: "Nouvelle erreur"
}
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [La prothèse d'émulation (<i lang="en">polyfill</i> en anglais) de `SuppressedError` dans `core-js` <sup>(angl.)</sup>](https://core-js.io/docs/features/ecmascript/explicit-resource-management)
- Le guide [Contrôle du flux et gestion des erreurs](/fr/docs/Web/JavaScript/Guide/Control_flow_and_error_handling)
- L'objet natif {{JSxRef("SuppressedError")}}
- [`Error`&nbsp;: `cause`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Error/cause)
