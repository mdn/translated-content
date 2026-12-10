---
title: "TypeError: BigInt value can't be serialized in JSON"
slug: Web/JavaScript/Reference/Errors/BigInt_not_serializable
l10n:
  sourceCommit: 4026c18a22b6ceb24e69adf4851de13af8fab92d
---

L'exception JavaScript «&nbsp;BigInt value can't be serialized in JSON&nbsp;» se produit lorsqu'une valeur {{JSxRef("BigInt")}} est rencontrée dans {{JSxRef("JSON.stringify()")}} sans méthode de sérialisation personnalisée fournie.

## Message

```plain
TypeError: Do not know how to serialize a BigInt (basé sur le moteur V8)
TypeError: BigInt value can't be serialized in JSON (Firefox)
TypeError: JSON.stringify cannot serialize BigInt. (Safari)
```

## Type d'erreur

{{JSxRef("TypeError")}}.

## Quel est le problème ?

Vous essayez de sérialiser un grand entier en utilisant `JSON.stringify`, qui ne prend pas en charge les grands entiers par défaut. Parfois, la sérialisation JSON se produit implicitement dans les bibliothèques, dans le cadre de la sérialisation des données. Par exemple, l'envoi de données au serveur, leur stockage dans un stockage externe ou leur transfert entre fils d'exécution nécessite tous une sérialisation, qui est souvent effectuée à l'aide de JSON.

Il existe plusieurs façons de gérer ce problème&nbsp;:

- Si vous pouvez altérer la source de données, évitez d'utiliser des grands entiers et convertissez-les d'abord en nombre (ce qui peut entraîner une perte de précision pour les grands nombres).
- Si vous pouvez altérer le processus de sérialisation, passez une fonction de remplacement à `JSON.stringify` qui convertit les grands entiers en chaînes de caractères ou en nombres.
- Vous pouvez également fournir une méthode `BigInt.prototype.toJSON` globalement qui est appelée chaque fois qu'une valeur de grand entier est sérialisée en JSON.

Pour plus d'informations sur les différents compromis, voir [la référence BigInt](/fr/docs/Web/JavaScript/Reference/Global_Objects/BigInt#utilisation_avec_json).

## Exemples

### Fournir une méthode de sérialisation personnalisée

Par défaut, les grands entiers ne peuvent pas être convertis en JSON&nbsp;:

```js example-bad
const donnee = { a: 1n };
JSON.stringify(donnee);
// TypeError: BigInt value can't be serialized in JSON
```

Supposons que vous souhaitez que le JSON contienne une valeur numérique, voici quelques approches qui fonctionnent&nbsp;:

- Convertir le grand entier en nombre avant de le sérialiser&nbsp;:

  ```js
  const donnee = { a: 1n };
  JSON.stringify({ ...donnee, a: Number(donnee.a) });
  // '{"a":1}'
  ```

- Fournir une fonction de remplacement qui convertit les grands entiers en nombres ou en [objets JSON bruts](/fr/docs/Web/JavaScript/Reference/Global_Objects/JSON/rawJSON)&nbsp;:

  ```js
  const donnee = { a: 1n };
  JSON.stringify(donnee, (cle, valeur) =>
    typeof valeur === "bigint" ? Number(valeur) : valeur,
  );
  // '{"a":1}'
  ```

  ```js
  const donnee = { a: 1n };
  JSON.stringify(donnee, (cle, valeur) =>
    typeof valeur === "bigint" ? JSON.rawJSON(valeur.toString()) : valeur,
  );
  // '{"a":1}'
  ```

- Fournir une méthode `BigInt.prototype.toJSON` qui est appelée chaque fois qu'une valeur de grand entier est sérialisée en JSON&nbsp;:

  ```js
  BigInt.prototype.toJSON = function () {
    return Number(this);
  };
  const donnee = { a: 1n };
  JSON.stringify(donnee);
  // '{"a":1}'
  ```

  ```js
  BigInt.prototype.toJSON = function () {
    return JSON.rawJSON(this.toString());
  };
  const donnee = { a: 1n };
  JSON.stringify(donnee);
  // '{"a":1}'
  ```

## Voir aussi

- L'objet natif {{JSxRef("BigInt")}}
- La méthode statique {{JSxRef("JSON.stringify()")}}
- La méthode statique {{JSxRef("JSON.rawJSON()")}}
