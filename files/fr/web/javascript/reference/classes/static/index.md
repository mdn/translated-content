---
title: static
slug: Web/JavaScript/Reference/Classes/static
l10n:
  sourceCommit: 389605121ed8ea78cc1878f31bbca6759cc7417d
---

Le mot-clé **`static`** permet de définir une [méthode ou un champ statique](/fr/docs/Web/JavaScript/Reference/Classes#champs_et_méthodes_statiques) pour une classe, ou un [bloc d'initialisation statique](/fr/docs/Web/JavaScript/Reference/Classes/Static_initialization_blocks) (voir le lien pour plus d'informations sur cette utilisation). Les propriétés statiques ne peuvent pas être directement accessibles sur les instances de la classe. Elles sont plutôt accessibles sur la classe elle-même.

Les méthodes statiques sont souvent des fonctions utilitaires, telles que des fonctions pour créer ou cloner des objets, tandis que les propriétés statiques sont utiles pour les caches, la configuration fixe ou toute autre donnée que vous n'avez pas besoin de répliquer sur les instances.

> [!NOTE]
> Dans le contexte des classes, le contenu du MDN Web Docs utilise les termes propriétés et [champs](/fr/docs/Web/JavaScript/Reference/Classes/Public_class_fields) de manière interchangeable.

{{InteractiveExample("Démonstration JavaScript&nbsp;: Classe statique", "taller")}}

```js interactive-example
class ClassWithStaticMethod {
  static staticProperty = "uneValeur";
  static staticMethod() {
    return "la méthode statique a été appelée.";
  }
  static {
    console.log("Le bloc d'initialisation statique de la classe a été appelé");
  }
}

console.log(ClassWithStaticMethod.staticProperty);
// Résultat attendu : "uneValeur"
console.log(ClassWithStaticMethod.staticMethod());
// Résultat attendu : "la méthode statique a été appelée."
```

## Syntaxe

```js-nolint
class ClassWithStatic {
  static staticField;
  static staticFieldWithInitializer = value;
  static staticMethod() {
    // …
  }
}
```

Il existe quelques restrictions syntaxiques supplémentaires&nbsp;:

- Le nom d'une propriété statique (champ ou méthode) ne peut pas être `prototype`.
- Le nom d'un champ de classe (statique ou d'instance) ne peut pas être `constructor`.

## Description

Cette page présente les propriétés statiques publiques des classes, qui comprennent les méthodes statiques, les accesseurs statiques et les champs statiques.

- Pour les fonctionnalités statiques privées, voir [les éléments privés](/fr/docs/Web/JavaScript/Reference/Classes/Private_elements).
- Pour les fonctionnalités d'instance, voir [les définitions de méthodes](/fr/docs/Web/JavaScript/Reference/Functions/Method_definitions), [l'accesseur](/fr/docs/Web/JavaScript/Reference/Functions/get), [le mutateur](/fr/docs/Web/JavaScript/Reference/Functions/set) et [les champs publics de classe](/fr/docs/Web/JavaScript/Reference/Classes/Public_class_fields).

Les fonctionnalités statiques publiques sont déclarées avec le mot-clé `static`. Elles sont ajoutées au constructeur de la classe lors de [l'évaluation de la classe](/fr/docs/Web/JavaScript/Reference/Classes#ordre_dévaluation) à l'aide de la sémantique [`[[DefineOwnProperty]]`](/fr/docs/Web/JavaScript/Reference/Global_Objects/Proxy/Proxy/defineProperty) (qui est essentiellement {{JSxRef("Object.defineProperty()")}}). Elles sont de nouveau accessibles depuis le constructeur de la classe.

Les méthodes statiques sont souvent des fonctions utilitaires, telles que des fonctions pour créer ou cloner des instances. Les champs statiques publics sont utiles lorsque vous voulez qu'un champ existe une seule fois par classe, et non sur chaque instance de classe que vous créez. C'est utile pour les caches, les configurations fixes ou toute autre donnée que vous n'avez pas besoin de répliquer sur les instances.

Les noms des champs statiques peuvent être [calculés](/fr/docs/Web/JavaScript/Reference/Operators/Object_initializer#noms_de_propriété_calculés). La valeur de `this` dans l'expression calculée est le `this` qui entoure la définition de la classe, et référencer le nom de la classe déclenche une {{JSxRef("ReferenceError")}}, car la classe n'est pas encore initialisée. {{JSxRef("Operators/await", "await")}} et {{JSxRef("Operators/yield", "yield")}} fonctionnent comme prévu dans cette expression.

Les champs statiques peuvent avoir une expression d'initialisation. Les champs statiques sans expression d'initialisation reçoivent la valeur `undefined`. Les sous-classes ne réinitialisent pas les champs statiques publics, mais peuvent y accéder par la chaîne de prototypes.

```js
class ClasseAvecChampStatique {
  static champStatique;
  static champStatiqueAvecExpressionInitialisation = "champ statique";
}

class SousClasseAvecChampStatique extends ClasseAvecChampStatique {
  static champStatiqueSousClasse = "champ de sous-classe";
}

console.log(Object.hasOwn(ClasseAvecChampStatique, "champStatique")); // true
console.log(ClasseAvecChampStatique.champStatique); // undefined
console.log(ClasseAvecChampStatique.champStatiqueAvecExpressionInitialisation); // "champ statique"
console.log(
  SousClasseAvecChampStatique.champStatiqueAvecExpressionInitialisation,
); // "champ statique"
console.log(SousClasseAvecChampStatique.champStatiqueSousClasse); // "champ de sous-classe"
```

Dans l'expression d'initialisation du champ, [`this`](/fr/docs/Web/JavaScript/Reference/Operators/this) fait référence à la classe actuelle (à laquelle vous pouvez également accéder par son nom), et [`super`](/fr/docs/Web/JavaScript/Reference/Operators/super) fait référence au constructeur de la classe de base.

```js
class ClasseAvecChampStatique {
  static champStatiqueSimple = "champ statique simple";
  static autreChampStatiqueSimple = this.champStatiqueSimple;

  static methodeStatiqueSimple() {
    return "résultat de la méthode statique simple";
  }
}

class SousClasseAvecChampStatique extends ClasseAvecChampStatique {
  static champStatiqueSousClasse = super.methodeStatiqueSimple();
}

console.log(ClasseAvecChampStatique.autreChampStatiqueSimple); // "champ statique simple"
console.log(SousClasseAvecChampStatique.champStatiqueSousClasse); // "résultat de la méthode statique simple"
```

L'expression est évaluée de manière synchrone. N'utilisez pas {{JSxRef("Operators/await", "await")}} ni {{JSxRef("Operators/yield", "yield")}} dans l'expression d'initialisation. (Considérez que l'expression d'initialisation est implicitement enveloppée dans une fonction.)

Les expressions d'initialisation des champs statiques et les [blocs d'initialisation statique](/fr/docs/Web/JavaScript/Reference/Classes/Static_initialization_blocks) sont évaluées une par une. Les expressions d'initialisation des champs peuvent faire référence aux valeurs des champs qui les précèdent, mais pas à celles qui les suivent. Toutes les méthodes statiques sont ajoutées au préalable et accessibles, bien que leur appel puisse ne pas se comporter comme prévu si elles font référence à des champs déclarés après celui en cours d'initialisation.

> [!NOTE]
> Ce point est plus important pour les [champs statiques privés](/fr/docs/Web/JavaScript/Reference/Classes/Private_elements), car accéder à un champ privé non initialisé déclenche une {{JSxRef("TypeError")}}, même si le champ privé est déclaré plus bas. (Si le champ privé n'est pas déclaré, une {{JSxRef("SyntaxError")}} précoce se produit.)

## Exemples

### Utiliser les membres statiques des classes

L'exemple suivant montre plusieurs points&nbsp;:

1. Comment définir un membre statique (méthode ou propriété) sur une classe.
2. Qu'une classe avec un membre statique peut être sous-classée.
3. Comment appeler ou ne pas appeler un membre statique.

```js
class Tripler {
  static nomPersonnalise = "Tripler";
  static description = "Je triple le nombre que vous indiquez";
  static calculer(n = 1) {
    return n * 3;
  }
}

class TripleAuCarre extends Tripler {
  static descriptionLongue;
  static description = "Je mets au carré le triple de tout nombre indiqué";
  static calculer(n) {
    return super.calculer(n) * super.calculer(n);
  }
}

console.log(Tripler.description); // 'Je triple le nombre indiqué'
console.log(Tripler.calculer()); // 3
console.log(Tripler.calculer(6)); // 18

const tp = new Tripler();

console.log(TripleAuCarre.calculer(3)); // 81 (n'est pas affecté par l'instanciation du parent)
console.log(TripleAuCarre.description); // 'Je mets au carré le triple de tout nombre indiqué'
console.log(TripleAuCarre.descriptionLongue); // undefined
console.log(TripleAuCarre.nomPersonnalise); // 'Tripler'

// Ceci lève une erreur parce que calculer() est un membre statique, pas un membre d'instance.
console.log(tp.calculer()); // 'tp.calculer is not a function'
```

### Appeler les membres statiques depuis une autre méthode statique

Pour appeler une méthode ou une propriété statique depuis une autre méthode statique de la même classe, vous pouvez utiliser le mot-clé [`this`](/fr/docs/Web/JavaScript/Reference/Operators/this).

```js
class AppelMethodeStatique {
  static proprieteStatique = "propriété statique";
  static methodeStatique() {
    return `La méthode statique et ${this.proprieteStatique} sont appelées`;
  }
  static autreMethodeStatique() {
    return `${this.methodeStatique()} depuis une autre méthode statique`;
  }
}
AppelMethodeStatique.methodeStatique();
// 'La méthode statique et propriété statique sont appelées'

AppelMethodeStatique.autreMethodeStatique();
// 'La méthode statique et propriété statique sont appelées depuis une autre méthode statique'
```

### Appeler des membres statiques depuis le constructeur d'une classe et d'autres méthodes

Les membres statiques ne sont pas directement accessibles en utilisant le mot-clé {{JSxRef("this")}} depuis des méthodes non statiques. Vous devez les appeler en utilisant le nom de la classe&nbsp;:
`NOM_DE_LA_CLASSE.NOM_DE_LA_METHODE_STATIQUE()` / `NOM_DE_LA_CLASSE.NOM_DE_LA_PROPRIETE_STATIQUE` ou en appelant la méthode comme une propriété du `constructor`&nbsp;: `this.constructor.NOM_DE_LA_METHODE_STATIQUE()` / `this.constructor.NOM_DE_LA_PROPRIETE_STATIQUE`

```js
class AppelMethodeStatique {
  constructor() {
    console.log(AppelMethodeStatique.proprieteStatique); // 'propriété statique'
    console.log(this.constructor.proprieteStatique); // 'propriété statique'
    console.log(AppelMethodeStatique.methodeStatique()); // 'La méthode statique et propriété statique sont appelées'
    console.log(this.constructor.methodeStatique()); // 'La méthode statique et propriété statique sont appelées'
  }

  static proprieteStatique = "propriété statique";
  static methodeStatique() {
    return "La méthode statique et propriété statique sont appelées";
  }
}
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- Le guide [pour utiliser les classes](/fr/docs/Web/JavaScript/Guide/Using_classes)
- [Les classes](/fr/docs/Web/JavaScript/Reference/Classes)
- [Blocs d'initialisation statique](/fr/docs/Web/JavaScript/Reference/Classes/Static_initialization_blocks)
- La déclaration {{JSxRef("Statements/class", "class")}}
