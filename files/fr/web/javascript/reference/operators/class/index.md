---
title: L'expression class
slug: Web/JavaScript/Reference/Operators/class
l10n:
  sourceCommit: 20093e6d064fe1a7efd57e70b99b4af9bb5fa970
---

Le mot-clé **`class`** peut être utilisé pour définir une classe à l'intérieur d'une expression.

Vous pouvez également définir des classes en utilisant la [déclaration `class`](/fr/docs/Web/JavaScript/Reference/Statements/class).

{{InteractiveExample("Démonstration JavaScript&nbsp;: l'expression class")}}

```js interactive-example
const Rectangle = class {
  constructor(height, width) {
    this.height = height;
    this.width = width;
  }
  area() {
    return this.height * this.width;
  }
};

console.log(new Rectangle(5, 8).area());
// Résultat attendu : 40
```

## Syntaxe

```js-nolint
class {
  // corps de la classe
}
class name {
  // corps de la classe
}
```

> [!NOTE]
> Une [instruction d'expression](/fr/docs/Web/JavaScript/Reference/Statements/Expression_statement) ne peut pas commencer par le mot-clé `class` afin d'éviter toute ambiguïté avec une [déclaration `class`](/fr/docs/Web/JavaScript/Reference/Statements/class). Le mot-clé `class` ne commence une expression que lorsqu'il apparaît dans un contexte qui ne peut pas accepter d'instructions.

### Paramètres

- `name` {{Optional_Inline}}
  - : Le nom de la classe, qui peut être utilisé à l'intérieur du corps de la classe pour faire référence à la classe.
- `class body`
  - : Les [éléments de la classe](/fr/docs/Web/JavaScript/Reference/Classes#class_body) entourés d'accolades.

### Valeur de retour

La fonction constructeur de la classe.

## Description

Un expression `class` est très similaire à, et a presque la même syntaxe qu'une [déclaration `class`](/fr/docs/Web/JavaScript/Reference/Statements/class). Comme pour les déclarations `class`, le corps d'une expression `class` est exécuté en [mode strict](/fr/docs/Web/JavaScript/Reference/Strict_mode). La principale différence entre une expression `class` et une déclaration `class` est le _nom de la classe_, qui peut être omis dans les expressions `class` pour créer des classes _anonymes_. Les expressions `class` permettent de redéfinir des classes, tandis que redéclarer une classe avec des déclarations `class` génère une {{JSxRef("SyntaxError")}}. Voir également le chapitre sur les [classes](/fr/docs/Web/JavaScript/Reference/Classes) pour plus d'informations.

## Exemples

### Une expression simple de classe

Ici, on utilise une expression de classe anonyme qu'on lie à la variable `Toto`.

```js
const Toto = class {
  constructor() {}
  truc() {
    return "Bonjour, le monde !";
  }
};

const instance = new Toto();
instance.truc(); // "Bonjour, le monde !"
Toto.name; // "Toto"
```

### Des expressions nommées

Si vous souhaitez faire référence à la classe actuelle à l'intérieur du corps de la classe, vous pouvez créer une _expression de classe nommée_. Le nom n'est visible que dans la portée de l'expression de classe elle-même.

```js
const Toto = class TotoNomme {
  constructor() {}
  quiEstLa() {
    return TotoNomme.name;
  }
};

const truc = new Toto();
truc.quiEstLa(); // "TotoNomme"
TotoNomme.name; // ReferenceError
Toto.name; // "TotoNomme"
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- La déclaration {{JSxRef("Statements/class", "class")}}
- {{JSxRef("Classes", "Les classes", "", 1)}}
