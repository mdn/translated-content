---
title: Mode strict
slug: Web/JavaScript/Reference/Strict_mode
l10n:
  sourceCommit: 389605121ed8ea78cc1878f31bbca6759cc7417d
---

> [!NOTE]
> Parfois, vous voyez le mode par défaut, non strict, appelé _[mode négligent](/fr/docs/Glossary/Sloppy_mode)_. Ce n'est pas un terme officiel, mais soyez-en conscient, juste au cas où.

Le mode strict de JavaScript permet de _choisir_ une variante restrictive de JavaScript, ce qui revient implicitement à _refuser_ le «&nbsp;[mode négligent](/fr/docs/Glossary/Sloppy_mode)&nbsp;». Le mode strict n'est pas seulement un sous-ensemble&nbsp;: il possède _intentionnellement_ des sémantiques différentes du code normal. Les codes en mode strict et en mode non-strict peuvent coexister, ce qui permet aux scripts d'adopter progressivement le mode strict.

Le mode strict apporte plusieurs changements aux sémantiques normales de JavaScript&nbsp;:

1. Élimine certaines erreurs silencieuses de JavaScript en les transformant en erreurs levées.
2. Corrige des erreurs qui rendent difficile l'optimisation par les moteurs JavaScript&nbsp;: le code en mode strict peut parfois s'exécuter plus rapidement que le code identique en mode non-strict.
3. Interdit certaines syntaxes susceptibles d'être définies dans de futures versions d'ECMAScript.

## Invoquer le mode strict

Le mode strict s'applique aux _scripts entiers_ ou aux _fonctions individuelles_. Il ne s'applique pas aux [blocs d'instructions](/fr/docs/Web/JavaScript/Reference/Statements/block) entourés d'accolades `{}`&nbsp;; tenter de l'appliquer à de tels contextes ne produit aucun effet. Le code [`eval()`](/fr/docs/Web/JavaScript/Reference/Global_Objects/eval), le code [`Function()`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Function/Function), les attributs de [gestionnaire d'évènement](/fr/docs/Web/HTML/Reference/Attributes#attributs_du_gestionnaire_dévènements), les chaînes de caractères passées à {{DOMxRef("Window.setTimeout", "setTimeout()")}}, et les fonctions associées sont soit des corps de fonctions, soit des scripts entiers, et l'invocation du mode strict dans ces contextes fonctionne comme prévu.

### Le mode strict pour les scripts

Pour invoquer le mode strict pour un script entier, mettez l'instruction _exacte_ `"use strict";` (ou `'use strict';`) avant toutes les autres instructions.

```js
// Syntaxe du mode strict pour un script entier
"use strict";
const v = "Salut ! Je suis un script en mode strict !";
```

### Le mode strict pour les fonctions

De même, pour activer le mode strict pour une fonction, mettez l'instruction _exacte_ `"use strict";` (ou `'use strict';`) dans le corps de la fonction avant toute autre instruction.

```js
function maFonctionStrict() {
  // Syntaxe du mode strict au niveau de la fonction
  "use strict";
  function imbriquee() {
    return "Et moi aussi !";
  }
  return `Salut ! Je suis une fonction en mode strict ! ${imbriquee()}`;
}
function maFonctionNonStrict() {
  return "Je ne suis pas strict.";
}
```

La directive `"use strict"` ne peut être appliquée qu'au corps des fonctions avec des paramètres simples. L'utilisation de `"use strict"` dans des fonctions avec des paramètres [du reste](/fr/docs/Web/JavaScript/Reference/Functions/rest_parameters), [par défaut](/fr/docs/Web/JavaScript/Reference/Functions/Default_parameters), ou [décomposé](/fr/docs/Web/JavaScript/Reference/Operators/Destructuring) est une [erreur de syntaxe](/fr/docs/Web/JavaScript/Reference/Errors/Strict_non_simple_params).

```js-nolint example-bad
function somme(a = 1, b = 2) {
  // SyntaxError: "use strict" not allowed in function with default parameter
  "use strict";
  return a + b;
}
```

### Mode strict pour les modules

Le contenu entier des [modules JavaScript](/fr/docs/Web/JavaScript/Guide/Modules) est automatiquement en mode strict, sans qu'aucune instruction ne soit nécessaire pour l'activer.

```js
function maFonctionStrict() {
  // étant dans un module, je suis d'office en mode strict
}
export default maFonctionStrict;
```

### Mode strict pour les classes

Toutes les parties du corps d'une [classe](/fr/docs/Web/JavaScript/Reference/Classes) sont en mode strict, y compris les [déclarations de classe](/fr/docs/Web/JavaScript/Reference/Statements/class) et les [expressions de classe](/fr/docs/Web/JavaScript/Reference/Operators/class).

```js
class C1 {
  // Tout le code ici est évalué en mode strict
  test() {
    delete Object.prototype;
  }
}
new C1().test(); // TypeError, because test() is in strict mode

const C2 = class {
  // Tout le code ici est évalué en mode strict
};

// Le code ici peut ne pas être en mode strict
delete Object.prototype; // Ne lève pas d'erreur
```

## Changements en mode strict

Le mode strict modifie à la fois la syntaxe et le comportement à l'exécution. Les changements se déclinent généralement en ces catégories&nbsp;:

- changements convertissant les fautes en erreurs (comme des erreurs de syntaxe ou à l'exécution)
- changements simplifiant la résolution des références de variables
- changements simplifiant `eval` et `arguments`
- changements facilitant l'écriture de JavaScript «&nbsp;sécurisé&nbsp;»
- changements anticipant l'évolution future d'ECMAScript.

### Convertir les fautes en erreurs

Le mode strict transforme certaines erreurs qui étaient auparavant tolérées en erreurs réelles. JavaScript a été conçu pour être facile à utiliser pour les développeur·euse·s novices, et parfois il attribue des sémantiques non-erreur à des opérations qui doivent être des erreurs. Parfois, cela résout le problème immédiat, mais parfois cela crée des problèmes plus graves à l'avenir. Le mode strict considère ces erreurs comme des erreurs afin qu'elles soient détectées et corrigées rapidement.

#### Affecter à des variables qui ne sont pas déclarées

En mode strict, il est impossible de créer accidentellement des variables globales. En mode non strict, une faute de frappe dans une variable lors d'une affectation crée une nouvelle propriété sur l'objet global et continue de «&nbsp;fonctionner&nbsp;». Les affectations qui créent accidentellement des variables globales déclenchent une erreur en mode strict&nbsp;:

<!-- cSpell:ignore variableAvecFate -->

```js
"use strict";
let variableAvecFaute;

// En supposant qu'aucune variable globale variableAvecFate n'existe
// cette ligne déclenche une ReferenceError à cause de la
// faute de frappe dans « variableAvecFate » (il manque un « u »)
variableAvecFate = 17;
```

#### Échouer à affecter des propriétés d'objet

En mode strict, certaines affectations déclenchent des erreurs au lieu d'échouer silencieusement. Il existe trois façons d'échouer une affectation de propriété&nbsp;:

- affectation à une propriété de données ne pouvant pas être modifiée
- affectation à une propriété d'accès en lecture seule
- affectation à une nouvelle propriété sur un objet [ne pouvant pas être étendu](/fr/docs/Web/JavaScript/Reference/Global_Objects/Object/isExtensible)

Par exemple, {{JSxRef("NaN")}} est une variable globale non modifiable. En mode non strict, affecter une valeur à `NaN` ne fait rien&nbsp;; le·la développeur·euse ne reçoit aucun retour d'échec. En mode strict, affecter une valeur à `NaN` déclenche une exception.

```js
"use strict";

// Affecter à une variable globale qui n'est pas modifiable
undefined = 5; // TypeError
Infinity = 5; // TypeError

// Affecter à une propriété qui n'est pas modifiable
const obj1 = {};
Object.defineProperty(obj1, "x", { value: 42, writable: false });
obj1.x = 9; // TypeError

// Affecter à une propriété d'accesseur en lecture seule
const obj2 = {
  get x() {
    return 17;
  },
};
obj2.x = 5; // TypeError

// Affecter à une nouvelle propriété sur un objet ne pouvant pas être étendu
const fixe = {};
Object.preventExtensions(fixe);
fixe.newProp = "ohai"; // TypeError
```

#### Échouer à supprimer des propriétés d'objet

Les tentatives de [suppression](/fr/docs/Web/JavaScript/Reference/Operators/delete) d'une propriété non configurable ou autrement indélébile (par exemple, elle est interceptée par le gestionnaire [`deleteProperty`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Proxy/Proxy/deleteProperty) d'un mandataire qui retourne `false`) déclenchent une exception en mode strict (alors qu'avant la tentative, il n'y a eu aucun effet)&nbsp;:

```js
"use strict";
delete Object.prototype; // TypeError
delete [].length; // TypeError
```

Le mode strict interdit également la suppression de noms simples. `delete name` en mode strict est une erreur de syntaxe&nbsp;:

```js-nolint example-bad
"use strict";

var x;
delete x; // erreur de syntaxe
```

Si le nom est une propriété globale configurable, préfixez-le avec {{JSxRef("globalThis")}} pour le supprimer.

```js example-good
"use strict";

delete globalThis.x;
```

#### Noms de paramètres dupliqués

Le mode strict exige que les noms de paramètres de fonction soient uniques. En mode non strict, le dernier argument dupliqué masque les arguments précédemment nommés de manière identique. Ces arguments précédents restent accessibles par {{JSxRef("Function/arguments", "arguments")}}, ils ne sont donc pas complètement inaccessibles. Cependant, ce masquage a peu de sens et est probablement indésirable (il peut masquer une faute de frappe, par exemple), donc en mode strict, les noms de paramètres dupliqués sont une erreur de syntaxe&nbsp;:

```js-nolint example-bad
function somme(a, a, c) {
  // erreur de syntaxe
  "use strict";
  return a + a + c; // mauvais si ce code s'exécute
}
```

C'est également une erreur de syntaxe en mode non strict d'avoir des noms de paramètres dupliqués, si la fonction a un paramètre par défaut, un paramètre de repos ou un paramètre décomposé.

#### Littéraux octaux hérités

Le mode strict [interdit un littéral octal préfixé par `0`](/fr/docs/Web/JavaScript/Reference/Errors/Deprecated_octal_literal). En mode non strict, un nombre commençant par `0`, tel que `0644`, est interprété comme un nombre octal (`0644 === 420`), si tous les chiffres sont inférieurs à 8. Les développeur·euse·s débutant·e·s croient parfois qu'un préfixe zéro initial n'a pas de signification sémantique, ils peuvent donc l'utiliser comme dispositif d'alignement — mais cela change la signification du nombre&nbsp;! Une syntaxe à zéro initial pour l'octal est rarement utile et peut être utilisée par erreur, donc le mode strict en fait une erreur de syntaxe&nbsp;:

```js-nolint example-bad
"use strict";
const somme =
  015 + // erreur de syntaxe
  197 +
  142;
```

La manière standardisée de désigner les littéraux octaux est avec le préfixe `0o`. Par exemple&nbsp;:

```js example-good
const sommeAvecOctal = 0o10 + 8;
console.log(sommeAvecOctal); // 16
```

Les séquences d'échappement octales, telles que `"\45"`, qui est égale à `"%"`, peuvent être utilisées pour représenter des caractères par des numéros de code de caractère {{Glossary("ASCII")}} étendus en octal. En mode strict, c'est une [erreur de syntaxe](/fr/docs/Web/JavaScript/Reference/Errors/Deprecated_octal_escape_sequence). Plus formellement, il est interdit d'avoir `\` suivi de tout chiffre décimal autre que `0`, ou `\0` suivi d'un chiffre décimal&nbsp;; par exemple `\9` et `\07`.

#### Définir des propriétés sur des valeurs primitives

Le mode strict interdit de définir des propriétés sur des valeurs [primitives](/fr/docs/Glossary/Primitive). L'accès à une propriété sur une primitive crée implicitement un objet englobant qui est non observable, donc en mode non strict, la définition de propriétés est ignorée (opération sans effet). En mode strict, un {{JSxRef("TypeError")}} est levé.

```js
"use strict";

false.true = ""; // TypeError
(14).voguer = "maison"; // TypeError
"with".vous = "très loin"; // TypeError
```

#### Noms de propriétés dupliqués

Les noms de propriétés dupliqués étaient considérés comme une {{JSxRef("SyntaxError")}} en mode strict. Avec l'introduction des [noms de propriétés calculés](/fr/docs/Web/JavaScript/Reference/Operators/Object_initializer#noms_de_propriétés_calculés), rendant la duplication possible à l'exécution, cette restriction a été supprimée dans ES2015.

```js
"use strict";
const o = { p: 1, p: 2 }; // erreur de syntaxe avant ECMAScript 2015
```

> [!NOTE]
> Faire en sorte que le code qui provoquait auparavant une erreur ne provoque plus d'erreur est toujours considéré comme rétrocompatible. C'est un bon aspect du langage d'être strict sur le fait de lancer des erreurs&nbsp;: cela laisse de la place pour de futurs changements sémantiques.

### Simplifier la gestion des portées

Le mode strict simplifie la manière dont les noms de variables sont associés à des définitions de variables particulières dans le code. De nombreuses optimisations du compilateur reposent sur la capacité à dire que la variable _X_ est stockée à _cet_ emplacement&nbsp;: c'est crucial pour optimiser pleinement le code JavaScript. JavaScript rend parfois cette association de base entre nom et définition de variable impossible à effectuer avant l'exécution. Le mode strict supprime la plupart des cas où cela se produit, permettant ainsi au compilateur d'optimiser mieux le code en mode strict.

#### Suppression de l'instruction `with`

Le mode strict interdit l'utilisation de {{JSxRef("with")}}. Le problème avec `with` est que tout nom à l'intérieur du bloc peut correspondre soit à une propriété de l'objet qui lui est passé, soit à une variable dans la portée environnante (ou même globale), à l'exécution&nbsp;: il est impossible de savoir à l'avance lequel. Le mode strict fait de `with` une erreur de syntaxe, de sorte qu'aucun nom dans un `with` ne peut faire référence à un emplacement inconnu à l'exécution&nbsp;:

```js-nolint example-bad
"use strict";
const x = 17;
with (obj) {
  // Erreur de syntaxe
  // Si ce n'est pas le mode strict, est-ce const x, ou est-ce plutôt
  // obj.x ? Il est impossible en général de le dire sans exécuter le
  // code, donc le nom ne peut pas être optimisé.
  x;
}
```

L'alternative consistant à affecter l'objet à une variable de nom court, puis à accéder à la propriété correspondante sur cette variable, est prête à remplacer `with`.

#### Évaluation sans fuite

En mode strict, [`eval` n'introduit pas de nouvelles variables dans la portée environnante <sup>(angl.)</sup>](https://whereswalden.com/2011/01/10/new-es5-strict-mode-support-new-vars-created-by-strict-mode-eval-code-are-local-to-that-code-only/). Hors mode strict, `eval("var x;")` introduit une variable `x` dans la fonction environnante ou dans la portée globale. Cela signifie que, en général, dans une fonction contenant un appel à `eval`, chaque nom ne se référant pas à un argument ou à une variable locale doit être associé à une définition particulière à l'exécution (parce que cet `eval` peut avoir introduit une nouvelle variable qui masque la variable externe). En mode strict, `eval` crée des variables uniquement pour le code évalué, donc `eval` ne peut pas affecter si un nom se réfère à une variable externe ou à une variable locale&nbsp;:

```js
var x = 17;
var evalX = eval("'use strict'; var x = 42; x;");
console.assert(x === 17);
console.assert(evalX === 42);
```

Que la chaîne de caractères passée à `eval()` soit évaluée en mode strict dépend de la manière dont `eval()` est invoqué ([évaluation directe ou indirecte](/fr/docs/Web/JavaScript/Reference/Global_Objects/eval#évaluation_directe_et_indirecte)).

#### Déclarations de fonctions à portée de bloc

La spécification du langage JavaScript, depuis ses débuts, n'autorisait pas les déclarations de fonctions imbriquées dans des instructions de bloc. Cependant, c'était si intuitif que la plupart des navigateurs l'ont implémenté comme une grammaire d'extension. Malheureusement, la sémantique des implémentations a divergé, et il est devenu impossible pour la spécification du langage de concilier toutes les implémentations. Par conséquent, les [déclarations de fonctions à portée de bloc](/fr/docs/Web/JavaScript/Reference/Statements/function#déclarations_de_fonctions_à_portée_de_bloc) ne sont définies explicitement qu'en mode strict (alors qu'elles étaient autrefois interdites en mode strict), tandis que le comportement en mode non strict reste divergent selon les navigateurs.

### Rendre `eval` et `arguments` plus simples

Le mode strict rend [`arguments`](/fr/docs/Web/JavaScript/Reference/Functions/arguments) et [`eval`](/fr/docs/Web/JavaScript/Reference/Global_Objects/eval) moins magiques de manière bizarre. Les deux impliquent un comportement assez magique hors du mode strict&nbsp;: `eval` pour ajouter ou supprimer des liaisons et pour modifier les valeurs des liaisons, et `arguments` pour synchroniser les arguments nommés avec ses propriétés indexées. Le mode strict fait de grands progrès pour traiter `eval` et `arguments` comme des mots-clés.

#### Empêcher la liaison ou l'affectation de `eval` et `arguments`

Les noms `eval` et `arguments` ne peuvent pas être liés ou affectés dans la syntaxe du langage. Toutes ces tentatives sont des erreurs de syntaxe&nbsp;:

```js-nolint example-bad
"use strict";
eval = 17;
arguments++;
++eval;
const obj = { set p(arguments) {} };
let eval;
try {
} catch (arguments) {}
function x(eval) {}
function arguments() {}
const y = function eval() {};
const f = new Function("arguments", "'use strict'; return 17;");
```

#### Pas de synchronisation entre les indices des paramètres et ceux de `arguments`

Le code en mode strict ne synchronise pas les indices de l'objet `arguments` avec chaque liaison de paramètre. Dans une fonction en mode non strict dont le premier argument est `arg`, affecter `arg` affecte également `arguments[0]`, et inversement (sauf si aucun argument n'a été fourni ou si `arguments[0]` est supprimé). Les objets `arguments` pour les fonctions en mode strict stockent les arguments originaux lors de l'appel de la fonction. `arguments[i]` ne suit pas la valeur du paramètre nommé correspondant, et un paramètre nommé ne suit pas la valeur dans `arguments[i]`.

```js
function f(a) {
  "use strict";
  a = 42;
  return [a, arguments[0]];
}
const pair = f(17);
console.assert(pair[0] === 42);
console.assert(pair[1] === 17);
```

### « Sécuriser » JavaScript

Le mode strict facilite l'écriture de JavaScript «&nbsp;sécurisé&nbsp;». Certains sites Web offrent désormais des moyens pour les utilisateur·ice·s d'écrire du JavaScript qui est exécuté par le site _au nom d'autres utilisateur·ice·s_. Le JavaScript dans les navigateurs peut accéder aux informations privées de l'utilisateur·ice, donc ce JavaScript doit être partiellement transformé avant d'être exécuté, afin de censurer l'accès aux fonctionnalités interdites. La flexibilité de JavaScript rend cela pratiquement impossible sans de nombreuses vérifications à l'exécution. Certaines fonctions du langage sont si omniprésentes que l'exécution de vérifications à l'exécution a un coût de performance considérable. Quelques ajustements du mode strict, plus l'exigence que le JavaScript envoyé par l'utilisateur·ice soit du code en mode strict et qu'il soit invoqué d'une certaine manière, réduisent considérablement le besoin de ces vérifications à l'exécution.

#### Pas de substitution de `this`

La valeur passée comme `this` à une fonction en mode strict n'est pas forcée à devenir un objet (c'est-à-dire «&nbsp;encapsulée&nbsp;»). Pour une fonction en mode non strict, `this` est toujours un objet&nbsp;: soit l'objet fourni, si appelé avec un `this` de type objet&nbsp;; soit la valeur encapsulée de `this`, si appelé avec un primitif comme `this`&nbsp;; soit l'objet global, si appelé avec `undefined` ou `null` comme `this`. (Utilisez {{JSxRef("Function/call", "call()")}}, {{JSxRef("Function/apply", "apply()")}}, ou {{JSxRef("Function/bind", "bind()")}} pour définir un `this` particulier.) Non seulement l'encapsulation automatique est un coût en termes de performance, mais exposer l'objet global dans les navigateurs est un risque pour la sécurité, car l'objet global donne accès à des fonctionnalités que les environnements JavaScript «&nbsp;sécurisés&nbsp;» doivent restreindre. Ainsi, pour une fonction en mode strict, le `this` défini n'est pas encapsulé dans un objet, et si non défini, `this` est `undefined` au lieu de {{JSxRef("globalThis")}}&nbsp;:

```js
"use strict";
function fonc() {
  return this;
}
console.assert(fonc() === undefined);
console.assert(fonc.call(2) === 2);
console.assert(fonc.apply(null) === null);
console.assert(fonc.call(undefined) === undefined);
console.assert(fonc.bind(true)() === true);
```

#### Supprimer les propriétés de parcours de pile

En mode strict, il n'est plus possible de «&nbsp;parcourir&nbsp;» la pile JavaScript. De nombreuses implémentations ont l'habitude de mettre en œuvre certaines fonctionnalités d'extension qui permettent de détecter l'appelant en amont d'une fonction. Lorsqu'une fonction `fonc` est en cours d'appel, [`fonc.caller`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Function/caller) est la fonction qui a le plus récemment appelé `fonc`, et [`fonc.arguments`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Function/arguments) est les `arguments` pour cet appel de `fonc`. Les deux extensions posent problème pour le JavaScript «&nbsp;sécurisé&nbsp;», car elles permettent au code «&nbsp;sécurisé&nbsp;» d'accéder aux fonctions «&nbsp;privilégiées&nbsp;» et à leurs arguments (potentiellement non sécurisés). Si `fonc` est en mode strict, `fonc.caller` et `fonc.arguments` sont des propriétés qui lèvent une erreur lorsqu'elles sont définies ou récupérées&nbsp;:

```js
function restreinte() {
  "use strict";
  restreinte.caller; // lève une TypeError
  restreinte.arguments; // lève une TypeError
}
function invocateurPrivilegie() {
  return restreinte();
}
invocateurPrivilegie();
```

De même, [`arguments.callee`](/fr/docs/Web/JavaScript/Reference/Functions/arguments/callee) n'est plus pris en charge. En mode négligent, `arguments.callee` fait référence à la fonction englobante. Ce cas d'utilisation n'est pas pertinent&nbsp;: nommez la fonction englobante&nbsp;! De plus, `arguments.callee` entrave considérablement les optimisations telles que l'incise des fonctions, car il faut pouvoir fournir une référence à la fonction qui n'est pas mise en incise si l'on accède à `arguments.callee`. Pour les fonctions en mode strict, `arguments.callee` est une propriété non supprimable qui lève une erreur lorsqu'elle est définie ou récupérée&nbsp;:

```js
"use strict";
function f() {
  return arguments.callee;
}
f(); // lève une TypeError
```

### Préparer JavaScript pour l'avenir

#### Mots réservés supplémentaires

Les [mots réservés](/fr/docs/Web/JavaScript/Reference/Lexical_grammar#mots_réservés) sont des identificateurs qui ne peuvent pas être utilisés comme noms de variables. Le mode strict réserve davantage de noms que le mode négligent, certains étant déjà utilisés dans le langage, et d'autres étant réservés pour l'avenir afin de faciliter la mise en œuvre des extensions de syntaxe futures.

- `implements`
- `interface`
- {{JSxRef("let")}}
- `package`
- `private`
- `protected`
- `public`
- [`static`](/fr/docs/Web/JavaScript/Reference/Classes/static)
- {{JSxRef("yield")}}

## Passer au mode strict

Le mode strict a été conçu de manière à ce que la transition vers celui-ci puisse se faire progressivement. Il est possible de modifier chaque fichier individuellement et même de passer le code en mode strict jusqu'au niveau de granularité des fonctions.

Vous pouvez migrer une base de code vers le mode strict en ajoutant d'abord `"use strict"` à un morceau de code source, puis en corrigeant toutes les erreurs d'exécution, tout en faisant attention aux différences sémantiques.

### Erreurs de syntaxe

Lors de l'ajout de `'use strict';`, les cas suivants lèvent une {{JSxRef("SyntaxError")}} avant l'exécution du script&nbsp;:

- La syntaxe octale `const n = 023;`
- L'instruction {{JSxRef("with")}}
- L'utilisation de {{JSxRef("delete")}} sur un nom de variable `delete myVariable`;
- L'utilisation de [`eval`](/fr/docs/Web/JavaScript/Reference/Global_Objects/eval) ou [`arguments`](/fr/docs/Web/JavaScript/Reference/Functions/arguments) comme nom de variable ou d'argument de fonction
- L'utilisation de l'un des nouveaux [mots-clés réservés](/fr/docs/Web/JavaScript/Reference/Lexical_grammar#reserved_words) (en prévision des futures fonctionnalités du langage)&nbsp;: `implements`, `interface`, `let`, `package`, `private`, `protected`, `public`, `static` et `yield`
- La déclaration de deux paramètres de fonction portant le même nom `function f(a, b, b) {}`
- La déclaration du même nom de propriété deux fois dans un littéral d'objet `{a: 1, b: 3, a: 7}`. Cette contrainte a été supprimée par la suite ([bogue 1041128 <sup>(angl.)</sup>](https://bugzil.la/1041128)).

Ces erreurs sont utiles, car elles révèlent des erreurs évidentes ou de mauvaises pratiques. Elles se produisent avant l'exécution du code, ce qui les rend facilement détectables tant que le code est analysé par le moteur d'exécution.

### Nouvelles erreurs d'exécution

JavaScript échoue silencieusement dans les contextes où ce qui est fait doit être une erreur. Le mode strict lève une exception dans de tels cas. Si votre base de code contient de tels cas, des tests sont nécessaires pour s'assurer que rien n'est cassé. Vous pouvez vérifier ces erreurs au niveau de granularité des fonctions.

- L'affectation à une variable non déclarée lève une {{JSxRef("ReferenceError")}}. Cela a pour effet de créer une propriété sur l'objet global, ce qui est rarement le comportement attendu. Si vous voulez vraiment définir une valeur sur l'objet global, affectez-la explicitement comme propriété de `globalThis`.
- L'échec de l'affectation à une propriété d'objet (par exemple, si elle est en lecture seule) lève une {{JSxRef("TypeError")}}. En mode non strict, cela échoue silencieusement.
- La suppression d'une propriété non supprimable lève une {{JSxRef("TypeError")}}. En mode non strict, cela échoue silencieusement.
- L'accès à [`arguments.callee`](/fr/docs/Web/JavaScript/Reference/Functions/arguments/callee), [`strictFunction.caller`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Function/caller), ou [`strictFunction.arguments`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Function/arguments) lève une {{JSxRef("TypeError")}} si la fonction est en mode strict. Si vous utilisez `arguments.callee` pour appeler la fonction de manière récursive, vous pouvez utiliser une expression de fonction nommée à la place.

### Différences sémantiques

Ces différences sont très subtiles. Il est possible qu'une suite de tests ne détecte pas ce genre de différence subtile. Un examen attentif de votre base de code est probablement nécessaire pour s'assurer que ces différences n'affectent pas la sémantique de votre code. Heureusement, cet examen attentif peut être effectué progressivement à l'échelle des fonctions.

- `this`
  - : En mode négligent, les appels de fonction comme `f()` passent l'objet global comme valeur de `this`. En mode strict, il est maintenant `undefined`. Lorsque qu'une fonction est appelée avec [`call`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Function/call) ou [`apply`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Function/apply), si la valeur est une valeur primitive, celle-ci est encapsulée dans un objet (ou l'objet global pour `undefined` et `null`). En mode strict, la valeur est passée directement sans conversion ni remplacement.
- `arguments`
  - : En mode négligent, la modification d'une valeur dans l'objet `arguments` modifie l'argument nommé correspondant. Cela complique les optimisations pour les moteurs JavaScript et rend le code plus difficile à lire/comprendre. En mode strict, l'objet `arguments` est créé et initialisé avec les mêmes valeurs que les arguments nommés, mais les modifications apportées à l'objet `arguments` ou aux arguments nommés ne se reflètent pas l'une dans l'autre.
- `eval`
  - : Le code en mode strict, `eval` ne crée pas de nouvelle variable dans la portée à partir de laquelle il a été appelé. De plus, bien sûr, en mode strict, la chaîne de caractères est évaluée avec les règles du mode strict. Des tests approfondis doivent être effectués pour s'assurer que rien ne se casse. Ne pas utiliser `eval` si vous n'en avez pas vraiment besoin peut être une autre solution pragmatique.
- Déclarations de fonction à portée de bloc
  - : En mode négligent, une déclaration de fonction à l'intérieur d'un bloc peut être visible en dehors du bloc et même appelable. En mode strict, une déclaration de fonction à l'intérieur d'un bloc n'est visible qu'à l'intérieur du bloc.

## Spécifications

{{Specifications}}

## Voir aussi

- Le guide [des modules JavaScript](/fr/docs/Web/JavaScript/Guide/Modules)
- [La grammaire lexicale](/fr/docs/Web/JavaScript/Reference/Lexical_grammar)
