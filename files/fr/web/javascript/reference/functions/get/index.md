---
title: get
slug: Web/JavaScript/Reference/Functions/get
l10n:
  sourceCommit: 389605121ed8ea78cc1878f31bbca6759cc7417d
---

La syntaxe **`get`** permet de lier une propriété d'un objet à une fonction qui s'appelle lorsqu'on accède à cette propriété. Elle peut également être utilisée dans les [classes](/fr/docs/Web/JavaScript/Reference/Classes).

{{InteractiveExample("Démonstration JavaScript&nbsp;: Fonctions accesseur")}}

```js interactive-example
const obj = {
  log: ["a", "b", "c"],
  get latest() {
    return this.log[this.log.length - 1];
  },
};

console.log(obj.latest);
// Résultat attendu : "c"
```

## Syntaxe

```js-nolint
{ get prop() { /* … */ } }
{ get [expression]() { /* … */ } }
```

Il existe quelques restrictions supplémentaires concernant la syntaxe&nbsp;:

- Un accesseur doit avoir exactement zéro paramètre.

### Paramètres

- `prop`
  - : Le nom de la propriété à lier à la fonction donnée. De la même manière que pour les autres propriétés dans les [initialisations d'objet](/fr/docs/Web/JavaScript/Reference/Operators/Object_initializer), il peut s'agir d'une chaîne de caractères littérale, d'un nombre littéral ou d'un identifiant.
- `expression`
  - : Vous pouvez également utiliser des expressions renvoyant un nom de propriété calculé pour le lier à la fonction donnée.

## Description

Parfois, il est souhaitable de permettre l'accès à une propriété qui retourne une valeur calculée dynamiquement, ou vous pouvez vouloir refléter l'état d'une variable interne sans nécessiter l'utilisation d'appels de méthode explicites. En JavaScript, cela peut être réalisé à l'aide d'un _accesseur_.

Une propriété d'objet est soit une propriété de données, soit une propriété d'accesseur, mais elle ne peut pas être les deux à la fois. Consultez {{JSxRef("Object.defineProperty()")}} pour plus d'informations. La syntaxe de l'accesseur permet de définir la fonction accesseur dans une initialisation d'objet.

```js
const obj = {
  get prop() {
    // l'accesseur, le code exécuté lors de la lecture de obj.prop
    return uneValeur;
  },
};
```

Les propriétés définies en utilisant cette syntaxe sont des propriétés propres de l'objet créé, et elles sont configurables et énumérables.

## Exemples

### Définir un accesseur sur de nouveaux objets dans les initialisations d'objet

Cela va créer une pseudo-propriété `dernier` pour l'objet `obj`, qui retourne le dernier élément du tableau `journal`.

```js
const obj = {
  journal: ["exemple", "test"],
  get dernier() {
    return this.journal.at(-1);
  },
};
console.log(obj.dernier); // "test"
```

Notez que tenter d'assigner une valeur à `dernier` ne la change pas.

### Utiliser les accesseurs dans les classes

Vous pouvez utiliser exactement la même syntaxe pour définir des accesseurs d'instance publics disponibles sur les instances de classe. Dans les classes, vous n'avez pas besoin du séparateur de virgule entre les méthodes.

```js
class ClasseAvecGetSet {
  #msg = "bonjour le monde";
  get msg() {
    return this.#msg;
  }
  set msg(x) {
    this.#msg = `bonjour ${x}`;
  }
}

const instance = new ClasseAvecGetSet();
console.log(instance.msg); // "bonjour le monde"

instance.msg = "petit biscuit";
console.log(instance.msg); // "bonjour petit biscuit"
```

Les propriétés accesseurs sont définies sur la propriété `prototype` de la classe et sont donc partagées par toutes les instances de la classe. Contrairement aux propriétés accesseurs dans les littéraux d'objet, les propriétés accesseurs dans les classes ne sont pas énumérables.

Les accesseurs statiques et les accesseurs privés utilisent des syntaxes similaires, qui sont décrites dans les pages [`static`](/fr/docs/Web/JavaScript/Reference/Classes/static) et [éléments privés](/fr/docs/Web/JavaScript/Reference/Classes/Private_elements).

### Supprimer un accesseur en utilisant l'opérateur `delete`

Si vous voulez supprimer l'accesseur, vous pouvez simplement utiliser {{JSxRef("delete")}}&nbsp;:

```js
delete obj.dernier;
```

### Définir un accesseur sur des objets existants en utilisant `defineProperty`

Pour ajouter un accesseur à un objet existant ultérieurement à tout moment, utilisez {{JSxRef("Object.defineProperty()")}}.

```js
const o = { a: 0 };

Object.defineProperty(o, "b", {
  get() {
    return this.a + 1;
  },
});

console.log(o.b); // Exécute l'accesseur, ce qui donne a + 1 (qui est 1)
```

### Utiliser un nom de propriété calculé

```js
const expr = "toto";

const obj = {
  get [expr]() {
    return "truc";
  },
};

console.log(obj.toto); // "truc"
```

### Définir des accesseurs statiques

```js
class MaConstante {
  static get toto() {
    return "toto";
  }
}

console.log(MaConstante.toto); // 'toto'
MaConstante.toto = "truc";
console.log(MaConstante.toto); // 'toto', la valeur d'un accesseur statique ne peut pas être modifiée
```

### Accesseurs intelligents / auto-remplaçants / paresseux

Les accesseurs vous permettent de _définir_ une propriété d'un objet, mais ils ne _calculent_ pas la valeur de la propriété tant qu'elle n'est pas accédée. Un accesseur reporte le coût du calcul de la valeur jusqu'à ce que la valeur soit nécessaire. Si elle n'est jamais nécessaire, vous ne payez jamais ce coût.

Une technique d'optimisation supplémentaire pour rendre paresseux ou retarder le calcul d'une valeur de propriété et la mettre en cache pour un accès ultérieur consiste à utiliser des accesseurs _intelligents_ (ou _{{Glossary("Memoization", "mémoïsés")}}_). La valeur est calculée la première fois que l'accesseur est appelé, puis mise en cache afin que les accès suivants retournent la valeur mise en cache sans la recalculer. C'est utile dans les situations suivantes&nbsp;:

- Si le calcul de la valeur d'une propriété est coûteux (prend beaucoup de RAM ou de temps CPU, lance des fils d'exécution de travail, récupère un fichier distant, etc.).
- Si la valeur n'est pas nécessaire pour le moment. Elle est utilisée plus tard, ou dans certains cas, elle n'est pas utilisée du tout.
- Si elle est utilisée, elle est accédée plusieurs fois, et il n'est pas nécessaire de recalculer cette valeur, car elle ne change jamais ou ne doit pas être recalculée.

> [!NOTE]
> Cela signifie que vous ne devez pas écrire un accesseur paresseux pour une propriété dont vous vous attendez à ce que la valeur change, car si l'accesseur est paresseux, il ne recalcule pas la valeur.
>
> Notez que les accesseurs ne sont pas «&nbsp;paresseux&nbsp;» ou «&nbsp;{{Glossary("Memoization", "mémoïsés")}}&nbsp;» par nature&nbsp;; vous devez implémenter cette technique si vous souhaitez ce comportement.

Dans l'exemple suivant, l'objet possède un accesseur comme propriété propre. Lors de l'accès à la propriété, celle-ci est supprimée de l'objet et rajoutée, mais implicitement comme propriété de données cette fois. Enfin, la valeur est retournée.

```js
const obj = {
  get notifier() {
    delete this.notifier;
    this.notifier = document.getElementById("bookmarked-notification-anchor");
    return this.notifier;
  },
};
```

### Détection de fonctionnalités

De nombreuses fonctions acceptent un objet et récupèrent ses propriétés individuelles comme paramètres distincts (cet objet passé en paramètre est appelé un _objet d'options_). Vous pouvez détecter si une option précise est prise en charge en utilisant un accesseur pour suivre si la propriété a été récupérée. Cet exemple vérifie si l'option `colorType` est prise en charge par la méthode {{DOMxRef("HTMLCanvasElement.getContext()")}}.

```js
function estTypeCouleurPrisEnCharge() {
  let prisEnCharge = false;
  const obj = {
    get typeCouleur() {
      prisEnCharge = true;
      return undefined;
    },
  };
  document.createElement("canvas").getContext("2d", obj);
  return prisEnCharge;
}
```

### `get` et `defineProperty`

Bien que l'utilisation du mot-clé `get` et de {{JSxRef("Object.defineProperty()")}} produise des résultats similaires, une différence subtile les distingue lorsqu'ils sont utilisés sur des [classes](/fr/docs/Web/JavaScript/Reference/Classes). La syntaxe `get` définit la propriété sur le prototype de l'instance, tandis que {{JSxRef("Object.defineProperty()")}} définit la propriété sur l'instance à laquelle elle s'applique.

```js
class Exemple {
  get bonjour() {
    return "le monde";
  }
}

const obj = new Exemple();
console.log(obj.bonjour);
// "le monde"

console.log(Object.getOwnPropertyDescriptor(obj, "bonjour"));
// undefined

console.log(
  Object.getOwnPropertyDescriptor(Object.getPrototypeOf(obj), "bonjour"),
);
// { configurable: true, enumerable: false, get: function get bonjour() { return 'le monde'; }, set: undefined }
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- Le guide [de travail avec les objets](/fr/docs/Web/JavaScript/Guide/Working_with_objects)
- [Les fonctions](/fr/docs/Web/JavaScript/Reference/Functions)
- L'opérateur {{JSxRef("Functions/set", "set")}}
- La méthode statique {{JSxRef("Object.defineProperty()")}}
- [L'initialisation d'objet](/fr/docs/Web/JavaScript/Reference/Operators/Object_initializer)
- La déclaration {{JSxRef("Statements/class", "class")}}
- [Les accesseurs de propriété](/fr/docs/Web/JavaScript/Reference/Operators/Property_accessors)
- [Changement incompatible ES5&nbsp;: les fonctions littérales d'accesseur et mutateur doivent maintenant avoir exactement zéro ou un argument <sup>(angl.)</sup>](https://whereswalden.com/2010/08/22/incompatible-es5-change-literal-getter-and-setter-functions-must-now-have-exactly-zero-or-one-arguments/) par Jeff Walden (2010)
- [Changements supplémentaires de SpiderMonkey&nbsp;: la syntaxe ancienne, ésotérique et très rarement utilisée pour créer des accesseurs et mutateurs est en cours de suppression](https://whereswalden.com/2010/04/16/more-spidermonkey-changes-ancient-esoteric-very-rarely-used-syntax-for-creating-getters-and-setters-is-being-removed/) par Jeff Walden (2010)
