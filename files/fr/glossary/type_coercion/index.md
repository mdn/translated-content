---
title: Contrainte de type
slug: Glossary/Type_coercion
l10n:
  sourceCommit: 2547f622337d6cbf8c3794776b17ed377d6aad57
---

La _contrainte de type_ (<i lang="en">type coercion</i> en anglais) est la conversion automatique ou implicite de valeurs d'un type de données à un autre (par exemple&nbsp;: de chaîne de caractères à nombre). La _{{Glossary("type conversion", "conversion de type")}}_ est similaire à la _conversion de type_ puisque les deux convertissent des valeurs d'un type de données à un autre. La différence fondamentale entre elles est que la _contrainte de type_ est implicite alors que la _conversion _de type_ peut être implicite ou explicite.

## Exemples

```js
const valeur1 = "5";
const valeur2 = 9;
let somme = valeur1 + valeur2;

console.log(somme);
```

Dans l'exemple ci-dessus, Javascript a _contraint_ le nombre `9` en une string, et a concaténé les deux valeurs, ce qui donne comme résultat la string `59`. JavaScript a le choix entre une string et un nombre et a décidé d'utiliser une string.

Le compilateur peut contraindre le `5` en un nombre et retourner la somme de `14`, mais ce n'est pas ce qu'il a fait. Pour pouvoir retourner `14`, il faut explicitement convertir le 5 en un nombre grâce à la méthode {{JSxRef("Number()")}}&nbsp;

```js
somme = Number(valeur1) + valeur2;
```

## Voir aussi

- Termes associés du glossaire&nbsp;:
  - {{Glossary("Type")}}
  - {{Glossary("Type conversion", "Conversion de type")}}
- [Conversion de type](https://fr.wikipedia.org/wiki/Conversion_de_type) sur Wikipédia
