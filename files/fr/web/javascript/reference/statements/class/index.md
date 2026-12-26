---
title: class
slug: Web/JavaScript/Reference/Statements/class
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

La déclaration **`class`** crée une {{Glossary("binding", "liaison")}} d'une nouvelle [classe](/fr/docs/Web/JavaScript/Reference/Classes) avec le nom fourni.

Vous pouvez également définir des classes en utilisant [l'expression `class`](/fr/docs/Web/JavaScript/Reference/Operators/class).

{{InteractiveExample("Démonstration JavaScript&nbsp;: déclaration class")}}

```js interactive-example
class Polygon {
  constructor(height, width) {
    this.area = height * width;
  }
}

console.log(new Polygon(4, 3).area);
// Résultat attendu : 12
```

## Syntaxe

```js-nolint
class name {
  // class body
}
class name extends otherName {
  // class body
}
```

## Description

Le corps d'une déclaration de classe est exécuté en [mode strict](/fr/docs/Web/JavaScript/Reference/Strict_mode). La déclaration `class` est très similaire à {{JSxRef("Statements/let", "let")}}:

- Les déclarations `class` sont limitées aux blocs ainsi qu'aux fonctions.
- Les déclarations `class` ne peuvent être accédées qu'après l'endroit où elles ont été déclarées (voir [zone morte temporaire](/fr/docs/Web/JavaScript/Reference/Statements/let#zone_morte_temporaire_tdz)). Pour cette raison, les déclarations `class` sont généralement considérées comme [n'étant pas remontées](/fr/docs/Glossary/Hoisting) (contrairement aux [déclarations de fonctions](/fr/docs/Web/JavaScript/Reference/Statements/function)).
- Les déclarations `class` ne créent pas de propriétés sur {{JSxRef("globalThis")}} lorsqu'elles sont déclarées au niveau supérieur d'un script (contrairement aux [déclarations de fonctions](/fr/docs/Web/JavaScript/Reference/Statements/function)).
- Les déclarations `class` ne peuvent pas être [redéclarées](/fr/docs/Web/JavaScript/Reference/Statements/let#redéclarations) par une autre déclaration dans la même portée.

En dehors du corps de la classe, les déclarations `class` peuvent être réassignées comme `let`, mais il est conseillé d'éviter de le faire. À l'intérieur du corps de la classe, la liaison est constante comme `const`.

```js
class Toto {
  static {
    Toto = 1; // TypeError: Assignment to constant variable.
  }
}

class Toto2 {
  truc = (Toto2 = 1); // TypeError: Assignment to constant variable.
}

class Toto3 {}
Toto3 = 1;
console.log(Toto3); // 1
```

## Exemples

### Déclaration d'une classe

Dans l'exemple qui suit, on définit d'abord une classe nommée `Rectangle`, puis on l'étend pour créer une classe nommée `RectangleRempli`.

Notez que `super()`, utilisé dans le `constructor`, ne peut être utilisé que dans les constructeurs, et _doit_ être appelé _avant_ que le mot-clé `this` puisse être utilisé.

```js
class Rectangle {
  constructor(hauteur, largeur) {
    this.nom = "Rectangle";
    this.hauteur = hauteur;
    this.largeur = largeur;
  }
}

class RectangleRempli extends Rectangle {
  constructor(hauteur, largeur, couleur) {
    super(hauteur, largeur);
    this.nom = "Rectangle rempli";
    this.couleur = couleur;
  }
}
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- La déclaration {{JSxRef("Statements/function", "function")}}
- [L'expression `class`](/fr/docs/Web/JavaScript/Reference/Operators/class)
- [Les classes](/fr/docs/Web/JavaScript/Reference/Classes)
