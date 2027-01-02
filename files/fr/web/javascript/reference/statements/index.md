---
title: Instructions et déclarations
slug: Web/JavaScript/Reference/Statements
l10n:
  sourceCommit: 439a8c053d3b2d4f3af60c06f567418eb8fc2f9a
---

Le code JavaScript est construit à partir d'instructions et de déclarations, qui peuvent contenir des expressions. Cette référence regroupe les constructions utilisées pour contrôler l'exécution et déclarer des liaisons. Une instruction peut s'étaler sur plusieurs lignes, et une ligne peut contenir plusieurs instructions.

## Instructions et déclarations par catégorie

Pour une liste alphabétique, voir la barre latérale à gauche.

### Contrôle du flux

- {{JSxRef("Statements/return", "return")}}
  - : Définit la valeur à retourner par une fonction.
- {{JSxRef("Statements/break", "break")}}
  - : Termine la boucle, l'instruction `switch` ou l'instruction `label` en cours et transfère le contrôle du programme à l'instruction suivant l'instruction terminée.
- {{JSxRef("Statements/continue", "continue")}}
  - : Termine l'exécution des instructions dans l'itération courante de la boucle actuelle ou de la boucle avec une étiquette correspondante, et continue l'exécution de la boucle avec l'itération suivante.
- {{JSxRef("Statements/throw", "throw")}}
  - : Lève une exception définie par l'utilisateur·ice.
- {{JSxRef("Statements/if...else", "if...else")}}
  - : Exécute une instruction si une condition définie est vraie. Si la condition est fausse, une autre instruction peut être exécutée.
- {{JSxRef("Statements/switch", "switch")}}
  - : Évalue une expression, compare la valeur de l'expression à une clause `case` et exécute les instructions associées à ce cas.
- {{JSxRef("Statements/try...catch", "try...catch")}}
  - : Marque un bloc d'instructions à essayer et définit une réponse si une exception est levée.

### Déclarations de variables

- {{JSxRef("Statements/var", "var")}}
  - : Déclare une variable, éventuellement en l'initialisant à une valeur.
- {{JSxRef("Statements/let", "let")}}
  - : Déclare une variable locale dans une portée de bloc, éventuellement en l'initialisant à une valeur.
- {{JSxRef("Statements/const", "const")}}
  - : Déclare une variable locale dans une portée de bloc qui ne peut pas être réassignée, et qui doit être initialisée lors de sa déclaration.
- {{JSxRef("Statements/using", "using")}}
  - : Déclare une variable comme `const` qui est _disposée de manière synchrone_.
- {{JSxRef("Statements/await_using", "await using")}}
  - : Déclare une variable comme `const` qui est _disposée de manière asynchrone_.

### Fonctions et classes

- {{JSxRef("Statements/function", "function")}}
  - : Déclare une fonction avec les paramètres donnés.
- {{JSxRef("Statements/function*", "function*")}}
  - : Les fonctions génératrices permettent de créer des [itérateurs](/fr/docs/Web/JavaScript/Reference/Iteration_protocols) plus simplement.
- {{JSxRef("Statements/async_function", "async function")}}
  - : Déclare une fonction asynchrone avec les paramètres donnés.
- {{JSxRef("Statements/async_function*", "async function*")}}
  - : Les fonctions génératrices asynchrones permettent de créer des [itérateurs](/fr/docs/Web/JavaScript/Reference/Iteration_protocols) asynchrones plus simplement.
- {{JSxRef("Statements/class", "class")}}
  - : Déclare une classe.

### Itérations

- {{JSxRef("Statements/do...while", "do...while")}}
  - : Crée une boucle qui exécute une instruction définie jusqu'à ce que la condition de test soit évaluée à false. La condition est évaluée après l'exécution de l'instruction, ce qui entraîne l'exécution de l'instruction définie au moins une fois.
- {{JSxRef("Statements/for", "for")}}
  - : Crée une boucle qui consiste en trois expressions optionnelles, enfermées entre parenthèses et séparées par des points-virgules, suivies d'une instruction exécutée dans la boucle.
- {{JSxRef("Statements/for...in", "for...in")}}
  - : Itère sur les propriétés énumérables d'un objet. Pour chaque propriété distincte, des instructions peuvent être exécutées.
- {{JSxRef("Statements/for...of", "for...of")}}
  - : Itère sur les objets itérables (y compris les {{JSxRef("Array", "tableaux", "", 1)}}, les [itérateurs](/fr/docs/Web/JavaScript/Reference/Global_Objects/Iterator) et les [générateurs](/fr/docs/Web/JavaScript/Reference/Global_Objects/Generator)), invoquant un crochet d'itération personnalisé avec des instructions à exécuter pour chaque valeur produite.
- {{JSxRef("Statements/for-await...of", "for await...of")}}
  - : Itère sur les objets itérables asynchrones ou synchrones, invoquant un crochet d'itération personnalisé avec des instructions à exécuter pour chaque valeur produite.
- {{JSxRef("Statements/while", "while")}}
  - : Crée une boucle qui exécute une instruction définie tant que la condition de test est évaluée à vrai. La condition est évaluée avant l'exécution de l'instruction.

### Autres

- {{JSxRef("Statements/Empty", "Vide", "", 1)}}
  - : Une instruction vide est utilisée pour ne fournir aucune instruction, bien que la syntaxe JavaScript en attend une.
- {{JSxRef("Statements/block", "Bloc", "", 1)}}
  - : Un bloc d'instructions est utilisé pour regrouper zéro ou plusieurs instructions. Le bloc est délimité par une paire d'accolades.
- {{JSxRef("Statements/Expression_statement", "Instruction d'expression", "", 1)}}
  - : Une instruction d'expression évalue une expression et ignore son résultat. Elle permet à l'expression de produire des effets secondaires, tels que l'exécution d'une fonction ou la mise à jour d'une variable.
- {{JSxRef("Statements/debugger", "debugger")}}
  - : Invoque toute fonctionnalité de débogage disponible. Si aucune fonctionnalité de débogage n'est disponible, cette instruction n'a aucun effet.
- {{JSxRef("Statements/export", "export")}}
  - : Utilisé pour exporter des fonctions afin de les rendre disponibles pour les importations dans des modules externes et d'autres scripts.
- {{JSxRef("Statements/import", "import")}}
  - : Utilisé pour importer des fonctions exportées depuis un module externe ou un autre script.
- {{JSxRef("Statements/import/defer", "import defer")}}
  - : Charge un module en tant qu'espace de noms, différant l'évaluation synchrone jusqu'à ce que les propriétés de l'espace de noms retourné soient accessibles.
- {{JSxRef("Statements/import/source", "import source")}}
  - : Produit un objet représentant le code source compilé du module, sans charger ses dépendances, le lier ou l'évaluer.
- {{JSxRef("Statements/label", "Étiquette", "", 1)}}
  - : Fournit une instruction avec un identifiant auquel vous pouvez faire référence en utilisant une instruction `break` ou `continue`.
- {{JSxRef("Statements/with", "with")}} {{Deprecated_Inline}}
  - : Étend la chaîne de portée pour une instruction.

## Qu'est-ce que les instructions, déclarations et expressions ?

Tous les programmes JavaScript sont composés d'une séquence de constructions de haut niveau, utilisant l'une des syntaxes listées ci-dessus. Celles-ci sont connues sous le nom de [_d'instructions_ <sup>(angl.)</sup>](https://tc39.es/ecma262/multipage/ecmascript-language-statements-and-declarations.html#prod-Statement) et de [_déclarations_ <sup>(angl.)</sup>](https://tc39.es/ecma262/multipage/ecmascript-language-statements-and-declarations.html#prod-Declaration). Dans la documentation MDN, nous faisons souvent référence de manière informelle aux deux sous le nom _d'instructions_, mais ce sont techniquement deux ensembles de grammaires disjoints.

Ce qui suit sont des déclarations&nbsp;:

- {{JSxRef("let")}}
- {{JSxRef("const")}}
- {{JSxRef("using")}}
- {{JSxRef("Statements/await_using", "await using")}}
- {{JSxRef("Statements/function", "function")}}
- {{JSxRef("Statements/function*", "function*")}}
- {{JSxRef("Statements/async_function", "async function")}}
- {{JSxRef("Statements/async_function*", "async function*")}}
- {{JSxRef("Statements/class", "class")}}
- {{JSxRef("Statements/export", "export")}} (Note&nbsp;: il ne peut apparaître qu'au niveau supérieur d'un [module](/fr/docs/Web/JavaScript/Guide/Modules))
- {{JSxRef("Statements/import", "import")}} (Note&nbsp;: il ne peut apparaître qu'au niveau supérieur d'un [module](/fr/docs/Web/JavaScript/Guide/Modules))

Tout le reste dans la [liste ci-dessus](#instructions_et_déclarations_par_catégorie) est une instruction.

Les termes «&nbsp;instruction&nbsp;» et «&nbsp;déclaration&nbsp;» ont une signification précise dans la syntaxe formelle de JavaScript, ce qui affecte l'endroit où elles peuvent être placées dans le code. Par exemple, dans la plupart des structures de contrôle de flux, le corps n'accepte que des instructions — comme les deux branches d'un {{JSxRef("Statements/if...else", "if...else")}}&nbsp;:

```js-nolint
if (condition)
  instruction1;
else
  instruction2;
```

Si vous utilisez une déclaration au lieu d'une instruction, cela peut être une {{JSxRef("SyntaxError")}}. Par exemple, une déclaration {{JSxRef("let")}} n'est pas une instruction, donc vous ne pouvez pas l'utiliser sous sa forme brute comme corps d'une instruction `if`.

```js-nolint example-bad
if (condition)
  let i = 0; // SyntaxError: Lexical declaration cannot appear in a single-statement context
```

En revanche, {{JSxRef("var")}} est une instruction, donc vous pouvez l'utiliser seule comme corps de l'instruction `if`.

```js-nolint example-good
if (condition)
  var i = 0;
```

Vous pouvez voir les déclarations comme des «&nbsp;identifiants {{Glossary("binding", "liés")}} à des valeurs&nbsp;», et les instructions comme «&nbsp;exécutant des actions&nbsp;». Le fait que `var` soit une instruction plutôt qu'une déclaration est un cas particulier, car elle ne suit pas les règles normales de portée lexicale et peut créer des effets secondaires — sous la forme de création de variables globales, de mutation de variables existantes définies par `var`, et de définition de variables visibles en dehors de son bloc (car les variables définies par `var` ne sont pas limitées au bloc).

Comme autre exemple, [les étiquettes](/fr/docs/Web/JavaScript/Reference/Statements/label) ne peuvent être attachées qu'à des instructions.

```js-nolint example-bad
label: const a = 1; // SyntaxError: Lexical declaration cannot appear in a single-statement context
```

> [!NOTE]
> Il existe une grammaire héritée qui permet aux [déclarations de fonction d'avoir des étiquettes](/fr/docs/Web/JavaScript/Reference/Statements/label#déclarations_de_fonctions_étiquetées), mais elle n'est normalisée que pour des raisons de compatibilité avec la réalité du web.

Pour contourner cela, vous pouvez entourer la déclaration d'accolades — cela en fait une partie d'un [bloc d'instructions](/fr/docs/Web/JavaScript/Reference/Statements/block).

```js example-good
etiquette: {
  const a = 1;
}

if (condition) {
  let i = 0;
}
```

En JavaScript, les instructions et les déclarations produisent des valeurs, mais ces valeurs sont presque jamais observables (autre que {{JSxRef("eval()")}}). Leur but est de manipuler l'environnement environnant et de produire des effets secondaires — créer des liaisons de variables, afficher des choses, modifier les valeurs des variables, etc. Les valeurs qu'elles utilisent proviennent de l'évaluation des [_expressions_ <sup>(angl.)</sup>](https://tc39.es/ecma262/multipage/ecmascript-language-expressions.html#prod-Expression).

Les expressions ne sont pas des constructions de premier niveau&nbsp;; elles ne peuvent être utilisées que dans des emplacements spécifiques à l'intérieur des instructions et des déclarations, comme `if (expression)`, `const x = expression`, etc. La syntaxe de [l'instruction d'expression](/fr/docs/Web/JavaScript/Reference/Statements/Expression_statement) permet à la plupart des expressions d'être utilisées comme instructions, mais ce n'est qu'une instruction avec un seul emplacement pour l'expression.

Vous pouvez cartographier les structures de syntaxe JavaScript en utilisant uniquement des instructions, des déclarations et des expressions&nbsp;:

- Les instructions peuvent contenir des instructions, des déclarations et des expressions (comme `if (expression) statement` et les blocs d'instructions `{ statement; declaration }`)
- Les déclarations peuvent contenir des instructions, des déclarations et des expressions (comme `function x() { statement; declaration }` et `const x = expression`)
- Les expressions peuvent contenir des instructions, des déclarations et des expressions (comme `() => { statement; declaration }` et `console.log(expression)`)

Dans la documentation de référence pour chaque élément de syntaxe, nous décrivons tous ses «&nbsp;emplacements&nbsp;» et indiquons si chaque emplacement est une instruction, une déclaration ou une expression.

Les _opérateurs_ sont un autre concept important dans la grammaire JavaScript, mais ils ne fonctionnent pas comme des blocs de construction. Voir [Que sont les opérateurs&nbsp;?](/fr/docs/Web/JavaScript/Reference/Operators#que_sont_les_opérateurs) pour plus d'informations.

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [Expressions et opérateurs](/fr/docs/Web/JavaScript/Reference/Operators)
