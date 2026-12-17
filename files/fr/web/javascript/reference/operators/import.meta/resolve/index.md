---
title: import.meta.resolve()
slug: Web/JavaScript/Reference/Operators/import.meta/resolve
l10n:
  sourceCommit: 696a0436bb4dd20eb4d30ac3f1d4fc5140d1eee9
---

**`import.meta.resolve()`** est une fonction native, définie sur l'objet {{JSxRef("Operators/import.meta", "import.meta")}} d'un module JavaScript qui résout un spécificateur de module en une URL, en utilisant l'URL du module courant comme base.

## Syntaxe

```js-nolint
import.meta.resolve(moduleName)
```

### Paramètres

- `moduleName`
  - : Une chaîne de caractères définissant un module qui peut être importé. Il peut s'agir d'un chemin relatif (comme `"./lib/helper.js"`), d'un nom seul (comme `"mon-module"`), ou d'une URL absolue (comme `"https://example.com/lib/helper.js"`).

### Valeur de retour

Retourne une chaîne de caractères correspondant au chemin qui est importé si l'argument est passé à {{JSxRef("Operators/import", "import()")}}.

## Description

`import.meta.resolve()` permet à un script d'accéder à l'algorithme de _résolution des spécificateurs de modules_ pour un nom donné&nbsp;:

```js
// Script situé à https://example.com/main.js

const helperPath = import.meta.resolve("./lib/helper.js");
console.log(helperPath); // "https://example.com/lib/helper.js"
```

Notez que `import.meta.resolve()` effectue uniquement la résolution et ne tente pas de [charger](/fr/docs/Web/JavaScript/Guide/Modules/Module_graph#charger_le_graphe) ou d'importer le module résultant. Dans les navigateurs, sa valeur de retour est la même _indépendamment du fait que l'URL retournée corresponde à un fichier existant, et indépendamment du fait que ce fichier contienne du code valide pour un module_. L'opération est _synchrone_. Les environnements non-navigateurs peuvent inspecter le système de fichiers lors de la résolution&nbsp;; par exemple, Node.js peut lire les métadonnées des paquets et vérifier les chemins.

C'est différent de [l'import dynamique](/fr/docs/Web/JavaScript/Reference/Operators/import), car bien que les deux acceptent un spécificateur de module comme premier argument, `import.meta.resolve()` retourne le chemin qui _est importé_ sans tenter d'accéder à ce chemin. Par conséquent, les deux approches suivantes sont effectivement équivalentes&nbsp;:

```js
// Première approche
console.log(await import("./lib/helper.js"));

// Deuxième approche
const chemin = import.meta.resolve("./lib/helper.js");
console.log(await import(chemin));
```

Toutefois, si `"./lib/helper.js"` ne peut pas être importé correctement, la seconde approche déclenche une erreur au moment de tenter l'import sur la deuxième ligne.

### Noms de modules seuls

Vous pouvez passer un nom de module seul (également appelé spécificateur de module seul) à `import.meta.resolve()`, tant qu'une résolution de module est définie pour ce nom. Par exemple, vous pouvez définir cela en utilisant une [correspondance d'import](/fr/docs/Web/JavaScript/Guide/Modules#import_de_modules_avec_les_correspondances_dimport) dans un navigateur&nbsp;:

```html
<!-- index.html -->
<script type="importmap">
  {
    "imports": {
      "mon-module": "./modules/mon-module/index.js"
    }
  }
</script>

<script type="module">
  const cheminModule = import.meta.resolve("mon-module");
  console.log(cheminModule);
</script>
```

Encore une fois, comme ce fragment de code ne tente pas d'importer `cheminModule` — et que la carte d'import non plus — il affiche l'URL résolue, que `./modules/mon-module/index.js` existe réellement ou non.

### Comparaison avec `new URL()`

Le constructeur {{DOMxRef("URL/URL", "URL()")}} accepte un deuxième argument qui fournit une URL de base. Lorsque le premier argument est un chemin relatif et que l'URL de base correspond à [`import.meta.url`](/fr/docs/Web/JavaScript/Reference/Operators/import.meta#valeur), l'effet est similaire à `import.meta.resolve()`.

```js
const helperPath = new URL("./lib/helper.js", import.meta.url).href;
console.log(helperPath);
```

C'est également une syntaxe de remplacement utile lorsqu'on cible les anciens navigateurs. Toutefois, il existe quelques différences&nbsp;:

- `import.meta.resolve()` retourne une chaîne de caractères, tandis que `new URL()` retourne un objet `URL`. Il est possible d'utiliser {{DOMxRef("URL/href", "href")}} ou {{DOMxRef("URL/toString", "toString()")}} sur l'URL construite, mais cela peut encore ne pas produire exactement le même résultat dans certains environnements JavaScript ou lors de l'utilisation d'outils comme les bundlers pour analyser statiquement le code.
- `import.meta.resolve()` tient compte des configurations de résolution supplémentaires, comme la résolution des noms de modules nus à l'aide des imports des correspondances, comme décrit ci-dessus. `new URL()` ne tient pas compte des imports des correspondances et traite les noms de modules nus comme des chemins relatifs (c'est-à-dire que `new URL("mon-module", import.meta.url)` signifie `new URL("./mon-module", import.meta.url)`).

Certains outils reconnaissent `new URL("./lib/helper.js", import.meta.url).href` comme une dépendance sur `"./lib/helper.js"` (similaire à un import), et en tiennent compte pour des fonctionnalités comme le l'empaquetage, la réécriture des imports pour les fichiers déplacés, la fonctionnalité «&nbsp;aller à la source&nbsp;», etc. Cependant, comme `import.meta.resolve()` est moins ambigu et spécifiquement conçu pour indiquer une dépendance de résolution de chemin de module, vous devez utiliser `import.meta.resolve(moduleName)` au lieu de `new URL(moduleName, import.meta.url)` pour ces cas d'utilisation autant que possible.

### N'est pas une fonctionnalité de ECMAScript

`import.meta.resolve()` n'est pas définie dans la spécification ECMAScript et n'est pas documentée comme faisant partie de celle-ci pour les modules JavaScript. La spécification définit [l'objet `import.meta` <sup>(angl.)</sup>](https://tc39.es/ecma262/multipage/ecmascript-language-expressions.html#prod-ImportMeta) mais [laisse toutes ses propriétés comme «&nbsp;définies par l'hôte&nbsp;» <sup>(angl.)</sup>](https://tc39.es/ecma262/multipage/ecmascript-language-expressions.html#sec-hostgetimportmetaproperties). Le standard WHATWG HTML reprend là où le standard ECMAScript s'arrête et [définit `import.meta.resolve` <sup>(angl.)</sup>](https://html.spec.whatwg.org/multipage/webappapis.html#hostgetimportmetaproperties) en utilisant [la résolution de spécificateur de module <sup>(angl.)</sup>](https://html.spec.whatwg.org/multipage/webappapis.html#resolve-a-module-specifier).

Cela signifie que `import.meta.resolve()` n'est pas requis d'être implémenté par toutes les implémentations conformes de JavaScript. Cependant, `import.meta.resolve()` peut également être disponible dans des environnements non-navigateurs&nbsp;:

- Deno implémente [une compatibilité avec le comportement des navigateurs <sup>(angl.)</sup>](https://docs.deno.com/api/node/module/#ImportMeta.methods).
- Node.js implémente également [la fonction `import.meta.resolve()` <sup>(angl.)</sup>](https://nodejs.org/docs/latest/api/esm.html#importmetaresolvespecifier), mais ajoute un paramètre `parent` supplémentaire si vous utilisez l'option `--experimental-import-meta-resolve`.

## Exemples

### Résoudre un chemin pour le passer au constructeur `Worker()`

`import.meta.resolve()` est particulièrement utile pour les API qui prennent comme argument un chemin vers un fichier de script, comme le constructeur {{DOMxRef("Worker/Worker", "Worker()")}}&nbsp;:

```js
// -- main.js --
const workerPath = import.meta.resolve("./worker.js");
const worker = new Worker(workerPath, { type: "module" });
worker.addEventListener("message", console.log);
```

```js
// -- worker.js --
self.postMessage("bonjour !");
```

C'est également utile pour calculer les chemins d'autres <i lang="en">workers</i>, comme [les <i lang="en">service workers</i>](/fr/docs/Web/API/ServiceWorker) et [les <i lang="en">workers</i> partagés](/fr/docs/Web/API/SharedWorker). Toutefois, si vous utilisez un chemin relatif pour calculer l'URL d'un <i lang="en">service worker</i>, il faut garder à l'esprit que le répertoire du chemin résolu détermine sa [portée d'enregistrement](/fr/docs/Web/API/ServiceWorkerRegistration/scope) par défaut (une portée différente pouvant être définie [lors de l'enregistrement](/fr/docs/Web/API/ServiceWorkerContainer/register)).

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- La déclaration {{JSxRef("Statements/import", "import")}}
- La syntaxe {{JSxRef("Operators/import", "import()")}}
- L'objet {{JSxRef("Operators/import.meta", "import.meta")}}
