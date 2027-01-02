---
title: import.meta
slug: Web/JavaScript/Reference/Operators/import.meta
l10n:
  sourceCommit: 5d53607e3645a456fce6564424823169157b74b1
---

L'objet **`import.meta`** est une méta-propriété qui expose des métadonnées d'un module JavaScript spécifiques au contexte. Cet objet contient des informations à propos du module, telles que l'URL du module.

## Syntaxe

```js-nolint
import.meta
```

### Valeur

L'objet `import.meta` est créé par l'environnement hôte, en tant qu'objet extensible à [prototype `null`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Object#objets_avec_prototype_null) où toutes les propriétés sont accessibles en écriture, configurables et énumérables. La spécification ne définit aucune propriété devant être présente sur cet objet, mais les environnements hôtes implémentent généralement les propriétés suivantes&nbsp;:

- `url`
  - : L'URL complète du module, incluant les paramètres de requête et/ou le fragment (après le `?` ou le `#`). Dans les navigateurs, il s'agit soit de l'URL à partir de laquelle le script a été obtenu (pour les scripts externes), soit de l'URL de base du document lorsque le script de module a été créé (pour les scripts en incise). Dans Node.js, les modules basés sur des fichiers utilisent une URL `file:`, tandis que les modules chargés à partir d'autres schémas d'URL pris en charge utilisent leurs URL correspondantes.
- [`resolve`](/fr/docs/Web/JavaScript/Reference/Operators/import.meta/resolve)
  - : Résout un spécificateur de module en une URL en utilisant l'URL du module actuel comme base.

## Description

La syntaxe `import.meta` se compose du mot-clé `import`, d'un point, et de l'identifiant `meta`. Comme `import` est un [mot réservé](/fr/docs/Web/JavaScript/Reference/Lexical_grammar#mots_réservés) et non un identifiant, il ne s'agit pas d'un [accès à une propriété](/fr/docs/Web/JavaScript/Reference/Operators/Property_accessors), mais d'une syntaxe d'expression spéciale.

La méta-propriété `import.meta` est disponible dans les modules JavaScript&nbsp;; utiliser `import.meta` en dehors d'un module (y compris [un `eval()` direct](/fr/docs/Web/JavaScript/Reference/Global_Objects/eval#évaluation_directe_et_indirecte) dans un module) est une erreur de syntaxe.

## Exemples

### Passer des paramètres de requête

L'utilisation de paramètres de requête dans le spécificateur `import` permet de passer des arguments spécifiques au module, ce qui peut compléter la lecture des paramètres à partir de {{DOMxRef("window.location")}} à l'échelle de l'application (ou sur Node.js, avec `process.argv`). Par exemple, avec le HTML suivant&nbsp;:

```html
<script type="module">
  import "./index.mjs?desInfosURL=5";
</script>
```

Le module `index.mjs` peut récupérer le paramètre `desInfosURL` avec `import.meta`&nbsp;:

```js
// -- index.mjs --
new URL(import.meta.url).searchParams.get("desInfosURL"); // "5"
```

Il en va de même lorsqu'un module en importe un autre&nbsp;:

```js
// -- index.mjs --
import "./index2.mjs?desInfosURL=5";

// -- index2.mjs --
new URL(import.meta.url).searchParams.get("desInfosURL"); // "5"
```

L'implémentation des modules ES dans Node.js prend en charge la résolution des spécificateurs de module contenant des paramètres de requête (ou le hash), comme dans le dernier exemple. Cependant, vous ne pouvez pas utiliser de requêtes ou de hash lorsque le module est défini avec la commande CLI (comme `node index.mjs?desInfosURL=5`), car le point d'entrée CLI utilise un mode de résolution plus proche de CommonJS, traitant le chemin comme un chemin de fichier plutôt que comme une URL. Pour passer des paramètres au module point d'entrée, utilisez les arguments CLI et lisez-les avec `process.argv` à la place (comme `node index.mjs --desInfosURL=5`).

### Résoudre un fichier relatif au fichier courant

Dans les modules CommonJS de Node.js, il existe une variable `__dirname` qui contient le chemin absolu vers le dossier contenant le module courant, ce qui est utile pour résoudre les chemins relatifs. Cependant, Node.js ne fournit pas cette variable dans les modules ES. Pour résoudre un fichier relatif, vous pouvez utiliser `import.meta.url`. Notez que cela utilise des URL plutôt que des chemins de fichiers.

Avant (CommonJS)&nbsp;:

```js
const fs = require("fs/promises");
const path = require("path");

const filePath = path.join(__dirname, "unFichier.txt");
fs.readFile(filePath, "utf8").then(console.log);
```

Après (modules ES)&nbsp;:

```js
import fs from "node:fs/promises";

const fileURL = new URL("./unFichier.txt", import.meta.url);
fs.readFile(fileURL, "utf8").then(console.log);
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- La déclaration {{JSxRef("Statements/import", "import")}}
- La déclaration {{JSxRef("Statements/export", "export")}}
