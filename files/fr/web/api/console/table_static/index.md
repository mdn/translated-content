---
title: "console : méthode statique table()"
short-title: table()
slug: Web/API/console/table_static
l10n:
  sourceCommit: bcc977bc3e79a87edd64cd9ef977b515f63daa2c
---

{{APIRef("Console API")}}{{AvailableInWorkers}}

La méthode statique **`console.table()`** affiche des données tabulaires sous forme de tableau.

## Syntaxe

```js-nolint
console.table(data)
console.table(data, columns)
```

### Paramètres

- `data`
  - : La donnée à afficher. Cela doit être soit un tableau, soit un objet. Chaque élément du tableau, ou propriété de l'objet, est représenté par une ligne dans le tableau. La première colonne du tableau est intitulée `(index)` et ses valeurs sont les indices du tableau ou les noms des propriétés.

    Si les éléments du tableau, ou les propriétés de l'objet, sont eux-mêmes des tableaux ou des objets, alors leurs éléments ou propriétés sont énumérés dans la ligne, un par colonne.

    Notez que dans Firefox, `console.table()` est limité à l'affichage de 1000 lignes, y compris la ligne d'en-tête.

- `columns` {{Optional_Inline}}
  - : Un tableau qui peut être utilisé pour restreindre les colonnes affichées dans le tableau. Il contient des indices, si chaque entrée de `data` est un tableau, ou des noms de propriétés, si chaque entrée de `data` est un objet. Le tableau résultant inclut alors uniquement les colonnes pour les éléments correspondant aux indices ou noms donnés.

### Valeur de retour

Aucune ({{JSxRef("undefined")}}).

## Exemples

<!-- cSpell:ignore prenom nomFamille pere mere tyrone janet cruz -->

### Collections de données primitives

L'argument `data` peut être un tableau ou un objet.

```js
// un tableau de chaînes de caractères

console.table(["pommes", "oranges", "bananes"]);
```

| (index) | Valeurs   |
| ------- | --------- |
| 0       | 'pommes'  |
| 1       | 'oranges' |
| 2       | 'bananes' |

```js
// un objet dont les propriétés sont des chaînes de caractères

function Personne(prenom, nomFamille) {
  this.prenom = prenom;
  this.nomFamille = nomFamille;
}

const moi = new Personne("Jean", "Biche");

console.table(moi);
```

| (index)    | Valeurs |
| ---------- | ------- |
| prenom     | 'Jean'  |
| nomFamille | 'Biche' |

### Collections de données composites

Si les éléments d'un tableau ou les propriétés d'un objet sont eux-mêmes des tableaux ou des objets, alors ces éléments ou propriétés sont énumérés dans chaque rangée, avec un élément par colonne&nbsp;:

```js
// un tableau de tableaux

const personnes = [
  ["Tyrone", "Dupont"],
  ["Janet", "Martin"],
  ["Maria", "Cruz"],
];
console.table(personnes);
```

| (index) | 0        | 1        |
| ------- | -------- | -------- |
| 0       | 'Tyrone' | 'Dupont' |
| 1       | 'Janet'  | 'Martin' |
| 2       | 'Maria'  | 'Cruz'   |

```js
// un tableau d'objets

function Personne(prenom, nomFamille) {
  this.prenom = prenom;
  this.nomFamille = nomFamille;
}

const tyrone = new Personne("Tyrone", "Dupont");
const janet = new Personne("Janet", "Martin");
const maria = new Personne("Maria", "Cruz");

console.table([tyrone, janet, maria]);
```

Notez que si le tableau contient des objets, alors les colonnes sont nommées avec les noms des propriétés.

| (index) | prenom   | nomFamille |
| ------- | -------- | ---------- |
| 0       | 'Tyrone' | 'Dupont'   |
| 1       | 'Janet'  | 'Martin'   |
| 2       | 'Maria'  | 'Cruz'     |

```js
// un objet contenant des propriétés qui sont des objets

const famille = {};

famille.mere = new Personne("Janet", "Dupont");
famille.pere = new Personne("Tyrone", "Dupont");
famille.fille = new Personne("Maria", "Dupont");

console.table(famille);
```

| (index) | prenom   | nomFamille |
| ------- | -------- | ---------- |
| fille   | 'Maria'  | 'Dupont'   |
| pere    | 'Tyrone' | 'Dupont'   |
| mere    | 'Janet'  | 'Dupont'   |

### Restreindre les colonnes affichées

Par défaut, `console.table()` liste tous les éléments pour chaque ligne. Vous pouvez utiliser le paramètre facultatif `columns` pour sélectionner un sous-ensemble de colonnes à afficher&nbsp;:

```js
// un tableau d'objets, affichant seulement prenom

function Personne(prenom, nomFamille) {
  this.prenom = prenom;
  this.nomFamille = nomFamille;
}

const tyrone = new Personne("Tyrone", "Dupont");
const janet = new Personne("Janet", "Martin");
const maria = new Personne("Maria", "Cruz");

console.table([tyrone, janet, maria], ["prenom"]);
```

| (index) | prenom   |
| ------- | -------- |
| 0       | 'Tyrone' |
| 1       | 'Janet'  |
| 2       | 'Maria'  |

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [La documentation de Microsoft Edge pour `console.table()` <sup>(angl.)</sup>](https://learn.microsoft.com/en-us/microsoft-edge/devtools/console/api#table)
- [La documentation de Node.js pour `console.table()` <sup>(angl.)</sup>](https://nodejs.org/docs/latest/api/console.html#consoletabletabulardata-properties)
- [La documentation de Google Chrome pour `console.table()` <sup>(angl.)</sup>](https://developer.chrome.com/docs/devtools/console/api/#table)
