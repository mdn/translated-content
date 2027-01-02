---
title: Précédence des opérateurs
slug: Web/JavaScript/Reference/Operators/Operator_precedence
l10n:
  sourceCommit: b251b9bd2932d837806d743051b60aeab778d0f1
---

La **précédence des opérateurs** détermine l'ordre dans lequel les opérateurs sont évalués. Les opérateurs avec la plus haute précédence sont évalués en premier.

{{InteractiveExample("Démonstration JavaScript&nbsp;: la précédence des opérateurs")}}

```js interactive-example
console.log(3 + 4 * 5); // 3 + 20
// Résultat attendu : 23

console.log(4 * 3 ** 2); // 4 * 9
// Résultat attendu : 36

let a;
let b;

console.log((a = b = 5));
// Résultat attendu : 5
```

## Précédence et associativité

Considérons une expression décrite par la représentation ci-dessous, où `OP1` et `OP2` sont des espaces réservés pour des opérateurs.

```plain
a OP1 b OP2 c
```

La combinaison ci-dessus a deux interprétations possibles&nbsp;:

```plain
(a OP1 b) OP2 c
a OP1 (b OP2 c)
```

Le choix de l'interprétation par le langage dépend de l'identité de `OP1` et `OP2`.

Si `OP1` et `OP2` ont des niveaux de précédence différents (voir le tableau ci-dessous), l'opérateur avec la _précédence_ la plus élevée est évalué en premier et l'associativité n'a pas d'importance. Observez comment la multiplication a une précédence plus élevée que l'addition et est exécutée en premier, même si l'addition est écrite en premier dans le code.

```js-nolint
console.log(3 + 10 * 2); // 23
console.log(3 + (10 * 2)); // 23, car les parenthèses ici sont superflues
console.log((3 + 10) * 2); // 26, car les parenthèses changent l'ordre
```

Pour les opérateurs ayant la même précédence, le langage les regroupe selon leur _affectation_. _L'affectation à gauche_ (de gauche à droite) signifie qu'elle est interprétée comme `(a OP1 b) OP2 c`, tandis que _l'affectation à droite_ (de droite à gauche) signifie qu'elle est interprétée comme `a OP1 (b OP2 c)`. Les opérateurs d'affectation sont associatifs à droite, donc vous pouvez écrire&nbsp;:

```js
a = b = 5; // équivalent à a = (b = 5);
```

avec le résultat attendu que `a` et `b` obtiennent la valeur 5. C'est dû au fait que l'opérateur d'affectation retourne la valeur qui est affectée. D'abord, `b` est défini à 5. Ensuite, `a` est également défini à 5 — la valeur de retour de `b = 5`, c'est-à-dire l'opérande droit de l'affectation.

À titre d'autre exemple, l'opérateur d'exponentiation unique a une associativité à droite, tandis que les autres opérateurs arithmétiques ont une associativité à gauche.

```js-nolint
const a = 4 ** 3 ** 2; // Équivaut à 4 ** (3 ** 2); évalue à 262144
const b = 4 / 3 / 2; // Équivaut à (4 / 3) / 2; évalue à 0.6666...
```

Les opérateurs sont d'abord regroupés par précédence, puis, pour les opérateurs adjacents ayant la même précédence, par associativité. Ainsi, lorsqu'on mélange division et exponentiation, l'exponentiation vient toujours avant la division. Par exemple, `2 ** 3 / 3 ** 2` donne 0.8888888888888888, car c'est équivalent à `(2 ** 3) / (3 ** 2)`.

Pour les opérateurs unaires préfixés, supposons que nous ayons le modèle suivant&nbsp;:

```plain
OP1 a OP2 b
```

où `OP1` est un opérateur unaire préfixé et `OP2` est un opérateur binaire. Si `OP1` a une précédence plus élevée que `OP2`, alors il est regroupé comme `(OP1 a) OP2 b`&nbsp;; sinon, c'est `OP1 (a OP2 b)`.

```js
const a = 1;
const b = 2;
typeof a + b; // Équivalent à (typeof a) + b; résultat attendu : "number2"
```

Si l'opérateur unaire est sur le second opérande&nbsp;:

```plain
a OP2 OP1 b
```

Alors l'opérateur binaire `OP2` doit avoir une précédence inférieure à celle de l'opérateur unaire `OP1` pour qu'il soit regroupé comme `a OP2 (OP1 b)`. Par exemple, ce qui suit est invalide&nbsp;:

```js-nolint example-bad
function* toto() {
  a + yield 1;
}
```

Comme `+` a une précédence plus élevée que {{JSxRef("yield")}}, cela devient `(a + yield) 1` — mais comme `yield` est un [mot réservé](/fr/docs/Web/JavaScript/Reference/Lexical_grammar#mots-clés) dans les fonctions génératrices, c'est une erreur de syntaxe. Heureusement, la plupart des opérateurs unaires ont une précédence plus élevée que les opérateurs binaires et ne souffrent pas de ce piège.

Si nous avons deux opérateurs unaires préfixés&nbsp;:

```plain
OP1 OP2 a
```

Alors l'opérateur unaire le plus proche de l'opérande, `OP2`, doit avoir une précédence plus élevée que `OP1` pour qu'il soit regroupé comme `OP1 (OP2 a)`. Il est possible d'obtenir l'inverse et de finir avec `(OP1 OP2) a`&nbsp;:

```js-nolint example-bad
async function* toto() {
  await yield 1;
}
```

Comme {{JSxRef("await")}} a une précédence plus élevée que {{JSxRef("yield")}}, cela devient `(await yield) 1`, ce qui attend un identifiant appelé `yield`, et une erreur de syntaxe. De même, si vous avez `new !A;`, comme `!` a une précédence inférieure à `new`, cela devient `(new !) A`, ce qui est évidemment invalide. (Ce code semble de toute façon absurde à écrire, puisque `!A` produit toujours un booléen, et non une fonction constructeur.)

Pour les opérateurs unaires suffixés (à savoir, `++` et `--`), les mêmes règles s'appliquent. Heureusement, les deux opérateurs ont une précédence plus élevée que tout opérateur binaire, donc le regroupement est toujours celui auquel vous vous attendez. De plus, comme `++` évalue à une _valeur_, et non à une _référence_, vous ne pouvez pas non plus chaîner plusieurs incréments.

```js-nolint example-bad
let a = 1;
a++++; // SyntaxError: Invalid left-hand side in postfix operation.
```

La précédence des opérateurs est traitée _récursivement_. Par exemple, considérez cette expression&nbsp;:

```js-nolint
1 + 2 ** 3 * 4 / 5 >> 6
```

En premier lieu, nous regroupons les opérateurs ayant des précédences différentes par niveaux de précédence décroissants.

1. L'opérateur `**` a la plus haute précédence, donc il est regroupé en premier.
2. En regardant autour de l'expression `**`, il y a `*` à droite et `+` à gauche. `*` a une précédence plus élevée, donc il est regroupé en premier. `*` et `/` ont la même précédence, donc nous les regroupons ensemble pour l'instant.
3. En regardant autour de l'expression `*`/`/` regroupée au point 2, comme `+` a une précédence plus élevée que `>>`, le premier est regroupé.

```js-nolint
   (1 + ( (2 ** 3) * 4 / 5) ) >> 6
// │    │ └─ 1. ─┘        │ │
// │    └────── 2. ───────┘ │
// └────────── 3. ──────────┘
```

Dans le groupe `*`/`/`, comme ils sont tous deux associatifs à gauche, l'opérande de gauche est regroupée.

```js-nolint
   (1 + ( ( (2 ** 3) * 4 ) / 5) ) >> 6
// │    │ │ └─ 1. ─┘     │    │ │
// │    └─│─────── 2. ───│────┘ │
// └──────│───── 3. ─────│──────┘
//        └───── 4. ─────┘
```

Notez que la précédence et l'associativité des opérateurs n'affectent que l'ordre d'évaluation des _opérateurs_ (le regroupement implicite), mais pas l'ordre d'évaluation des _opérandes_. Les opérandes sont toujours évaluées de gauche à droite. Les expressions de plus haute précédence sont toujours évaluées en premier, et leurs résultats sont ensuite composés selon l'ordre de précédence des opérateurs.

```js-nolint
function echo(name, num) {
  console.log(`Évaluation du côté ${name}`);
  return num;
}
// L'opérateur d'exponentiation (**) est associatif à droite,
// mais toutes les expressions d'appel (echo()), qui ont une précédence plus élevée,
// sont évaluées avant que ** ne le soit
console.log(echo("gauche", 4) ** echo("milieu", 3) ** echo("droite", 2));
// Évaluation du côté gauche
// Évaluation du côté milieu
// Évaluation du côté droite
// 262144

// L'opérateur d'exponentiation (**) a une précédence plus élevée que la division (/),
// mais l'évaluation commence toujours par l'opérande de gauche
console.log(echo("gauche", 4) / echo("milieu", 3) ** echo("droite", 2));
// Évaluation du côté gauche
// Évaluation du côté milieu
// Évaluation du côté droite
// 0.4444444444444444
```

Si vous êtes familier avec les arbres binaires, considérez-le comme un [parcours en post-ordre <sup>(angl.)</sup>](https://en.wikipedia.org/wiki/Tree_traversal#Post-order,_LRN).

```plain
                /
       ┌────────┴────────┐
echo("gauche", 4)        **
                ┌────────┴────────┐
        echo("milieu", 3)  echo("droite", 2)
```

Une fois que tous les opérateurs ont été correctement regroupés, les opérateurs binaires forment un arbre binaire. L'évaluation commence à partir du groupe le plus externe — qui est l'opérateur avec la plus basse précédence (`/` dans ce cas). L'opérande gauche de cet opérateur est évaluée en premier, ce qui peut être composé d'opérateurs de plus haute précédence (comme une expression d'appel `echo("gauche", 4)`). Après que l'opérande gauche a été évaluée, l'opérande droite est évaluée de la même manière. Par conséquent, tous les nœuds feuilles — les appels `echo()` — sont visités de gauche à droite, indépendamment de la précédence des opérateurs qui les relient.

## Court-circuiter

Dans la section précédente, nous avons dit «&nbsp;les expressions de plus haute précédence sont toujours évaluées en premier&nbsp;» — c'est généralement vrai, mais il faut le modifier en tenant compte du _court-circuit_, auquel cas un opérande peut ne pas être évalué du tout.

Le _court-circuit_ est un terme technique pour désigner l'évaluation conditionnelle. Par exemple, dans l'expression `a && (b + c)`, si `a` est {{Glossary("falsy")}}, alors la sous-expression `(b + c)` n'est même pas évaluée, même si elle est regroupée et a donc une précédence plus élevée que `&&`. On peut dire que l'opérateur ET logique (`&&`) est «&nbsp;court-circuité&nbsp;». Outre le ET logique, d'autres opérateurs envoyant au court-circuit incluent le OU logique (`||`), la coalescence des nuls (`??`) et le chaînage optionnel (`?.`).

```js-nolint
a || (b * c); // évalue d'abord `a`, puis produit `a` si `a` est « équivalent à vrai »
a && (b < c); // évalue d'abord `a`, puis produit `a` si `a` est « équivalent à faux »
a ?? (b || c); // évalue d'abord `a`, puis produit `a` si `a` n'est ni `null` ni `undefined`
a?.b.c; // évalue d'abord `a`, puis produit `undefined` si `a` est `null` ou `undefined`
```

Lors de l'évaluation d'un opérateur court-circuité, l'opérande gauche est toujours évaluée. L'opérande droite n'est évaluée que si l'opérande gauche ne peut pas déterminer le résultat de l'opération.

> [!NOTE]
> Le comportement du court-circuit est intégré à ces opérateurs. Les autres opérateurs évaluent _toujours_ les deux opérandes, même si ce n'est pas réellement utile — par exemple, `NaN * toto()` appelle toujours `toto`, même lorsque le résultat n'est jamais autre chose que `NaN`.

Le modèle précédent d'un parcours en post-ordre reste valable. Cependant, après que le sous-arbre gauche d'un opérateur court-circuité a été visité, le langage décide si l'opérande droite doit être évaluée. Sinon (par exemple, parce que l'opérande gauche de `||` est déjà «&nbsp;équivalente à vrai&nbsp;»), le résultat est directement produit sans visiter le sous-arbre droit.

Considérons ce cas&nbsp;:

```js-nolint
function A() { console.log('appel de A'); return false; }
function B() { console.log('appel de B'); return false; }
function C() { console.log('appel de C'); return true; }

console.log(C() || B() && A());

// Journalise :
// appel de C
// true
```

Seule `C()` est évaluée, malgré le fait que `&&` ait une priorité plus élevée. Cela ne signifie pas que `||` a une priorité plus élevée dans ce cas — c'est exactement _parce que_ `(B() && A())` a une priorité plus élevée qu'il est négligé dans son ensemble. Si on le réorganise ainsi&nbsp;:

```js-nolint
console.log(A() && B() || C());
// Journalise :
// appel de A
// appel de C
// true
```

Alors l'effet de court-circuit de `&&` ne fait qu'empêcher `B()` d'être évalué, mais comme `A() && B()` dans son ensemble est `false`, `C()` est quand même évalué.

Cependant, notez que le court-circuit ne change pas le résultat final de l'évaluation. Il n'affecte que l'évaluation des _opérandes_, pas la manière dont les _opérateurs_ sont regroupés — si l'évaluation des opérandes n'a pas d'effets secondaires (par exemple, journaliser dans la console, affecter des variables, lancer une erreur), le court-circuit n'est pas du tout observable.

Les équivalents d'affectation de ces opérateurs ([`&&=`](/fr/docs/Web/JavaScript/Reference/Operators/Logical_AND_assignment), [`||=`](/fr/docs/Web/JavaScript/Reference/Operators/Logical_OR_assignment), [`??=`](/fr/docs/Web/JavaScript/Reference/Operators/Nullish_coalescing_assignment)) sont également envoyés au court-circuit. Ils le sont de manière à ce que l'affectation ne se produise pas du tout.

## Tableau

Le tableau suivant répertorie les opérateurs par ordre de précédence, de la plus élevée (18) à la plus basse (1).

Quelques remarques générales sur le tableau&nbsp;:

1. Toute la syntaxe incluse ici n'est pas forcément des [«&nbsp;opérateurs&nbsp;» au sens strict](/fr/docs/Web/JavaScript/Reference/Operators#que_sont_les_opérateurs). Par exemple, l'opérateur de propagation `...` et la flèche `=>` ne sont généralement pas considérés comme des opérateurs. Cependant, nous les avons inclus pour montrer à quel point ils se lient par rapport aux autres opérateurs/expressions.
2. Certains opérateurs ont des opérandes qui nécessitent des expressions plus étroites que celles produites par des opérateurs de précédence plus élevée. Par exemple, le côté droit de l'accès aux membres `.` (précédence 17) doit être un identifiant au lieu d'une expression regroupée. Le côté gauche de la flèche `=>` (précédence 2) doit être une liste d'arguments ou un identifiant unique au lieu d'une expression quelconque.
3. Certains opérateurs ont des opérandes qui acceptent des expressions plus larges que celles produites par des opérateurs de précédence plus élevée. Par exemple, l'expression entre crochets de la notation par crochets `[ … ]` (précédence 17) peut être n'importe quelle expression, même celles jointes par des virgules (précédence 1). Ces opérateurs agissent comme si cet opérande est «&nbsp;automatiquement regroupé&nbsp;». Dans ce cas, nous omettons l'associativité.

<table class="fullwidth-table">
  <tbody>
    <tr>
      <th>Précédence</th>
      <th>Associativité</th>
      <th>Opérateurs individuels</th>
      <th>Notes</th>
    </tr>
    <tr>
      <td>18&nbsp;: grouper</td>
      <td>n/a</td>
      <td>{{JSxRef("Operators/Grouping", "Grouper", "", 1)}}<br><code>(x)</code></td>
      <td>[1]</td>
    </tr>
    <tr>
      <td rowspan="6">17&nbsp;: accesseur et appel</td>
      <td rowspan="2">
        de gauche à droite
      </td>
      <td>{{JSxRef("Operators/Property_accessors#notation_avec_point", "Accès à un membre",, 1)}}<br><code>x.y</code></td>
      <td rowspan="2">[2]</td>
    </tr>
    <tr>
      <td>{{JSxRef("Operators/Optional_chaining", "Chaînage optionnel", "", 1)}}<br><code>x?.y</code></td>
    </tr>
    <tr>
      <td rowspan="4">n/a</td>
      <td>
        {{JSxRef("Operators/Property_accessors#notation_avec_crochets", "Accès à un membre calculé",, 1)}}<br><code>x[y]</code>
      </td>
      <td>[3]</td>
    </tr>
    <tr>
      <td>{{JSxRef("new")}} avec liste d'arguments<br><code>new x(y)</code></td>
      <td rowspan="3">[4]</td>
    </tr>
    <tr>
      <td>
        <a href="/fr/docs/Web/JavaScript/Reference/Operators/Function_call">Appel de fonction</a><br><code>x(y)</code>
      </td>
    </tr>
    <tr>
      <td>{{JSxRef("Operators/import", "import(x)")}}</td>
    </tr>
    <tr>
      <td>16&nbsp;: new</td>
      <td>n/a</td>
      <td>{{JSxRef("new")}} sans liste d'arguments<br><code>new x</code></td>
    </tr>
    <tr>
      <td rowspan="2">15&nbsp;: opérateurs suffixés</td>
      <td rowspan="2">n/a</td>
      <td>
        {{JSxRef("Operators/Increment", "Incrément suffixé", "", 1)}}<br><code>x++</code>
      </td>
      <td rowspan="2">[5]</td>
    </tr>
    <tr>
      <td>
        {{JSxRef("Operators/Decrement", "Décrément suffixé", "", 1)}}<br><code>x--</code>
      </td>
    </tr>
    <tr>
      <td rowspan="10">14&nbsp;: opérateurs préfixés</td>
      <td rowspan="10">n/a</td>
      <td>
        {{JSxRef("Operators/Increment", "Incrément préfixé", "", 1)}}<br><code>++x</code>
      </td>
      <td rowspan="2">[6]</td>
    </tr>
    <tr>
      <td>
        {{JSxRef("Operators/Decrement", "Décrément préfixé", "", 1)}}<br><code>--x</code>
      </td>
    </tr>
    <tr>
      <td>
        {{JSxRef("Operators/Logical_NOT", "NON logique", "", 1)}}<br><code>!x</code>
      </td>
    </tr>
    <tr>
      <td>
        {{JSxRef("Operators/Bitwise_NOT", "NON binaire", "", 1)}}<br><code>~x</code>
      </td>
    </tr>
    <tr>
      <td>
        {{JSxRef("Operators/Unary_plus", "Plus unaire", "", 1)}}<br><code>+x</code>
      </td>
    </tr>
    <tr>
      <td>
        {{JSxRef("Operators/Unary_negation", "Négation unaire", "", 1)}}<br><code>-x</code>
      </td>
    </tr>
    <tr>
      <td>{{JSxRef("Operators/typeof", "typeof x")}}</td>
    </tr>
    <tr>
      <td>{{JSxRef("Operators/void", "void x")}}</td>
    </tr>
    <tr>
      <td>{{JSxRef("Operators/delete", "delete x")}}</td>
      <td>[7]</td>
    </tr>
    <tr>
      <td>{{JSxRef("Operators/await", "await x")}}</td>
    </tr>
    <tr>
      <td>13&nbsp;: exponentiation</td>
      <td>de droite à gauche</td>
      <td>
        {{JSxRef("Operators/Exponentiation", "Exponentiation", "", 1)}}<br><code>x ** y</code>
      </td>
      <td>[8]</td>
    </tr>
    <tr>
      <td rowspan="3">12&nbsp;: opérateurs multiplicatifs</td>
      <td rowspan="3">de gauche à droite</td>
      <td>
        {{JSxRef("Operators/Multiplication", "Multiplication", "", 1)}}<br><code>x * y</code>
      </td>
    </tr>
    <tr>
      <td>
        {{JSxRef("Operators/Division", "Division", "", 1)}}<br><code>x / y</code>
      </td>
    </tr>
    <tr>
      <td>
        {{JSxRef("Operators/Remainder", "Reste", "", 1)}}<br><code>x % y</code>
      </td>
    </tr>
    <tr>
      <td rowspan="2">11&nbsp;: opérateurs additifs</td>
      <td rowspan="2">de gauche à droite</td>
      <td>
        {{JSxRef("Operators/Addition", "Addition", "", 1)}}<br><code>x + y</code>
      </td>
    </tr>
    <tr>
      <td>
        {{JSxRef("Operators/Subtraction", "Soustraction", "", 1)}}<br><code>x - y</code>
      </td>
    </tr>
    <tr>
      <td rowspan="3">10&nbsp;: décalage binaire</td>
      <td rowspan="3">de gauche à droite</td>
      <td>
        {{JSxRef("Operators/Left_shift", "Décalage à gauche", "", 1)}}<br><code>x &#x3C;&#x3C; y</code>
      </td>
    </tr>
    <tr>
      <td>
        {{JSxRef("Operators/Right_shift", "Décalage à droite", "", 1)}}<br><code>x >> y</code>
      </td>
    </tr>
    <tr>
      <td>
        {{JSxRef("Operators/Unsigned_right_shift", "Décalage à droite sans signe", "", 1)}}<br><code>x >>> y</code>
      </td>
    </tr>
    <tr>
      <td rowspan="6">9&nbsp;: opérateurs relationnels</td>
      <td rowspan="6">de gauche à droite</td>
      <td>
        {{JSxRef("Operators/Less_than", "Inférieur strict", "", 1)}}<br><code>x &#x3C; y</code>
      </td>
    </tr>
    <tr>
      <td>
        {{JSxRef("Operators/Less_than_or_equal", "Inférieur ou égal", "", 1)}}<br><code>x &#x3C;= y</code>
      </td>
    </tr>
    <tr>
      <td>
        {{JSxRef("Operators/Greater_than", "Supérieur strict", "", 1)}}<br><code>x > y</code>
      </td>
    </tr>
    <tr>
      <td>
        {{JSxRef("Operators/Greater_than_or_equal", "Supérieur ou égal", "", 1)}}<br><code>x >= y</code>
      </td>
    </tr>
    <tr>
      <td>{{JSxRef("Operators/in", "x in y")}}</td>
    </tr>
    <tr>
      <td>{{JSxRef("Operators/instanceof", "x instanceof y")}}</td>
    </tr>
    <tr>
      <td rowspan="4">8&nbsp;: opérateurs d'égalité</td>
      <td rowspan="4">de gauche à droite</td>
      <td>
        {{JSxRef("Operators/Equality", "Égalité", "", 1)}}<br><code>x == y</code>
      </td>
    </tr>
    <tr>
      <td>
        {{JSxRef("Operators/Inequality", "Inégalité", "", 1)}}<br><code>x != y</code>
      </td>
    </tr>
    <tr>
      <td>
        {{JSxRef("Operators/Strict_equality", "Égalité stricte", "", 1)}}<br><code>x === y</code>
      </td>
    </tr>
    <tr>
      <td>
        {{JSxRef("Operators/Strict_inequality", "Inégalité stricte", "", 1)}}<br><code>x !== y</code>
      </td>
    </tr>
    <tr>
      <td>7&nbsp;: ET binaire</td>
      <td>de gauche à droite</td>
      <td>
        {{JSxRef("Operators/Bitwise_AND", "ET binaire", "", 1)}}<br><code>x &#x26; y</code>
      </td>
    </tr>
    <tr>
      <td>6&nbsp;: XOR binaire</td>
      <td>de gauche à droite</td>
      <td>
        {{JSxRef("Operators/Bitwise_XOR", "XOR binaire", "", 1)}}<br><code>x ^ y</code>
      </td>
    </tr>
    <tr>
      <td>5&nbsp;: OU binaire</td>
      <td>de gauche à droite</td>
      <td>
        {{JSxRef("Operators/Bitwise_OR", "OU binaire", "", 1)}}<br><code>x | y</code>
      </td>
    </tr>
    <tr>
      <td>4&nbsp;: ET logique</td>
      <td>de gauche à droite</td>
      <td>
        {{JSxRef("Operators/Logical_AND", "ET logique", "", 1)}}<br><code>x &#x26;&#x26; y</code>
      </td>
    </tr>
    <tr>
      <td rowspan="2">3&nbsp;: OU logique, coalescence nulle</td>
      <td rowspan="2">de gauche à droite</td>
      <td>
        {{JSxRef("Operators/Logical_OR", "OU logique", "", 1)}}<br><code>x || y</code>
      </td>
    </tr>
    <tr>
      <td>
        {{JSxRef("Operators/Nullish_coalescing", "L'opérateur de coalescence des nulles", "", 1)}}<br><code>x ?? y</code>
      </td>
      <td>[9]</td>
    </tr>
    <tr>
      <td rowspan="21">2&nbsp;: affectation et divers</td>
      <td rowspan="16">de droite à gauche</td>
      <td>
        {{JSxRef("Operators/Assignment", "Affectation", "", 1)}}<br><code>x = y</code>
      </td>
      <td rowspan="16">[10]</td>
    </tr>
    <tr>
      <td>
        {{JSxRef("Operators/Addition_assignment", "Affectation après addition", "", 1)}}<br><code>x += y</code>
      </td>
    </tr>
    <tr>
      <td>
        {{JSxRef("Operators/Subtraction_assignment", "Affectation après soustraction", "", 1)}}<br><code>x -= y</code>
      </td>
    </tr>
    <tr>
      <td>
        {{JSxRef("Operators/Exponentiation_assignment", "Affectation après exponentiation", "", 1)}}<br><code>x **= y</code>
      </td>
    </tr>
    <tr>
      <td>
        {{JSxRef("Operators/Multiplication_assignment", "Affectation après multiplication", "", 1)}}<br><code>x *= y</code>
      </td>
    </tr>
    <tr>
      <td>
        {{JSxRef("Operators/Division_assignment", "Affectation après division", "", 1)}}<br><code>x /= y</code>
      </td>
    </tr>
    <tr>
      <td>
        {{JSxRef("Operators/Remainder_assignment", "Affectation après reste", "", 1)}}<br><code>x %= y</code>
      </td>
    </tr>
    <tr>
      <td>
        {{JSxRef("Operators/Left_shift_assignment", "Affectation après décalage à gauche", "", 1)}}<br><code>x &#x3C;&#x3C;= y</code>
      </td>
    </tr>
    <tr>
      <td>
        {{JSxRef("Operators/Right_shift_assignment", "Affectation après décalage à droite", "", 1)}}<br><code>x >>= y</code>
      </td>
    </tr>
    <tr>
      <td>
        {{JSxRef("Operators/Unsigned_right_shift_assignment", "Affectation après décalage à droite sans signe", "", 1)}}<br><code>x >>>= y</code>
      </td>
    </tr>
    <tr>
      <td>
        {{JSxRef("Operators/Bitwise_AND_assignment", "Affectation après ET binaire", "", 1)}}<br><code>x &#x26;= y</code>
      </td>
    </tr>
    <tr>
      <td>
        {{JSxRef("Operators/Bitwise_XOR_assignment", "Affectation après XOR binaire", "", 1)}}<br><code>x ^= y</code>
      </td>
    </tr>
    <tr>
      <td>
        {{JSxRef("Operators/Bitwise_OR_assignment", "Affectation après OU binaire", "", 1)}}<br><code>x |= y</code>
      </td>
    </tr>
    <tr>
      <td>
        {{JSxRef("Operators/Logical_AND_assignment", "Affectation après ET logique", "", 1)}}<br><code>x &#x26;&#x26;= y</code>
      </td>
    </tr>
    <tr>
      <td>
        {{JSxRef("Operators/Logical_OR_assignment", "Affectation après OU logique", "", 1)}}<br><code>x ||= y</code>
      </td>
    </tr>
    <tr>
      <td>
        {{JSxRef("Operators/Nullish_coalescing_assignment", "Affectation après coalescence des nulles", "", 1)}}<br><code>x ??= y</code>
      </td>
    </tr>
    <tr>
      <td>de droite à gauche</td>
      <td>
        <a href="/fr/docs/Web/JavaScript/Reference/Operators/Conditional_operator">L'opérateur conditionnel (ternaire)</a><br><code>x ? y : z</code>
      </td>
      <td>[11]</td>
    </tr>
    <tr>
      <td>de droite à gauche</td>
      <td>
        <a href="/fr/docs/Web/JavaScript/Reference/Functions/Arrow_functions">Fonctions fléchées</a><br><code>x => y</code>
      </td>
      <td>[12]</td>
    </tr>
    <tr>
      <td rowspan="3">n/a</td>
      <td>{{JSxRef("Operators/yield", "yield x")}}</td>
    </tr>
    <tr>
      <td>{{JSxRef("Operators/yield*", "yield* x")}}</td>
    </tr>
    <tr>
      <td>
        <a href="/fr/docs/Web/JavaScript/Reference/Operators/Spread_syntax">L'opérateur de décomposition</a><br><code>...x</code>
      </td>
      <td>[13]</td>
    </tr>
    <tr>
      <td>1&nbsp;: virgule</td>
      <td>de gauche à droite</td>
      <td>
        {{JSxRef("Operators/Comma_operator", "L'opérateur virgule", "", 1)}}<br><code>x, y</code>
      </td>
    </tr>
  </tbody>
</table>

Remarques&nbsp;:

1. L'opérande peut être n'importe quelle expression.
2. Le «&nbsp;côté droit&nbsp;» doit être un identifiant.
3. Le «&nbsp;côté droit&nbsp;» peut être n'importe quelle expression.
4. Le «&nbsp;côté droit&nbsp;» est une liste séparée par des virgules de toute expression ayant une priorité > 1 (c'est-à-dire, pas des expressions virgule). Le constructeur d'une expression `new` ne peut pas être une chaîne de caractères optionnelle.
5. L'opérande doit être une cible d'affectation valide (identifiant ou accès à une propriété). Sa priorité signifie que `new Toto++` est `(new Toto)++` (une erreur de syntaxe) et non `new (Toto++)` (une «&nbsp;<i lang="en">TypeError: (Toto++) is not a constructor</i>&nbsp;»).
6. L'opérande doit être une cible d'affectation valide (identifiant ou accès à une propriété).
7. L'opérande ne peut pas être un identifiant ou un accès à un [élément privé](/fr/docs/Web/JavaScript/Reference/Classes/Private_elements).
8. Le côté gauche ne peut pas avoir une priorité de 14, sauf pour l'incrémentation et la décrémentation préfixées.
9. Les opérandes ne peuvent pas être un opérateur logique OU `||` ou logique ET `&&` sans regroupement.
10. Le «&nbsp;côté gauche&nbsp;» doit être une cible d'affectation valide (identifiant ou accès à une propriété).
11. L'associativité signifie que les deux expressions après `?` sont regroupées implicitement.
12. Le «&nbsp;côté gauche&nbsp;» est un identifiant unique ou une liste de paramètres entre parenthèses.
13. Valide uniquement à l'intérieur des littéraux d'objet, des littéraux de tableau ou des listes d'arguments.

La précédence des groupes 17 et 16 peut être un peu ambiguë. Voici quelques exemples pour clarifier.

- L'opérateur de chaînage optionnel peut toujours être remplacé par sa syntaxe respective sans la partie optionnelle (à l'exception de quelques cas particuliers où le chaînage optionnel est interdit). Par exemple, tout endroit qui accepte `a?.b` accepte également `a.b` et vice versa, et de même pour `a?.()`, `a()`, etc.
- Les expressions de membre et les expressions de membre calculées sont toujours substituables l'une pour l'autre.
- Les expressions d'appel et les expressions `import()` sont toujours substituables l'une pour l'autre.
- Il reste donc quatre classes d'expressions&nbsp;: l'accès aux membres, `new` avec des arguments, l'appel de fonction et `new` sans arguments.
  - Le «&nbsp;côté gauche&nbsp;» d'un accès à un membre peut être&nbsp;: un accès à un membre (`a.b.c`), `new` avec des arguments (`new a().b`), et un appel de fonction (`a().b`).
  - Le «&nbsp;côté gauche&nbsp;» de `new` avec des arguments peut être&nbsp;: un accès à un membre (`new a.b()`) et `new` avec des arguments (`new new a()()`).
  - Le «&nbsp;côté gauche&nbsp;» d'un appel de fonction peut être&nbsp;: un accès à un membre (`a.b()`), `new` avec des arguments (`new a()()`), et un appel de fonction (`a()()`).
  - L'opérande de `new` sans arguments peut être&nbsp;: un accès à un membre (`new a.b`), `new` avec des arguments (`new new a()`), et `new` sans arguments (`new new a`).
