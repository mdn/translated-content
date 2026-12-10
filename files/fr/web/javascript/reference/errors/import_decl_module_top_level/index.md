---
title: "SyntaxError: import declarations may only appear at top level of a module"
slug: Web/JavaScript/Reference/Errors/import_decl_module_top_level
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;import declarations may only appear at top level of a module&nbsp;» se produit lorsqu'une déclaration d'importation n'est pas au niveau supérieur d'un module. Cela peut être dû au fait que la déclaration d'importation est imbriquée dans d'autres constructions (fonctions, blocs, etc.), ou plus souvent parce que le fichier actuel n'est pas traité comme un module.

## Message

```plain
SyntaxError: Cannot use import statement outside a module (basé sur le moteur V8)
SyntaxError: import declarations may only appear at top level of a module (Firefox)
SyntaxError: Unexpected identifier 'x'. import call expects one or two arguments. (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

Vous avez peut-être une déclaration `import` qui est imbriquée dans une autre construction, comme une fonction ou un bloc. La déclaration `import` doit être au niveau supérieur du module. Si vous souhaitez importer un module de manière conditionnelle ou le charger à la demande, utilisez plutôt [l'import dynamique](/fr/docs/Web/JavaScript/Reference/Operators/import).

Si la déclaration `import` est déjà au niveau supérieur du code, cela peut être dû au fait que le fichier n'est pas interprété comme un module. Les environnements d'exécution nécessitent des indices externes pour déterminer si un fichier est un module ou non, et voici plusieurs façons de fournir de tels indices&nbsp;:

- Si le fichier est directement chargé depuis HTML, assurez-vous que la balise {{HTMLElement("script")}} a l'attribut `type="module"`.
- Si le fichier est exécuté dans Node, assurez-vous soit que le fichier a l'extension `.mjs`, soit que le fichier `package.json` le plus proche a le champ `"type": "module"`.
- Si le fichier est exécuté en tant que [worker](/fr/docs/Web/API/Web_Workers_API/Using_web_workers), assurez-vous d'appeler le constructeur `Worker()` avec l'option `type: "module"`.
- Importez ce fichier depuis un autre module.

Une autre cause possible est lorsque vous écrivez `import` avec un compilateur (comme TypeScript) et que vous exécutez accidentellement le fichier source. Comme les déclarations `import` apparaissent généralement au tout début du programme, elles sont la première chose que l'analyseur voit et sur laquelle il se plaint ensuite. Assurez-vous de compiler le fichier source et d'exécuter le fichier compilé à la place.

## Exemples

### Importations conditionnelles

Vous ne pouvez pas utiliser `import` à l'intérieur d'autres constructions, comme vous pouvez le faire en Python.

```js example-bad
if (ecrireSortie) {
  import fs from "fs"; // SyntaxError
}
```

Déplacez la déclaration `import` au niveau supérieur ou utilisez l'importation dynamique.

```js example-good
if (ecrireSortie) {
  import("fs").then((fs) => {
    // utiliser fs
  });
}
```

### Importer dans un script qui n'est pas un module

Si vous chargez le script depuis HTML, ajoutez l'attribut `type="module"` à la balise `<script>`.

```html
<script type="module" src="main.js"></script>
```

Si, pour une raison quelconque, vous ne pouvez pas convertir le script en module, vous pouvez utiliser l'import dynamique.

```js example-good
async function principal() {
  const monModule = await import("./mon-module.js");
  // Utilisez monModule
}

principal();
```

## Voir aussi

- [Utiliser les modules](/fr/docs/Web/JavaScript/Guide/Modules)
- La déclaration {{JSxRef("Statements/import", "import")}}
- La syntaxe {{JSxRef("Operators/import", "import()")}}
