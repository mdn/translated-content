---
title: Grammaire lexicale
slug: Web/JavaScript/Reference/Lexical_grammar
l10n:
  sourceCommit: 52efe757952fde32b197b8ae9395f8f2a3bc7a9f
---

Cette page décrit la grammaire lexicale de JavaScript. Le texte source JavaScript n'est qu'une séquence de caractères — pour que l'interpréteur puisse le comprendre, la chaîne de caractères doit être _analysée_ en une représentation plus structurée. La première étape de l'analyse est appelée [analyse lexicale <sup>(angl.)</sup>](https://en.wikipedia.org/wiki/Lexical_analysis), au cours de laquelle le texte est scanné de gauche à droite et converti en une séquence d'éléments d'entrée individuels et atomiques. Certains éléments d'entrée sont insignifiants pour l'interpréteur et sont supprimés après cette étape — ils incluent les [espaces blancs](#espaces_blancs) et les [commentaires](#commentaires). Les autres, y compris les [identifiants](#identifiants), les [mots-clés](#mots-clés), les [littéraux](#littéraux) et les signes de ponctuation (principalement les [opérateurs](/fr/docs/Web/JavaScript/Reference/Operators)), sont utilisés pour une analyse syntaxique plus approfondie. Les [terminateurs de ligne](#terminateurs_de_ligne) et les commentaires multi-lignes sont également syntaxiquement insignifiants, mais ils guident le processus [d'insertion automatique de points-virgules](#insertion_automatique_de_points-virgules) pour rendre certaines séquences de jetons invalides valides.

## Caractères de contrôle de format

Les caractères de contrôle de format n'ont pas de représentation visuelle mais sont utilisés pour contrôler l'interprétation du texte.

| Point de code | Nom                                                                         | Abréviation | Description                                                                                                                                                                             |
| ------------- | --------------------------------------------------------------------------- | ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `U+200C`      | Antiliant sans chasse (<i lang="en">zero width non-joiner</i> en anglais)   | \<ZWNJ>     | Placé entre des caractères pour empêcher qu'ils soient connectés par une ligature dans certaines langues ([Wikipédia](https://fr.wikipedia.org/wiki/Antiliant_sans_chasse)).            |
| `U+200D`      | Liant sans chasse (<i lang="en">zero width joiner</i> en anglais)           | \<ZWJ>      | Placé entre des caractères qui n'est normalement pas connectés pour les afficher comme connectés dans certaines langues ([Wikipédia](https://fr.wikipedia.org/wiki/Liant_sans_chasse)). |
| `U+FEFF`      | Indicateur d'ordre des octets (<i lang="en">byte order mark</i> en anglais) | \<BOM>      | Utilisé au début d'un script pour indiquer qu'il est en Unicode et quel est l'ordre des octets ([Wikipedia](https://fr.wikipedia.org/wiki/Indicateur_d%27ordre_des_octets)).            |

## Espaces blancs

Les caractères [d'espaces blancs](/fr/docs/Glossary/Whitespace) sont utilisés pour améliorer la lisibilité du texte source et séparer les jetons les uns des autres. Ces caractères sont généralement inutiles pour le fonctionnement du code. Les outils de [minification <sup>(angl.)</sup>](https://en.wikipedia.org/wiki/Minification_%28programming%29) sont souvent utilisés pour supprimer les espaces afin de réduire la quantité de données à transférer.

| Point de code | Nom                                                               | Abréviation | Description                                                                                                                      | Séquence d'échappement |
| ------------- | ----------------------------------------------------------------- | ----------- | -------------------------------------------------------------------------------------------------------------------------------- | ---------------------- |
| U+0009        | Tabulation (horizontale)                                          | \<HT>       | Tabulation horizontale                                                                                                           | \t                     |
| U+000B        | Tabulation verticale                                              | \<VT>       | Tabulation verticale                                                                                                             | \v                     |
| U+000C        | Caractère de saut de page (<i lang="en">form feed</i> en anglais) | \<FF>       | Caractère de contrôle pour le saut de page ([Wikipédia <sup>(angl.)</sup>](https://en.wikipedia.org/wiki/Page_break#Form_feed)). | \f                     |
| U+0020        | Espace sécable (<i lang="en">space</i> en anglais)                | \<SP>       | Espace sécable                                                                                                                   |                        |
| U+00A0        | Espace insécable (<i lang="en">no-break space</i> en anglais)     | \<NBSP>     | Espace insécable                                                                                                                 |                        |
| Autres        | Autres caractères d'espaces Unicode                               | \<USP>      | [Caractères de la catégorie générale «&nbsp;Space_Separator&nbsp;» sur Wikipédia <sup>(angl.)</sup>][space separator set]        |                        |

[space separator set]: https://util.unicode.org/UnicodeJsps/list-unicodeset.jsp?a=%5Cp%7BGeneral_Category%3DSpace_Separator%7D

> [!NOTE]
> Parmi ces [caractères ayant la propriété «&nbsp;White_Space&nbsp;» mais n'étant pas dans la catégorie générale «&nbsp;Space_Separator&nbsp;» <sup>(angl.)</sup>](https://util.unicode.org/UnicodeJsps/list-unicodeset.jsp?a=%5Cp%7BWhite_Space%7D%26%5CP%7BGeneral_Category%3DSpace_Separator%7D), U+0009, U+000B et U+000C sont toujours considérés comme des espaces en JavaScript&nbsp;; U+0085 NEXT LINE n'a aucun rôle particulier&nbsp;; les autres deviennent l'ensemble des [terminateurs de lignes](#terminateurs_de_lignes).

> [!NOTE]
> Les modifications apportées à la norme Unicode utilisée par le moteur JavaScript peuvent affecter le comportement des programmes. Par exemple, ES2016 a mis à jour la norme Unicode de référence de la version 5.1 à la version 8.0.0, ce qui a entraîné le déplacement de U+180E MONGOLIAN VOWEL SEPARATOR de la catégorie «&nbsp;Space_Separator&nbsp;» à la catégorie «&nbsp;Format (Cf)&nbsp;», et l'a rendu non blanc. Par conséquent, le résultat de [`"\u180E".trim().length`](/fr/docs/Web/JavaScript/Reference/Global_Objects/String/trim) est passé de `0` à `1`.

## Terminateurs de lignes

En plus des caractères [d'espaces blancs](#espaces_blancs), les caractères de fin de ligne (terminateurs de lignes) sont utilisés pour améliorer la lisibilité du texte source. Cependant, dans certains cas, les terminateurs de lignes peuvent influencer l'exécution du code JavaScript là où ils sont interdits. Les terminateurs de lignes affectent également le processus [d'insertion automatique des points-virgules](#insertion_automatique_des_points-virgules).

Hors du contexte de la grammaire lexicale, les espaces blancs et les terminateurs de lignes sont souvent confondus. Par exemple, {{JSxRef("String.prototype.trim()")}} supprime tous les espaces blancs et terminateurs de lignes au début et à la fin d'une chaîne de caractères. L'échappement de [classe de caractères échappée](/fr/docs/Web/JavaScript/Guide/Regular_expressions/Character_classes) `\s` dans les expressions rationnelles correspond à tous les espaces blancs et terminateurs de lignes.

Seuls les points de code Unicode suivants sont considérés comme des terminateurs de lignes en ECMAScript. Les autres caractères de saut de ligne sont considérés comme des espaces blancs (par exemple, Tabulation de ligne, VT, U+000B).

| Point de code | Nom                      | Abréviation | Description                                                                  | Séquence d'échappement |
| ------------- | ------------------------ | ----------- | ---------------------------------------------------------------------------- | ---------------------- |
| U+000A        | Nouvelle ligne           | \<LF>       | Caractère de nouvelle ligne pour les systèmes UNIX.                          | \n                     |
| U+000D        | Retour chariot           | \<CR>       | Caractère de nouvelle ligne pour les systèmes Commodore et les premiers Mac. | \r                     |
| U+2028        | Séparateur de ligne      | \<LS>       | [Wikipédia](https://fr.wikipedia.org/wiki/Fin_de_ligne)                      |                        |
| U+2029        | Séparateur de paragraphe | \<PS>       | [Wikipédia](https://fr.wikipedia.org/wiki/Fin_de_ligne)                      |                        |

## Commentaires

Les commentaires sont utilisés pour fournir des notes, des suggestions, des indications ou des avertissements sur le code JavaScript. Cela peut en faciliter la lecture et la compréhension. Ils peuvent également être utilisés pour empêcher l'exécution d'un certain code&nbsp;; cela peut être pratique lors du débogage.

JavaScript dispose de deux façons traditionnelles d'ajouter des commentaires au code&nbsp;: les commentaires sur une ligne et les commentaires sur plusieurs lignes. De plus, il existe une syntaxe spéciale de commentaire d'environnement.

### Commentaire sur une ligne

La première façon est d'utiliser le commentaire `//`&nbsp;; cela transforme tout le texte qui suit sur la même ligne en commentaire. Par exemple&nbsp;:

```js
function commentaire() {
  // Voici un commentaire d'une ligne en JavaScript
  console.log("Bonjour, le monde !");
}
commentaire();
```

### Commentaire sur plusieurs lignes

La seconde façon est d'utiliser `/* */`, qui est plus flexible.

Il est possible d'utiliser cette forme sur une seule ligne&nbsp;:

```js
function commentaire() {
  /* Voici un commentaire d'une ligne en JavaScript */
  console.log("Bonjour, le monde !");
}
commentaire();
```

Mais également sur plusieurs lignes, comme ceci&nbsp;:

```js
function commentaire() {
  /* Ce commentaire s'étend sur plusieurs lignes. Il n'y a
    pas besoin de clore le commentaire avant d'avoir
     fini. */
  console.log("Bonjour, le monde !");
}
commentaire();
```

Il est également possible d'utiliser un commentaire au milieu d'une ligne. En revanche, cela rend le code plus difficile à lire et doit être utilisé avec attention&nbsp;:

```js
function commentaire(x) {
  console.log("Bonjour, " + x /* insérer la valeur de x */ + " !");
}
commentaire("le monde");
```

De plus, vous pouvez l'utiliser pour désactiver du code afin d'empêcher son exécution, en encadrant le code dans un commentaire, comme ceci&nbsp;:

```js
function commentaire() {
  /* console.log("Bonjour, le monde !"); */
}
commentaire();
```

Dans ce cas, l'appel `console.log()` n'a jamais lieu, car il fait partie d'un commentaire. On peut ainsi désactiver plusieurs lignes de code d'un coup.

Les blocs de commentaires qui contiennent au moins un terminator de ligne se comportent comme des [terminateurs de ligne](#terminateurs_de_ligne) dans [l'insertion automatique de points-virgules](#insertion_automatique_de_points-virgules).

### Commentaire d'environnement

Il existe une troisième syntaxe de commentaire spéciale, le **commentaire d'environnement** (<i lang="en">hashbang</i> en anglais). Un commentaire d'environnement se comporte exactement comme un commentaire sur une seule ligne (`//`), sauf qu'il commence par `#!` et **n'est valide qu'au tout début d'un script ou d'un module**. Notez également qu'aucun espace blanc de quelque nature que ce soit n'est autorisé avant le `#!`. Le commentaire consiste en tous les caractères après `#!` jusqu'à la fin de la première ligne&nbsp;; un seul commentaire de ce type est autorisé.

Les commentaires d'environnement en JavaScript ressemblent aux [shebangs sous Unix <sup>(angl.)</sup>](<https://en.wikipedia.org/wiki/Shebang_(Unix)>) qui fournissent le chemin vers un interpréteur JavaScript spécifique que vous souhaitez utiliser pour exécuter le script. Avant que le commentaire d'environnement ne soit standardisé, il est implémenté de facto dans des environnements hors navigateurs comme Node.js, où il est supprimé du texte source avant d'être transmis au moteur. Un exemple est le suivant&nbsp;:

```js
#!/usr/bin/env node

console.log("Bonjour, le monde !");
```

L'interpréteur JavaScript le traite comme un commentaire normal — il n'a de signification sémantique que pour le shell si le script est exécuté directement dans un shell.

> [!WARNING]
> Si vous voulez que les scripts soient exécutables directement dans un environnement shell, encodez-les en UTF-8 sans [BOM <sup>(angl.)</sup>](https://en.wikipedia.org/wiki/Byte_order_mark). Bien qu'un BOM ne pose aucun problème pour le code s'exécutant dans un navigateur — car il est supprimé lors du décodage UTF-8, avant que le texte source ne soit analysé — un shell Unix/Linux ne reconnaît pas l'environnement s'il est précédé d'un caractère BOM.

Vous ne devez utiliser le style de commentaire `#!` que pour définir un interpréteur JavaScript. Dans tous les autres cas, utilisez simplement un commentaire `//` (ou un commentaire sur plusieurs lignes).

## Identifiants

Un _identifiant_ est utilisé pour lier une valeur à un nom. Les identifiants peuvent être utilisés à différents endroits&nbsp;:

```js
const decl = 1; // Déclaration de variable (peut aussi être `let` ou `var`)
function fn() {} // Déclaration de fonction
const obj = { key: "valeur" }; // Clés d'objet
// Déclaration de classe
class C {
  #priv = "valeur"; // Champ privé
}
lbl: console.log(1); // Étiquette
```

En JavaScript, les identifiants sont généralement composés de caractères alphanumériques, de soulignés (`_`) et de signes dollar (`$`). Les identifiants ne peuvent pas commencer par des chiffres. Cependant, les identifiants JavaScript ne se limitent pas uniquement à {{Glossary("ASCII")}} — de nombreux points de code Unicode sont également autorisés. À savoir&nbsp;:

- Les caractères de départ peuvent être n'importe quel caractère de la catégorie [ID_Start <sup>(angl.)</sup>](https://util.unicode.org/UnicodeJsps/list-unicodeset.jsp?a=%5Cp%7BID_Start%7D) plus `_` et `$`.
- Après le premier caractère, vous pouvez utiliser n'importe quel caractère de la catégorie [ID_Continue <sup>(angl.)</sup>](https://util.unicode.org/UnicodeJsps/list-unicodeset.jsp?a=%5Cp%7BID_Continue%7D), qui contient U+200C (ZWNJ) et U+200D (ZWJ).

> [!NOTE]
> Si, pour une raison quelconque, vous devez analyser vous-même du code source JavaScript, ne supposez pas que tous les identifiants suivent le modèle `/[A-Za-z_$][\w$]*/` (c'est-à-dire uniquement ASCII)&nbsp;! La plage d'identifiants peut être décrite par l'expression rationnelle `/[$_\p{ID_Start}][$\p{ID_Continue}]*/u` (à l'exclusion des séquences d'échappement Unicode).

De plus, JavaScript permet d'utiliser des [séquences d'échappement Unicode](#séquences_déchappement_unicode) sous la forme `\u0000` ou `\u{000000}` dans les identifiants, qui encodent la même valeur de chaîne de caractères que les caractères Unicode réels. Par exemple, `你好` et `\u4f60\u597d` sont les mêmes identifiants&nbsp;:

```js-nolint
const 你好 = "Bonjour";
console.log(\u4f60\u597d); // Bonjour
```

Tous les emplacements n'acceptent pas toute la gamme des identifiants. Certaines syntaxes, telles que les déclarations de fonction, les expressions de fonction et les déclarations de variables, nécessitent l'utilisation de noms d'identifiants qui ne sont pas des [mots réservés](#mots_réservés).

```js-nolint example-bad
function import() {} // Illegal: import is a reserved word.
```

Plus particulièrement, les éléments privés et les propriétés d'objet autorisent les mots réservés.

```js
const obj = { import: "valeur" }; // Autorisé malgré le fait que `import` soit réservé
class C {
  #import = "valeur";
}
```

## Mots-clés

Les _mots-clés_ sont des jetons qui ressemblent à des identifiants mais qui ont des significations particulières en JavaScript. Par exemple, le mot-clé [`async`](/fr/docs/Web/JavaScript/Reference/Statements/async_function) avant une déclaration de fonction indique que la fonction est asynchrone.

Certains mots-clés sont _réservés_, ce qui signifie qu'ils ne peuvent pas être utilisés comme identifiant pour les déclarations de variables, les déclarations de fonctions, etc. On les appelle souvent des _mots réservés_. [Une liste de ces mots réservés](#mots-clés_réservés) est fournie ci-dessous. Tous les mots-clés ne sont pas réservés — par exemple, `async` peut être utilisé comme identifiant n'importe où. Certains mots-clés ne sont réservés que dans certains contextes — par exemple, `await` n'est réservé que dans le corps d'une fonction asynchrone, et `let` n'est réservé que dans le code en [mode strict](/fr/docs/Web/JavaScript/Reference/Strict_mode), ou dans les déclarations `const` et `let`.

Les identifiants sont toujours comparés par _valeur de chaîne de caractères_, donc les séquences d'échappement sont interprétées. Par exemple, ceci est toujours une erreur de syntaxe&nbsp;:

```js-nolint example-bad
const els\u{65} = 1;
// `els\u{65}` encode le même identifiant que `else`
```

### Mots-clés réservés

Les mots-clés suivants ne peuvent pas être utilisés comme identifiants pour les variables, fonctions, classes, etc. dans le code source JavaScript.

- {{JSxRef("Statements/break", "break")}}
- {{JSxRef("Statements/switch", "case")}}
- {{JSxRef("Statements/try...catch", "catch")}}
- {{JSxRef("Statements/class", "class")}}
- {{JSxRef("Statements/const", "const")}}
- {{JSxRef("Statements/continue", "continue")}}
- {{JSxRef("Statements/debugger", "debugger")}}
- {{JSxRef("Statements/switch", "default")}}
- {{JSxRef("delete")}}
- {{JSxRef("Statements/do...while", "do")}}
- {{JSxRef("Statements/if...else", "else")}}
- {{JSxRef("Statements/export", "export")}}
- [`extends`](/fr/docs/Web/JavaScript/Reference/Classes/extends)
- [`false`](#littéraux_booléens)
- {{JSxRef("Statements/try...catch", "finally")}}
- {{JSxRef("Statements/for", "for")}}
- {{JSxRef("Statements/function", "function")}}
- {{JSxRef("Statements/if...else", "if")}}
- {{JSxRef("Statements/import", "import")}}
- {{JSxRef("Operators/in", "in")}}
- {{JSxRef("instanceof")}}
- {{JSxRef("new")}}
- {{JSxRef("null")}}
- {{JSxRef("Statements/return", "return")}}
- {{JSxRef("Operators/super", "super")}}
- {{JSxRef("Statements/switch", "switch")}}
- {{JSxRef("this")}}
- {{JSxRef("Statements/throw", "throw")}}
- [`true`](#littéraux_booléens)
- {{JSxRef("Statements/try...catch", "try")}}
- {{JSxRef("Operators/typeof", "typeof")}}
- {{JSxRef("Statements/var", "var")}}
- {{JSxRef("Operators/void", "void")}}
- {{JSxRef("Statements/while", "while")}}
- {{JSxRef("Statements/with", "with")}}

Ce qui suit n'est réservé que lorsqu'il se trouve dans du code en mode strict&nbsp;:

- {{JSxRef("Statements/let", "let")}} (également réservé dans les déclarations `const`, `let` et de classe)
- [`static`](/fr/docs/Web/JavaScript/Reference/Classes/static)
- {{JSxRef("Operators/yield", "yield")}} (également réservé dans les corps de fonctions génératrices)

Ce qui suit n'est réservé que lorsqu'il se trouve dans du code de module ou dans les corps de fonctions asynchrones&nbsp;:

- [`await`](/fr/docs/Web/JavaScript/Reference/Operators/await)

### Mots-clés réservés pour le futur

Les mots-clés suivants sont réservés pour un usage futur par la spécification ECMAScript. Ils n'ont actuellement aucune fonctionnalité particulière, mais peuvent l'avoir à l'avenir, et ne peuvent donc pas être utilisés comme identifiants.

Ces mots-clés sont toujours réservés&nbsp;:

- `enum`

Ce qui suit n'est réservé que lorsqu'il se trouve dans du code en mode strict&nbsp;:

- `implements`
- `interface`
- `package`
- `private`
- `protected`
- `public`

#### Mots-clés réservés pour un usage future dans les anciens standards

Les mots-clés suivants sont réservés dans les anciennes spécifications ECMAScript (ECMAScript 1 à 3).

- `abstract`
- `boolean`
- `byte`
- `char`
- `double`
- `final`
- `float`
- `goto`
- `int`
- `long`
- `native`
- `short`
- `synchronized`
- `throws`
- `transient`
- `volatile`

### Identifiants ayant des significations particulières

Certains identifiants ont une signification particulière dans certains contextes sans être des mots-clés réservés. Ils incluent&nbsp;:

- {{JSxRef("Functions/arguments", "arguments")}} (n'est pas un mot-clé, mais ne peut pas être déclaré comme identifiant en mode strict)
- `as` ([`import * as ns from "mod"`](/fr/docs/Web/JavaScript/Reference/Statements/import#importer_un_espace_de_noms))
- [`async`](/fr/docs/Web/JavaScript/Reference/Statements/async_function)
- {{JSxRef("Global_Objects/eval", "eval")}} (n'est pas un mot-clé, mais ne peut pas être déclaré comme identifiant en mode strict)
- `from` ([`import x from "mod"`](/fr/docs/Web/JavaScript/Reference/Statements/import))
- {{JSxRef("Functions/get", "get")}}
- [`of`](/fr/docs/Web/JavaScript/Reference/Statements/for...of)
- {{JSxRef("Functions/set", "set")}}

## Littéraux

> [!NOTE]
> Cette section traite des littéraux qui sont des jetons atomiques. Les [littéraux d'objet](/fr/docs/Web/JavaScript/Reference/Operators/Object_initializer) et les [littéraux de tableau](/fr/docs/Web/JavaScript/Reference/Operators/Array_initializer) sont des [expressions](/fr/docs/Web/JavaScript/Reference/Operators) qui se composent d'une série de jetons.

### Littéral `null`

Voir aussi la page {{JSxRef("null")}} pour plus d'informations.

```js-nolint
null
```

### Littéraux booléens

Voir aussi la page sur le [type booléen](/fr/docs/Web/JavaScript/Guide/Data_structures#le_type_booléen) pour plus d'informations.

```js-nolint
true
false
```

### Littéraux numériques

Les types [nombre](/fr/docs/Web/JavaScript/Guide/Data_structures#le_type_nombre) et [grand entier](/fr/docs/Web/JavaScript/Guide/Data_structures#le_type_bigint) utilisent des littéraux numériques.

#### Décimaux

```js-nolint
1234567890
42
```

Les littéraux décimaux peuvent commencer par un zéro (`0`) suivi d'un autre chiffre décimal, mais si tous les chiffres après le zéro initial sont inférieurs à 8, le nombre est interprété comme un nombre octal. Il s'agit d'une syntaxe héritée, et les littéraux numériques préfixés par `0`, qu'ils soient interprétés comme octaux ou décimaux, provoquent une erreur de syntaxe en [mode strict](/fr/docs/Web/JavaScript/Reference/Strict_mode#legacy_octal_literals) — utilisez donc le préfixe `0o` à la place.

```js-nolint example-bad
0888 // 888 est analysé comme décimal
0777 // analysé comme octal, 511 en décimal
```

##### Exponentiel

Le littéral exponentiel décimal est défini par le format suivant&nbsp;: `beN`&nbsp;; où `b` est un nombre de base (entier ou flottant), suivi d'un caractère `E` ou `e` (qui sert de séparateur ou _d'indicateur d'exposant_) et `N`, qui est le _nombre exposant_ ou _puissance_ — un entier signé.

```js-nolint
0e-5   // 0
0e+5   // 0
5e1    // 50
175e-2 // 1.75
1e3    // 1000
1e-3   // 0.001
1E3    // 1000
```

#### Binaires

La syntaxe des nombres binaires utilise un zéro initial suivi par la lettre latine «&nbsp;B&nbsp;» en minuscule ou majuscule (`0b` ou `0B`). Les chiffres après le préfixe doivent être `0` ou `1`.

```js-nolint
0b10000000000000000000000000000000 // 2147483648
0b01111111100000000000000000000000 // 2139095040
0B00000000011111111111111111111111 // 8388607
```

#### Octaux

La syntaxe des nombres octaux utilise un zéro initial suivi par la lettre latine «&nbsp;O&nbsp;» en minuscule ou majuscule (`0o` ou `0O`). Les chiffres après le préfixe doivent être compris entre `0` et `7`.

```js-nolint
0O755 // 493
0o644 // 420
```

#### Hexadécimaux

La syntaxe des nombres hexadécimaux utilise un zéro initial suivi par la lettre latine «&nbsp;X&nbsp;» en minuscule ou majuscule (`0x` ou `0X`). Les chiffres après le préfixe doivent être compris entre `0` et `9`, `A` et `F`, ou `a` et `f`.

```js-nolint
0xFFFFFFFFFFFFF // 4503599627370495
0xabcdef123456  // 188900967593046
0XA             // 10
```

#### Littéraux `BigInt`

Le type {{JSxRef("BigInt")}} est un type numérique primitif de JavaScript qui permet de représenter des entiers avec une précision arbitraire. De tels littéraux s'écrivent en ajoutant un `n` à la fin d'un entier.

```js-nolint
123456789123456789n     // 123456789123456789
0o777777777777n         // 68719476735
0x123456789ABCDEFn      // 81985529216486895
0b11101001010101010101n // 955733
```

Les littéraux de grands entiers ne peuvent pas avoir de zéros en tête pour éviter toute confusion avec les littéraux octaux hérités.

```js-nolint example-bad
0755n; // SyntaxError: invalid BigInt syntax
```

Pour les nombres octaux `BigInt`, utilisez toujours un zéro suivi de la lettre «&nbsp;o&nbsp;» (majuscule ou minuscule)&nbsp;:

```js example-good
0o755n;
```

Pour plus d'informations sur `BigInt`, voir aussi [les structures de données JavaScript](/fr/docs/Web/JavaScript/Guide/Data_structures#le_type_bigint).

#### Séparateurs numériques

Pour améliorer la lisibilité des littéraux numériques, des underscores (`_`, `U+005F`) peuvent être utilisés comme séparateurs&nbsp;:

```js-nolint
1_000_000_000_000
1_050.95
0b1010_0001_1000_0101
0o2_2_5_6
0xA0_B0_C0
1_000_000_000_000_000_000_000n
```

Ils ont quelques limitations&nbsp;:

```js-nolint example-bad
// Il ne peut pas y avoir plus d'un underscore consécutif
100__000; // SyntaxError

// Ils ne sont pas autorisés à la fin d'un littéral numérique
100_; // SyntaxError

// Ils ne sont pas autorisés après un zéro qui débute un littéral
0_1; // SyntaxError
```

### Littéraux de chaînes de caractères

Un littéral de [chaîne de caractères](/fr/docs/Web/JavaScript/Guide/Data_structures#le_type_chaîne_de_caractères) correspond à zéro ou plusieurs codets Unicode entourés de guillemets simples ou de doubles. Les codets Unicode peuvent également être représentés avec une séquence d'échappement. Tous les codets peuvent apparaître littéralement dans un littéral de chaîne de caractères à l'exception de ces codets&nbsp;:

- U+005C \ (barre oblique inverse)
- U+000D \<CR>
- U+000A \<LF>
- Le même type de guillemet que celui qui commence le littéral de chaîne de caractères

Tous les codets peuvent apparaître sous la forme d'une séquence d'échappement. Les littéraux de chaînes de caractères sont évalués comme des valeurs `String` ECMAScript. Lorsque ces valeurs `String` sont générées, les codets Unicode sont encodés en UTF-16.

```js-nolint
'toto'
"truc"
```

Les sous-sections suivantes décrivent les différentes séquences d'échappement (`\` suivi d'un ou plusieurs caractères) disponibles dans les littéraux de chaînes de caractères. Toute séquence d'échappement non listée ci-dessous devient une «&nbsp;séquence d'identité&nbsp;» qui devient le codet lui-même. Par exemple, `\z` est identique à `z`. Il existe une syntaxe de séquence d'échappement octale obsolète décrite dans la page [Fonctionnalités dépréciées et obsolètes](/fr/docs/Web/JavaScript/Reference/Deprecated_and_obsolete_features#séquences_déchappement). Beaucoup de ces séquences d'échappement sont également valides dans les expressions rationnelles — voir [Échappement de caractères](/fr/docs/Web/JavaScript/Reference/Regular_expressions/Character_escape).

#### Séquences d'échappement

Les caractères spéciaux peuvent être encodés à l'aide de séquences d'échappement&nbsp;:

| Séquence d'échappement                                        | Point de code Unicode                          |
| ------------------------------------------------------------- | ---------------------------------------------- |
| `\0`                                                          | caractère nul (U+0000 NULL)                    |
| `\'`                                                          | guillemet simple (U+0027 APOSTROPHE)           |
| `\"`                                                          | guillemet double (U+0022 QUOTATION MARK)       |
| `\\`                                                          | barre oblique inverse (U+005C REVERSE SOLIDUS) |
| `\n`                                                          | saut de ligne (U+000A LINE FEED; LF)           |
| `\r`                                                          | retour chariot (U+000D CARRIAGE RETURN; CR)    |
| `\v`                                                          | tabulation verticale (U+000B LINE TABULATION)  |
| `\t`                                                          | tabulation (U+0009 CHARACTER TABULATION)       |
| `\b`                                                          | retour arrière (U+0008 BACKSPACE)              |
| `\f`                                                          | saut de page (U+000C FORM FEED)                |
| `\` suivi d'un [terminateur de ligne](#terminateurs_de_ligne) | chaîne de caractères vide                      |

La dernière séquence d'échappement, `\` suivie d'un terminateur de ligne, est utile pour scinder un littéral de chaîne de caractères sur plusieurs lignes sans en modifier le sens.

```js
const longueChaineCaracteres =
  "C'est une très longue chaîne de caractères qui nécessite \
doit être scindée sur plusieurs lignes, car \
sinon mon code est illisible.";
```

Assurez-vous qu'il n'y a pas d'espace ni d'autre caractère après la barre oblique inverse (sauf pour un saut de ligne), sinon cela ne fonctionne pas. Si la ligne suivante est indentée, les espaces supplémentaires sont également présents dans la valeur de la chaîne de caractères.

Vous pouvez également utiliser l'opérateur [`+`](/fr/docs/Web/JavaScript/Reference/Operators/Addition) pour concaténer plusieurs chaînes de caractères, comme ceci&nbsp;:

```js
const longueChaineCaracteres =
  "C'est une très longue chaîne de caractères qui nécessite " +
  "d'être scindée sur plusieurs lignes, car " +
  "sinon mon code est illisible.";
```

Les deux méthodes ci-dessus produisent des chaînes de caractères identiques.

#### Séquence d'échappement hexadécimale

Une séquence d'échappement hexadécimale consiste en la succession de `\x` et de deux chiffres hexadécimaux représentant un codet sur l'intervalle 0x0000 à 0x00FF.

```js
"\xA9"; // "©"
```

#### Séquence d'échappement Unicode

Une séquence d'échappement Unicode est composée exactement de quatre chiffres hexadécimaux suivant `\u`. Elle représente un codet selon l'encodage UTF-16. Pour les points de code U+0000 à U+FFFF, le codet est égal au point de code. Les points de code U+10000 à U+10FFFF nécessitent deux séquences d'échappement représentant les deux codets (une paire de substituts) utilisés pour encoder le caractère&nbsp;; la paire de substituts est distincte du point de code.

Voir aussi {{JSxRef("String.fromCharCode()")}} et {{JSxRef("String.prototype.charCodeAt()")}}.

```js
"\u00A9"; // "©" (U+A9)
```

#### Échappement de points de code Unicode

Une séquence d'échappement de point de code Unicode consiste en `\u{`, suivi d'un point de code en base hexadécimale, suivi de `}`. La valeur des chiffres hexadécimaux doit être comprise entre 0 et 0x10FFFF inclus. Les points de code dans l'intervalle U+10000 à U+10FFFF n'ont pas besoin d'être représentés comme une paire de substituts.

Voir également {{JSxRef("String.fromCodePoint()")}} et {{JSxRef("String.prototype.codePointAt()")}}.

```js
"\u{2F804}"; // CJK COMPATIBILITY IDEOGRAPH-2F804 (U+2F804)

// le même caractère représenté comme une paire de substituts
"\uD87E\uDC04";
```

### Littéraux d'expressions rationnelles

Les littéraux d'expressions rationnelles sont délimités par deux barres obliques (`/`). L'analyseur lexical consomme tous les caractères jusqu'à la prochaine barre oblique non échappée ou la fin de la ligne, sauf si la barre oblique apparaît dans une classe de caractères (`[]`). Certains caractères (notamment ceux qui sont des [parties d'identifiant](#identifiants)) peuvent apparaître après la barre oblique de fermeture, indiquant des indicateurs.

La grammaire lexicale est très permissive&nbsp;: tous les littéraux d'expressions rationnelles identifiés comme un seul jeton ne sont pas nécessairement des expressions rationnelles valides.

Voir également {{JSxRef("RegExp")}} pour plus d'informations.

```js
/ab+c/g;
/[/]/;
```

Un littéral pour une expression rationnelle ne peut pas commencer par deux barres obliques (`//`), car c'est interprété comme un commentaire sur une ligne. Pour définir une expression rationnelle vide, utilisez `/(?:)/`.

### Littéraux de gabarits

Un littéral de gabarit consiste en plusieurs jetons&nbsp;: `` `xxx${ `` (tête de gabarit), `}xxx${` (milieu de gabarit), et `` }xxx` `` (queue de gabarit) sont des jetons individuels, tandis que toute expression peut se trouver entre eux.

Voir également la page sur [les littéraux de gabarits](/fr/docs/Web/JavaScript/Reference/Template_literals) pour plus d'informations.

```js
`chaîne de caractères de texte`;

`chaîne de caractères de texte ligne 1
 chaîne de caractères de texte ligne 2`;

`chaîne de caractères de texte ${expression} chaîne de caractères de texte`;

tag`chaîne de caractères de texte ${expression} chaîne de caractères de texte`;
```

## Insertion automatique de points-virgules

Certaines définitions de syntaxe des [instructions JavaScript](/fr/docs/Web/JavaScript/Reference/Statements) nécessitent des points-virgules (`;`) à la fin. Elles incluent&nbsp;:

- {{JSxRef("var")}}, {{JSxRef("let")}}, {{JSxRef("const")}}, {{JSxRef("using")}}, {{JSxRef("Statements/await_using", "await using")}}
- [Les instructions d'expression](/fr/docs/Web/JavaScript/Reference/Statements/Expression_statement)
- {{JSxRef("Statements/do...while", "do...while")}}
- {{JSxRef("continue")}}, {{JSxRef("break")}}, {{JSxRef("return")}}, {{JSxRef("throw")}}
- {{JSxRef("debugger")}}
- Les déclarations de champs de classe ([publique](/fr/docs/Web/JavaScript/Reference/Classes/Public_class_fields) ou [privée](/fr/docs/Web/JavaScript/Reference/Classes/Private_elements))
- {{JSxRef("Statements/import", "import")}}, {{JSxRef("Statements/export", "export")}}

Cependant, pour rendre le langage plus accessible et pratique, JavaScript est capable d'insérer automatiquement des points-virgules lors de la consommation du flux de jetons, de sorte que certaines séquences de jetons invalides peuvent être «&nbsp;corrigées&nbsp;» en syntaxe valide. Cette étape se produit après que le texte du programme a été analysé en jetons selon la grammaire lexicale. Il existe trois cas où les points-virgules sont insérés automatiquement&nbsp;:

1\. Lorsqu'un jeton non autorisé par la grammaire est rencontré, et qu'il est séparé du jeton précédent par au moins un [terminateur de ligne](#terminateurs_de_ligne) (y compris un commentaire de bloc qui inclut au moins un terminateur de ligne), ou si le jeton est «&nbsp;}&nbsp;», alors un point-virgule est inséré avant le jeton.

```js-nolint
{ 1
2 } 3

// est transformé par ASI en :

{ 1
;2 ;} 3;

// Ce qui est une grammaire valide encodant trois instructions,
// chacune consistant en un littéral numérique
```

La fin «&nbsp;)&nbsp;» de {{JSxRef("Statements/do...while", "do...while")}} est également traitée comme un cas spécial par cette règle.

```js-nolint
do {
  // …
} while (condition) /* ; */ // ASI ici
const a = 1
```

Cependant, les points-virgules ne sont pas insérés si le point-virgule doit ensuite devenir le séparateur dans la tête de l'instruction {{JSxRef("for")}}.

```js-nolint example-bad
for (
  let a = 1 // Pas d'ASI ici
  a < 10 // Pas d'ASI ici
  a++
) {}
```

Les points-virgules ne sont également jamais insérés comme [instructions vides](/fr/docs/Web/JavaScript/Reference/Statements/Empty). Par exemple, dans le code ci-dessous, si un point-virgule est inséré après «&nbsp;)&nbsp;», alors le code est valide, avec une instruction vide comme corps du `if` et la déclaration `const` étant une instruction séparée. Cependant, comme les points-virgules insérés automatiquement ne peuvent pas devenir des instructions vides, cela provoque qu'une [déclaration](/fr/docs/Web/JavaScript/Reference/Statements#quels-sont_les_instructions_déclarations_et_expressions) devienne le corps de l'instruction `if`, ce qui n'est pas valide.

```js-nolint example-bad
if (Math.random() > 0.5)
const x = 1 // SyntaxError: Unexpected token 'const'
```

2\. Lorsque la fin du flux d'entrée de jetons est atteinte et que le parseur est incapable d'analyser le flux d'entrée comme un programme complet, un point-virgule est inséré à la fin.

```js-nolint
const a = 1 /* ; */ // ASI ici
```

Cette règle complète la règle précédente, spécifiquement pour le cas où il n'y a pas de «&nbsp;jeton fautif&nbsp;» mais la fin du flux d'entrée.

3\. Lorsque la grammaire interdit les terminaisons de ligne à certains endroits mais qu'une terminaison de ligne est trouvée, un point-virgule est inséré. Ces endroits incluent&nbsp;:

- `expr <ici> ++`, `expr <ici> --`
- `continue <ici> lbl`
- `break <ici> lbl`
- `return <ici> expr`
- `throw <ici> expr`
- `yield <ici> expr`
- `yield <ici> * expr`
- `(param) <ici> => {}`
- `async <ici> function`, `async <ici> prop()`, `async <ici> function*`, `async <ici> *prop()`, `async <ici> (param) <ici> => {}`
- `using <ici> id`, `await <ici> using <ici> id`

Ici, [`++`](/fr/docs/Web/JavaScript/Reference/Operators/Increment) n'est pas traité comme un opérateur suffixe s'appliquant à la variable `b`, car un terminator de ligne se trouve entre `b` et `++`.

```js-nolint
a = b
++c

// est transformé par ASI en

a = b;
++c;
```

Ici, l'instruction `return` retourne `undefined`, et le `a + b` devient une instruction inaccessible.

```js-nolint
return
a + b

// est transformé par ASI en

return;
a + b;
```

Notez que l'ASI n'est déclenchée que si un saut de ligne sépare des jetons qui produisent autrement une syntaxe invalide. Si le jeton suivant peut être analysé comme faisant partie d'une structure valide, les points-virgules ne sont pas insérés. Par exemple&nbsp;:

```js-nolint example-bad
const a = 1
(1).toString()

const b = 1
[1, 2, 3].forEach(console.log)
```

Parce que `()` peut être vu comme un appel de fonction, cela ne déclenche généralement pas l'ASI. De même, `[]` peut être un accès à un membre. Le code ci-dessus est équivalent à&nbsp;:

```js-nolint example-bad
const a = 1(1).toString();

const b = 1[1, 2, 3].forEach(console.log);
```

Cela se trouve être une syntaxe valide. `1[1, 2, 3]` est un [accès à une propriété](/fr/docs/Web/JavaScript/Reference/Operators/Property_accessors) avec une expression jointe par une [virgule](/fr/docs/Web/JavaScript/Reference/Operators/Comma_operator). Par conséquent, vous obtenez des erreurs comme «&nbsp;1 n'est pas une fonction&nbsp;» et «&nbsp;Impossible de lire les propriétés de undefined (lecture de `forEach`)&nbsp;» lors de l'exécution du code.

Dans les classes, les champs de classe et les méthodes génératrices peuvent également poser problème.

```js-nolint example-bad
class A {
  a = 1
  *gen() {}
}
```

C'est interprété comme&nbsp;:

```js-nolint example-bad
class A {
  a = 1 * gen() {}
}
```

Et donc il y a une erreur de syntaxe autour de `{`.

Voici les règles empiriques pour gérer l'ASI, si vous voulez appliquer un style sans point-virgule&nbsp;:

- Écrivez les suffixes `++` et `--` sur la même ligne que leurs opérandes.

  ```js-nolint example-bad
  const a = b
  ++
  console.log(a) // ReferenceError: Invalid left-hand side expression in prefix operation
  ```

  ```js-nolint example-good
  const a = b++
  console.log(a)
  ```

- Les expressions après `return`, `throw` ou `yield` doivent être sur la même ligne que le mot-clé.

  ```js-nolint example-bad
  function toto() {
    return
      1 + 1 // Retourne undefined ; 1 + 1 est ignoré
  }
  ```

  ```js-nolint example-good
  function toto() {
    return 1 + 1
  }

  function toto() {
    return (
      1 + 1
    )
  }
  ```

- De même, l'identifiant de l'étiquette après `break` ou `continue` doit être sur la même ligne que le mot-clé.

  ```js-nolint example-bad
  blocExterieur: {
    blocInterieur: {
      break
        blocExterieur // SyntaxError: Illegal break statement
    }
  }
  ```

  ```js-nolint example-good
  blocExterieur: {
    blocInterieur: {
      break blocExterieur
    }
  }
  ```

- La flèche `=>` d'une fonction fléchée doit être sur la même ligne que la fin de ses paramètres.

  ```js-nolint example-bad
  const toto = (a, b)
    => a + b
  ```

  ```js-nolint example-good
  const toto = (a, b) =>
    a + b
  ```

- Le `async` des fonctions, méthodes, etc. asynchrones ne peut pas être directement suivi d'un terminator de ligne.

  ```js-nolint example-bad
  async
  function toto() {}
  ```

  ```js-nolint example-good
  async function
  toto() {}
  ```

- Le mot-clé `using` dans les instructions `using` et `await using` doit être sur la même ligne que le premier identifiant qu'il déclare.

  ```js-nolint example-bad
  using
  resource = acquireResource()
  ```

  ```js-nolint example-good
  using resource
    = acquireResource()
  ```

- Si une ligne commence par l'un des caractères `(`, `[`, `` ` ``, `+`, `-`, `/` (comme dans les littéraux d'expressions rationnelles), préfixez-la avec un point-virgule, ou terminez la ligne précédente par un point-virgule.

  ```js-nolint example-bad
  // Les () peuvent être fusionnés avec la ligne précédente comme un appel de fonction
  (() => {
    // …
  })()

  // Le [ peut être fusionné avec la ligne précédente comme un accès à une propriété
  [1, 2, 3].forEach(console.log)

  // Le ` peut être fusionné avec la ligne précédente comme un littéral de gabarit tagué
  `string text ${data}`.match(pattern).forEach(console.log)

  // Le + peut être fusionné avec la ligne précédente comme une expression binaire +
  +a.toString()

  // Le - peut être fusionné avec la ligne précédente comme une expression binaire -
  -a.toString()

  // Le / peut être fusionné avec la ligne précédente comme une expression de division
  /pattern/.exec(str).forEach(console.log)
  ```

  ```js-nolint example-good
  ;(() => {
    // …
  })()
  ;[1, 2, 3].forEach(console.log)
  ;`string text ${data}`.match(pattern).forEach(console.log)
  ;+a.toString()
  ;-a.toString()
  ;/pattern/.exec(str).forEach(console.log)
  ```

- Les champs de classe doivent de préférence toujours se terminer par des points-virgules — en plus de la règle précédente (qui inclut une déclaration de champ suivie d'une [propriété calculée](/fr/docs/Web/JavaScript/Reference/Operators/Object_initializer#noms_de_propriétés_calculés), puisque cette dernière commence par `[`), les points-virgules sont également requis entre une déclaration de champ et une méthode génératrice.

  ```js-nolint example-bad
  class A {
    a = 1
    [b] = 2
    *gen() {} // Seen as a = 1[b] = 2 * gen() {}
  }
  ```

  ```js-nolint example-good
  class A {
    a = 1;
    [b] = 2;
    *gen() {}
  }
  ```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- Le guide [de la grammaire et des types](/fr/docs/Web/JavaScript/Guide/Grammar_and_types)
- [La micro-fonctionnalité d'ES6, maintenant dans Firefox Aurora et Nightly&nbsp;: nombres binaires et octaux <sup>(angl.)</sup>](https://whereswalden.com/2013/08/12/micro-feature-from-es6-now-in-firefox-aurora-and-nightly-binary-and-octal-numbers/) par Jeff Walden (2013)
- [Les séquences d'échappement de caractères en JavaScript <sup>(angl.)</sup>](https://mathiasbynens.be/notes/javascript-escapes) par Mathias Bynens (2011)
