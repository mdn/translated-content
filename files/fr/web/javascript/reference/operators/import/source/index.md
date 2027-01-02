---
title: import.source()
slug: Web/JavaScript/Reference/Operators/import/source
l10n:
  sourceCommit: 696a0436bb4dd20eb4d30ac3f1d4fc5140d1eee9
---

{{SeeCompatTable}}

La syntaxe **`import.source()`** se comporte comme la syntaxe régulière {{JSxRef("Operators/import", "import()")}}, sauf qu'elle produit un objet représentant le code source compilé du module. Le module est [récupéré et compilé](/fr/docs/Web/JavaScript/Guide/Modules/Module_graph#charger_le_graphe), mais ses dépendances ne sont pas chargées et il n'est pas [lié](/fr/docs/Web/JavaScript/Guide/Modules/Module_graph#lier_les_modules) ni [évalué](/fr/docs/Web/JavaScript/Guide/Modules/Module_graph#évaluer_les_modules). Il peut être évalué de manière impérative plus tard, par exemple en utilisant [l'import dynamique](/fr/docs/Web/JavaScript/Reference/Operators/import) ou [`WebAssembly.instantiate()`](/fr/docs/WebAssembly/Reference/JavaScript_interface/instantiate_static).

Pour utiliser `import.source()`, le module cible doit être d'un type qui prend en charge les importations en phase source. Actuellement, seuls les modules WebAssembly prennent en charge les importations en phase source et produisent des objets [`WebAssembly.Module`](/fr/docs/WebAssembly/Reference/JavaScript_interface/Module). Les objets source des modules JavaScript sont ajoutés par la proposition [ECMAScript Module Phase Imports <sup>(angl.)</sup>](https://github.com/tc39/proposal-esm-phase-imports).

Pour plus d'informations sur la sémantique des importations en phase source, consultez la forme de déclaration {{JSxRef("Statements/import/source", "import source")}}.

## Syntaxe

```js-nolint
import.source(moduleName)
import.source(moduleName, options)
```

`import.source()` est une syntaxe spéciale (une «&nbsp;propriété méta&nbsp;»), et non une méthode sur un objet `import`.

### Paramètres

Voir {{JSxRef("Operators/import#paramètres", "import()")}}.

### Valeur de retour

Retourne une promesse qui se complète avec un objet {{JSxRef("AbstractModuleSource")}} représentant le code source compilé du module après que le module a été chargé et compilé avec succès.

Comme pour {{JSxRef("Operators/import#valeur_de_retour", "import()")}}, la promesse est rompue si le module ne peut pas être chargé ou analysé. Elle est également rompue avec une {{JSxRef("SyntaxError")}} si le type de module ne prend pas en charge les importations en phase source. L'importation ne charge pas les dépendances, ne lie pas et n'évalue pas le module, donc les erreurs provenant de ces étapes ultérieures ne sont pas signalées.

## Exemples

### Utiliser `import.source()`

```js
const monModuleSource = await import.source("./mon-module.wasm");

const instance = await WebAssembly.instantiate(monModuleSource, {
  env: { log: console.log },
});
const { exports } = instance;
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- Le guide [des modules JavaScript](/fr/docs/Web/JavaScript/Guide/Modules)
- La syntaxe {{JSxRef("Operators/import", "import()")}}
- La déclaration {{JSxRef("Statements/import/source", "import source")}}
- L'objet natif {{JSxRef("AbstractModuleSource")}}
