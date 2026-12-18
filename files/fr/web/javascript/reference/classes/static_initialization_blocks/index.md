---
title: Blocs d'initialisation statique
slug: Web/JavaScript/Reference/Classes/Static_initialization_blocks
l10n:
  sourceCommit: 389605121ed8ea78cc1878f31bbca6759cc7417d
---

Les **blocs d'initialisation statique** sont déclarés au sein d'une {{JSxRef("Statements/class", "class")}}. Ils contiennent des instructions à évaluer lors de l'initialisation de la classe. Cela permet une logique d'initialisation plus flexible que les propriétés {{JSxRef("Classes/static", "static")}}, comme l'utilisation de `try...catch` ou la définition de plusieurs champs à partir d'une seule valeur. L'initialisation est effectuée dans le contexte de la déclaration de la classe en cours, avec accès à l'état privé, ce qui permet à la classe de partager les informations de ses éléments privés avec d'autres classes ou fonctions déclarées dans la même portée (analogue aux classes «&nbsp;amies&nbsp;» en C++).

{{InteractiveExample("Démonstration JavaScript&nbsp;: Blocs d'initialisation statique de classe")}}

```js interactive-example
class ClassWithStaticInitializationBlock {
  static staticProperty1 = "Propriété 1";
  static staticProperty2;
  static {
    this.staticProperty2 = "Propriété 2";
  }
}

console.log(ClassWithStaticInitializationBlock.staticProperty1);
// Résultat attendu : "Propriété 1"
console.log(ClassWithStaticInitializationBlock.staticProperty2);
// Résultat attendu : "Propriété 2"
```

## Syntaxe

```js-nolint
class ClassWithSIB {
  static {
    // …
  }
}
```

## Description

Sans blocs d'initialisation statique, une initialisation statique complexe peut être réalisée en appelant une méthode statique après la déclaration de la classe&nbsp;:

```js
class MaClasse {
  static init() {
    // L'accès aux champs statiques privés est autorisé ici
  }
}

MaClasse.init();
```

Cependant, cette approche expose un détail d'implémentation (la méthode `init()`) à l'utilisateur·ice de la classe. En revanche, toute logique d'initialisation déclarée en dehors de la classe n'a pas accès aux champs statiques privés. Les blocs d'initialisation statique permettent de déclarer une logique d'initialisation arbitraire à l'intérieur de la classe et de l'exécuter lors de l'évaluation de la classe.

Une {{JSxRef("Statements/class", "class")}} peut avoir un nombre quelconque de blocs d'initialisation `static {}` dans son corps de classe.
Ils sont [évalués](/fr/docs/Web/JavaScript/Reference/Classes#ordre_dévaluation), ainsi que toutes les initialisations de champs statiques entrelacés, dans l'ordre dans lequel ils sont déclarés.
Toute initialisation statique d'une super classe est effectuée en premier, avant celle de ses sous-classes.

La portée des variables déclarées à l'intérieur du bloc statique est locale au bloc. Cela inclut les déclarations `var`, `function`, `const` et `let`. Les déclarations `var` ne sont pas remontées en dehors du bloc statique.

```js
var y = "Extérieur de y";

class A {
  static champ = "Intérieur de y";
  static {
    // var y seulement remontée à l'intérieur du bloc
    console.log(y); // undefined <-- pas 'Extérieur de y'

    var y = this.champ;
  }
}

// var y défini dans le bloc statique n'est pas remonté
// en dehors du bloc
console.log(y); // 'Extérieur de y'
```

Le `this` à l'intérieur d'un bloc statique fait référence à l'objet constructeur de la classe.
`super.property` peut être utilisé pour accéder aux propriétés statiques de la super classe.
Notez cependant qu'il est une erreur de syntaxe d'appeler {{JSxRef("Operators/super", "super()")}} dans un bloc d'initialisation statique de classe, ou d'utiliser l'objet {{JSxRef("Functions/arguments", "arguments")}}.

Les instructions sont évaluées de manière synchrone. Vous ne pouvez pas utiliser {{JSxRef("Operators/await", "await")}} ou {{JSxRef("Operators/yield", "yield")}} dans ce bloc. (Pensez aux instructions d'initialisation comme étant implicitement enveloppées dans une fonction.)

La portée du bloc statique est imbriquée _à l'intérieur_ de la portée lexicale du corps de la classe, et peut accéder aux [noms privés](/fr/docs/Web/JavaScript/Reference/Classes/Private_elements) déclarés dans la classe sans provoquer d'erreur de syntaxe.

Les initialisations de [champ statique](/fr/docs/Web/JavaScript/Reference/Classes/static) et les blocs d'initialisation statique sont évalués un par un. Le bloc d'initialisation peut se référer aux valeurs des champs au-dessus de lui, mais pas en dessous. Toutes les méthodes statiques sont ajoutées au préalable et peuvent être accessibles, bien que leur appel puisse ne pas se comporter comme prévu si elles se réfèrent à des champs situés en dessous du bloc actuel.

> [!NOTE]
> C'est encore plus important avec les [champs statiques privés](/fr/docs/Web/JavaScript/Reference/Classes/Private_elements), car accéder à un champ privé qui n'est pas encore initialisé déclenche une {{JSxRef("TypeError")}}, même si le champ privé est déclaré en dessous. (Si le champ privé n'est pas déclaré, cela provoque une {{JSxRef("SyntaxError")}} précoce.)

Un bloc d'initialisation statique ne peut pas avoir de décorateurs (la classe elle-même peut en avoir).

## Exemples

### Plusieurs blocs

Le code ci-dessous démontre une classe avec des blocs d'initialisation statique et des initialisations de champs statiques entrelacées.
La sortie montre que les blocs et les champs sont évalués dans l'ordre d'exécution.

```js
class MaClasse {
  static champ1 = console.log("static champ1");
  static {
    console.log("static bloc1");
  }
  static champ2 = console.log("static champ2");
  static {
    console.log("static bloc2");
  }
}
// 'static champ1'
// 'static bloc1'
// 'static champ2'
// 'static bloc2'
```

Notez que toute initialisation statique d'une super classe est effectuée en premier, avant celle de ses sous-classes.

### Utiliser `this` et `super`

Le `this` à l'intérieur d'un bloc statique fait référence à l'objet constructeur de la classe.
Ce code montre comment accéder à un champ statique public.

```js
class A {
  static champ = "static champ";
  static {
    console.log(this.champ);
  }
}
// 'static champ'
```

La syntaxe [`super.property`](/fr/docs/Web/JavaScript/Reference/Operators/super) peut être utilisée à l'intérieur d'un bloc `static` pour référencer les propriétés statiques d'une super classe.

```js
class A {
  static champ = "static champ";
}

class B extends A {
  static {
    console.log(super.champ);
  }
}
// 'static champ'
```

### Accéder aux éléments privés

L'exemple ci-dessous montre comment l'accès peut être accordé à un champ d'instance privé d'une classe depuis un objet extérieur à la classe (exemple tiré du [blog v8.dev <sup>(angl.)</sup>](https://v8.dev/features/class-static-initializer-blocks#access-to-private-fields))&nbsp;:

```js
let getDPrivateField;

class D {
  #privateField;
  constructor(v) {
    this.#privateField = v;
  }
  static {
    getDPrivateField = (d) => d.#privateField;
  }
}

console.log(getDPrivateField(new D("private"))); // 'private'
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- Le guide [pour utiliser les classes](/fr/docs/Web/JavaScript/Guide/Using_classes)
- [Les classes](/fr/docs/Web/JavaScript/Reference/Classes)
- Le mot-clé {{JSxRef("Classes/static", "static")}}
- La déclaration {{JSxRef("Statements/class", "class")}}
- [Les blocs d'initialisation statique des classes <sup>(angl.)</sup>](https://v8.dev/features/class-static-initializer-blocks) sur v8.dev (2021)
- [Fonctionnalité ES2022&nbsp;: blocs d'initialisation statique des classes <sup>(angl.)</sup>](https://2ality.com/2021/09/class-static-block.html) par Dr. Axel Rauschmayer (2021)
