---
title: export
slug: Web/JavaScript/Reference/Statements/export
l10n:
  sourceCommit: 439a8c053d3b2d4f3af60c06f567418eb8fc2f9a
---

La déclaration **`export`** est utilisée pour exporter des valeurs depuis un module JavaScript. Les valeurs exportées peuvent ensuite être importées dans d'autres programmes avec la déclaration {{JSxRef("Statements/import", "import")}} ou [l'import dynamique](/fr/docs/Web/JavaScript/Reference/Operators/import). La valeur d'une liaison importée est susceptible de changer dans le module qui l'exporte — lorsqu'un module met à jour la valeur d'une liaison qu'il exporte, la mise à jour est visible dans sa valeur importée.

Pour utiliser la déclaration `export` dans un fichier source, le fichier doit être interprété par le moteur d'exécution comme un [module](/fr/docs/Web/JavaScript/Guide/Modules). Dans HTML, cela se fait en ajoutant `type="module"` à la balise {{HTMLElement("script")}}, ou en étant importé par un autre module. Les modules sont automatiquement interprétés en [mode strict](/fr/docs/Web/JavaScript/Reference/Strict_mode).

## Syntaxe

```js-nolint
// Exports de déclaration
export let name1, name2/*, … */; // également pour var
export const name1 = 1, name2 = 2/*, … */; // également pour var, let
export function functionName() { /* … */ }
export class ClassName { /* … */ }
export function* generatorFunctionName() { /* … */ }
export const { name1, name2: truc } = o;
export const [ name1, name2 ] = array;

// Exports de liste
export { name1, /* …, */ nameN };
export { variable1 as name1, variable2 as name2, /* …, */ nameN };
export { variable1 as "nom de chaîne de caractère" };
export { name1 as default /*, … */ };

// Exports par défaut
export default expression;
export default function functionName() { /* … */ }
export default class ClassName { /* … */ }
export default function* generatorFunctionName() { /* … */ }
export default function () { /* … */ }
export default class { /* … */ }
export default function* () { /* … */ }

// Agrégation de modules
export * from "nom-module";
export * as name1 from "nom-module";
export { name1, /* …, */ nameN } from "nom-module";
export { import1 as name1, import2 as name2, /* …, */ nameN } from "nom-module";
export { default, /* …, */ } from "nom-module";
export { default as name1 } from "nom-module";
```

- `nameN`
  - : L'identifiant à exporter (afin qu'il puisse être importé avec {{JSxRef("Statements/import", "import")}} dans un autre script). Si vous utilisez un alias avec `as`, le nom réellement exporté peut être défini sous forme de chaîne de caractères, qui peut ne pas être un identifiant valide.

## Description

Chaque module peut avoir deux types différents d'exportation, _export nommé_ et _export par défaut_. Vous pouvez avoir plusieurs exports nommés par module mais seulement un export par défaut. Chaque type correspond à l'une des syntaxes ci-dessus.

Les exports nommés&nbsp;:

```js
// export de fonctionnalités déclarées ailleurs
export { maFonction2, maVariable2 };

// export de fonctionnalités individuelles (peut exporter var, let,
// const, function, class)
export let maVariable = Math.sqrt(2);
export function maFonction() {
  // …
}
```

Après le mot-clé `export`, vous pouvez utiliser les déclarations `let`, `const` et `var`, ainsi que les déclarations de fonction ou de classe. Vous pouvez également utiliser la syntaxe `export { nom1, nom2 }` pour exporter une liste de noms déclarés ailleurs. Notez que `export {}` n'exporte pas un objet vide — c'est une déclaration sans effet qui n'exporte rien (une liste de noms vide).

Vous ne pouvez pas utiliser `export` sur une déclaration {{JSxRef("using")}} ou {{JSxRef("Statements/await_using", "await using")}}. Vous pouvez, en revanche, exporter une variable qui a été déclarée ailleurs en utilisant `using` ou `await using`. Cela reste fortement déconseillé, car la variable est disposée dès que le module a fini de s'exécuter, ce qui fait que tous les importateurs reçoivent une valeur déjà disposée.

```js-nolint example-bad
export using resource1 = getResource(); // SyntaxError

// Autorisé par la syntaxe mais déconseillé
using resource2 = getResource();
export { resource2 };
```

Les déclarations d'exportation ne sont pas envoyées aux règles de la [zone morte temporaire](/fr/docs/Web/JavaScript/Reference/Statements/let#zone_morte_temporaire_tdz). Vous pouvez déclarer que le module exporte `X` avant que le nom `X` lui-même ne soit déclaré.

```js
export { x };
const x = 1;
// Ça fonctionne, parce que `export` n'est qu'une déclaration, mais
// n'utilise pas la valeur de `x`.
```

Exports par défaut&nbsp;:

```js
// export une liaison déclarée ailleurs comme valeur par défaut
export { maFonction as default };
// export la valeur actuelle de maFonction comme valeur par défaut
export default maFonction;

// export des fonctionnalités individuelles comme valeur par défaut
export default function () { /* … */ }
export default class { /* … */ }
```

`export { maFonction as default }` exporte une liaison dynamique, tandis que `export default maFonction` évalue `maFonction` et exporte sa valeur à ce moment-là. Une réaffectation ultérieure de `maFonction` ne met à jour l'export par défaut que dans la première forme.

> [!NOTE]
> Les noms des déclarations d'export doivent être distincts les uns des autres. Avoir des exports avec des noms en double ou utiliser plus d'un export `default` lève une {{JSxRef("SyntaxError")}} et empêche le module d'être [évalué](/fr/docs/Web/JavaScript/Guide/Modules/Module_graph#évaluer_les_modules).

La syntaxe `export default` permet n'importe quelle expression.

```js
export default 1 + 1;
```

Dans le cas particulier des fonctions et des classes, elles sont exportées comme _déclarations_, et non comme expressions, et ces déclarations peuvent être anonymes. Cela signifie que les fonctions sont remontées.

```js
// Ça fonctionne parce que `toto` est une déclaration de fonction,
// et non une expression de fonction
toto();

export default function toto() {
  console.log("Salut");
}

// C'est toujours techniquement une déclaration, mais il est permis
// qu'elle soit anonyme
export default function () {
  console.log("Salut");
}
```

Les exports nommés sont utiles lorsque vous devez exporter plusieurs valeurs. Lors de l'importation de ce module, les exports nommés doivent être référencés par le même nom exact (en les renommant éventuellement avec `as`), mais l'export par défaut peut être importé avec n'importe quel nom. Par exemple&nbsp;:

```js
// -- test.js --
const k = 12;
export default k;
```

```js
// un autre fichier
import m from "./test.js"; // notez que nous avons la liberté d'utiliser import m au lieu de import k, car k est l'export par défaut

console.log(m); // 12
```

Vous pouvez également renommer les exports nommés pour éviter les conflits de noms&nbsp;:

```js
export { maFonction as fonction1, maVariable as variable };
```

Vous pouvez renommer un nom en quelque chose qui n'est pas un identifiant valide en utilisant un littéral de chaîne de caractères. Par exemple&nbsp;:

```js
export { maFonction as "ma-fonction" };
```

### Ré-exportation / Agrégation

Un module peut également «&nbsp;relayer&nbsp;» les valeurs exportées par d'autres modules sans avoir à écrire deux instructions import/export séparées. C'est souvent utile lors de la création d'un module unique concentrant divers exports provenant de différents modules (souvent appelé un «&nbsp;module baril&nbsp;»).

Cela peut être réalisé avec la syntaxe «&nbsp;export from&nbsp;»&nbsp;:

```js
export { default as fonction1, fonction2 } from "truc.js";
```

Ce qui est comparable à une combinaison d'import et d'export, sauf que `fonction1` et `fonction2` ne deviennent pas disponibles à l'intérieur du module courant&nbsp;:

```js
import { default as fonction1, fonction2 } from "truc.js";

export { fonction1, fonction2 };
```

La plupart des syntaxes «&nbsp;import from&nbsp;» ont des équivalents «&nbsp;export from&nbsp;».

```js
export { x } from "mod";
export { x as v } from "mod";
export * as ns from "mod";
```

Il existe également `export * from "mod"`, bien qu'il n'y ait pas de `import * from "mod"`. Cela ré-exporte toutes les **exports nommés** de `mod` en tant qu'exports nommés du module courant, mais l'export par défaut de `mod` n'est pas ré-exporté. Si deux instructions d'exportation générique ré-exportent implicitement le même nom à partir de liaisons différentes, le nom est ambigu et est omis de l'espace de noms du module. Si les deux résolvent la même liaison, il n'y a pas d'ambiguïté. Un export explicite de ce nom prend le pas sur les exports génériques.

```js
// -- mod1.js --
export const a = 1;

// -- mod2.js --
export const a = 3;

// -- barrel.js --
export * from "./mod1.js";
export * from "./mod2.js";

// -- main.js --
import * as ns from "./barrel.js";

console.log(ns.a); // undefined
```

Tenter d'importer directement le nom ambigu lève une erreur de syntaxe lors de la [liaison](/fr/docs/Web/JavaScript/Guide/Modules/Module_graph#lier_les_modules), avant le début de l'évaluation.

```js
import { a } from "./barrel.js";
// SyntaxError: The requested module './barrel.js' contains conflicting star exports for name 'a'
```

Ce qui suit est syntaxiquement invalide malgré son équivalent en import&nbsp;:

```js-nolint example-bad
export DefaultExport from "truc.js"; // Invalide
```

> [!NOTE]
> En raison de l'absence de cette syntaxe, [`import source`](/fr/docs/Web/JavaScript/Reference/Statements/import/source) n'a également pas de pendant pour la ré-exportation.

La manière correcte de procéder est de renommer l'export&nbsp;:

```js
export { default as ExportParDefaut } from "truc.js";
```

La syntaxe «&nbsp;export from&nbsp;» permet d'omettre le mot-clé `as`, ce qui fait que l'export par défaut est toujours ré-exporté en tant qu'export par défaut.

```js
export { default, fonction2 } from "truc.js";
```

`export from` prend en charge toutes les fonctionnalités que `import` prend en charge — par exemple, [les attributs d'importation](/fr/docs/Web/JavaScript/Reference/Statements/import/with)&nbsp;:

```js
export { default } from "./data.json" with { type: "json" };
```

> [!NOTE]
> La déclaration [`import defer * as ns`](/fr/docs/Web/JavaScript/Reference/Statements/import/defer) n'a pas de pendant pour la ré-exportation, malgré le fait que `import * as ns` en ait un. Les ré-exports différés sont en cours de développement dans une [proposition séparée <sup>(angl.)</sup>](https://github.com/tc39/proposal-deferred-reexports), car ils peuvent également éviter de [charger](/fr/docs/Web/JavaScript/Guide/Modules/Module_graph#charger_le_graphe) des modules inutilisés, ce qui nécessite une sémantique d'élimination du code mort supplémentaire. Vous pouvez à la place [importer et exporter en deux instructions séparées](/fr/docs/Web/JavaScript/Reference/Statements/import/defer#exporter_un_espace_de_noms_différé), bien que cela charge immédiatement le module.

## Exemples

### Utiliser des exports nommés

```js
// -- mon-module.js --
function cube(x) {
  return x * x * x;
}

const toto = Math.PI + Math.SQRT2;

const graph = {
  options: {
    color: "white",
    thickness: "2px",
  },
  dessiner() {
    console.log("Depuis la fonction de dessin du graphe");
  },
};

export { cube, toto, graph };
```

Ensuite, dans le module de niveau supérieur inclus dans votre page HTML, nous pouvons avoir&nbsp;:

```js
import { cube, toto, graph } from "./mon-module.js";

graph.options = {
  color: "blue",
  thickness: "3px",
};

graph.dessiner(); // Journalise "Depuis la fonction de dessin du graphe"
console.log(cube(3)); // 27
console.log(toto); // 4.555806215962888
```

Il est important de noter ce qui suit&nbsp;:

- Vous devez inclure ce script dans votre HTML avec un élément HTML {{HTMLElement("script")}} de `type="module"`, afin qu'il soit reconnu comme un module et traité correctement.
- Vous ne pouvez pas exécuter des modules JS avec une URL `file://` — vous obtenez des erreurs [CORS](/fr/docs/Web/HTTP/Guides/CORS). Vous devez les exécuter avec un serveur HTTP.

### Utiliser `export default`

Si nous voulons exporter une seule valeur représentant un module entier, nous pouvons utiliser un export par défaut&nbsp;:

```js
// -- cube.js --

export default function cube(x) {
  return x * x * x;
}
```

Ensuite, dans un autre script, il est simple d'importer l'export par défaut&nbsp;:

```js
import cube from "./cube.js";

console.log(cube(3)); // 27
```

### Utiliser `export from`

Prenons un exemple où nous avons la hiérarchie suivante&nbsp;:

- `moduleEnfant1.js`&nbsp;: exporte `maFonction` et `maVariable`
- `moduleEnfant2.js`&nbsp;: exporte `MaClasse`
- `moduleParent.js`&nbsp;: agit comme un agrégateur (et ne fait rien d'autre)
- le module de niveau supérieur&nbsp;: consomme les exports de `moduleParent.js`

Voici à quoi cela ressemble en utilisant des extraits de code&nbsp;:

```js
// -- moduleEnfant1.js --
function maFonction() {
  console.log("Bonjour !");
}
const maVariable = 1;
export { maFonction, maVariable };
```

```js
// -- moduleEnfant2.js --
class MaClasse {
  constructor(x) {
    this.x = x;
  }
}

export { MaClasse };
```

```js
// -- moduleParent.js --
// Se contente d'agréger les exports de moduleEnfant1 et moduleEnfant2
// pour les réexporter
export { maFonction, maVariable } from "./moduleEnfant1.js";
export { MaClasse } from "./moduleEnfant2.js";
```

```js
// -- module de niveau supérieur --
// Nous pouvons consommer les exports d'un seul module puisque
// moduleParent les a « collectés »/« empaquetés » dans une seule source
import { maFonction, maVariable, MaClasse } from "./moduleParent.js";
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- La déclaration statique {{JSxRef("Statements/import", "import")}}
- Le guide [des modules JavaScript](/fr/docs/Web/JavaScript/Guide/Modules)
- [ES6 en profondeur&nbsp;: les modules <sup>(angl.)</sup>](https://hacks.mozilla.org/2015/08/es6-in-depth-modules/) sur hacks.mozilla.org (2015)
- [Les modules ES&nbsp;: une plongée illustrée <sup>(angl.)</sup>](https://hacks.mozilla.org/2018/03/es-modules-a-cartoon-deep-dive/) sur hacks.mozilla.org (2018)
