---
title: import.defer()
slug: Web/JavaScript/Reference/Operators/import/defer
l10n:
  sourceCommit: 696a0436bb4dd20eb4d30ac3f1d4fc5140d1eee9
---

{{SeeCompatTable}}

La syntaxe **`import.defer()`** se comporte comme la syntaxe {{JSxRef("Operators/import", "import()")}} classique, sauf qu'elle produit un [objet d'espace de noms de module différé](/fr/docs/Web/JavaScript/Reference/Statements/import/defer#objet_despace_de_noms_de_module_différé). Le module et ses dépendances sont [récupérés](/fr/docs/Web/JavaScript/Guide/Modules/Module_graph#charger_le_graphe) et [liés](/fr/docs/Web/JavaScript/Guide/Modules/Module_graph#lier_les_modules) immédiatement, mais leur [évaluation](/fr/docs/Web/JavaScript/Guide/Modules/Module_graph#évaluer_les_modules) synchrone est différée jusqu'à ce que les propriétés du namespace soient accédées.

Pour plus d'informations sur l'évaluation différée, y compris son interaction avec le `await` de niveau supérieur, consultez la forme de déclaration {{JSxRef("Statements/import/defer", "import defer")}}.

## Syntaxe

```js-nolint
import.defer(moduleName)
import.defer(moduleName, options)
```

`import.defer()` est une syntaxe spéciale (une «&nbsp;propriété méta&nbsp;»), et non une méthode sur un objet `import`.

### Paramètres

Voir {{JSxRef("Operators/import#paramètres", "import()")}}.

### Valeur de retour

Retourne une promesse qui se complète avec un [objet d'espace de noms de module différé](/fr/docs/Web/JavaScript/Reference/Statements/import/defer#objet_despace_de_noms_de_module_différé) après que le graphe de modules a été [chargé](/fr/docs/Web/JavaScript/Guide/Modules/Module_graph#charger_le_graphe) et lié, et que toutes les [dépendances `await` de niveau supérieur](/fr/docs/Web/JavaScript/Reference/Statements/import/defer#await_de_niveau_supérieur) évaluées de manière anticipée ont terminé leur évaluation.

Comme pour {{JSxRef("Operators/import#valeur_de_retour", "import()")}}, la promesse est rompue si le module ou ses dépendances ne peuvent pas être chargés, analysés ou liés. Elle est également rompue si un module évalué de manière anticipée lève une erreur. Les erreurs provenant de l'évaluation différée sont plutôt levées de manière synchrone par l'opération sur l'espace de noms qui déclenche l'évaluation.

## Exemples

### Utiliser `import.defer()`

> [!NOTE]
> Il est garanti que l'attente de la promesse résultante n'appelle jamais accidentellement une méthode `then` exportée — un piège associé à [l'objet d'espace de noms de module régulier](/fr/docs/Web/JavaScript/Reference/Operators/import#objet_de_lespace_de_noms_du_module) — car l'objet d'espace de noms de module différé n'expose jamais de propriété appelée `then`.

```js
const ts = await import.defer("typescript");

function compilePath(path) {
  // Évaluation du sous-graphe du module typescript commence ici
  const program = ts.createProgram([path], {});
}
```

Ne jamais décomposer immédiatement l'espace de noms retourné, car cela déclenche l'évaluation&nbsp;:

```js example-bad
const { createProgram } = await import.defer("typescript");
// Le module typescript a maintenant été évalué.
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- Le guide [des modules JavaScript](/fr/docs/Web/JavaScript/Guide/Modules)
- La syntaxe {{JSxRef("Operators/import", "import()")}}
- La déclaration {{JSxRef("Statements/import/defer", "import defer")}}
