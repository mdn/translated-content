---
title: set
slug: Web/JavaScript/Reference/Functions/set
l10n:
  sourceCommit: 389605121ed8ea78cc1878f31bbca6759cc7417d
---

La syntaxe **`set`** lie une propriété d'objet à une fonction appelée lors d'une tentative de définition de cette propriété. Elle peut aussi être utilisée dans les [classes](/fr/docs/Web/JavaScript/Reference/Classes).

{{InteractiveExample("Démonstration JavaScript&nbsp;: Déclarer un mutateur")}}

```js interactive-example
const language = {
  set current(name) {
    this.log.push(name);
  },
  log: [],
};

language.current = "EN";
language.current = "FA";

console.log(language.log);
// Résultat attendu : Array ["EN", "FA"]
```

## Syntaxe

```js-nolint
{ set prop(val) { /* … */ } }
{ set [expression](val) { /* … */ } }
```

Il y a quelques restrictions supplémentaires concernant la syntaxe&nbsp;:

- Un mutateur doit avoir exactement un paramètre.

### Paramètres

- `prop`
  - : Le nom de la propriété à lier à la fonction donnée. De la même manière que pour les autres propriétés dans les [initialisations d'objet](/fr/docs/Web/JavaScript/Reference/Operators/Object_initializer), il peut s'agir d'une chaîne de caractères littérale, d'un nombre littéral ou d'un identifiant.
- `val`
  - : Un alias pour la variable qui contient la valeur qu'on souhaite affecter à `prop`.
- `expression`
  - : Vous pouvez également utiliser des expressions pour un nom de propriété calculé à lier à la fonction donnée.

## Description

En JavaScript, un mutateur peut être utilisé afin d'exécuter une fonction à chaque fois qu'on souhaite modifier la valeur d'une propriété donnée. La plupart du temps, les mutateurs sont utilisés avec les accesseurs afin de créer une pseudo-propriété.

Une propriété d'objet est soit une propriété de données, soit une propriété d'accesseur, mais elle ne peut pas être les deux à la fois. Consultez {{JSxRef("Object.defineProperty()")}} pour plus d'informations. La syntaxe du mutateur permet de définir la fonction de mutateur dans une initialisation d'objet.

```js
const obj = {
  set prop(val) {
    // mutateur, le code exécuté lors de la définition de obj.prop
  },
};
```

Les propriétés définies avec cette syntaxe sont des propriétés propres de l'objet créé, et elles sont configurables et énumérables.

## Exemples

### Définir un mutateur sur de nouveaux objets dans les initialisations d'objet

L'exemple suivant définit une pseudo-propriété `actuelle` de l'objet
`langue`. Lorsque l'affectation attribue une valeur à `actuelle`, le mutateur met à jour
`journal` avec cette valeur&nbsp;:

```js
const langue = {
  set actuelle(nom) {
    this.journal.push(nom);
  },
  journal: [],
};

langue.actuelle = "EN";
console.log(langue.journal); // ['EN']

langue.actuelle = "FA";
console.log(langue.journal); // ['EN', 'FA']
```

Notez que `actuelle` n'a pas d'accesseur, et toute tentative d'accès retourne `undefined`.

### Utiliser les mutateurs dans les classes

Vous pouvez utiliser exactement la même syntaxe pour définir des mutateurs d'instance publics accessibles sur les instances de classe. Dans les classes, vous n'avez pas besoin de mettre une virgule entre les méthodes.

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

Les propriétés de mutateur sont définies sur la propriété `prototype` de la classe et sont donc partagées par toutes les instances de la classe. Contrairement aux propriétés de mutateur des littéraux d'objet, celles des classes ne sont pas énumérables.

Les mutateurs statiques et privés utilisent des syntaxes similaires, décrites dans les pages [`static`](/fr/docs/Web/JavaScript/Reference/Classes/static) et [éléments privés](/fr/docs/Web/JavaScript/Reference/Classes/Private_elements).

### Supprimer un mutateur avec l'opérateur `delete`

Si vous souhaitez supprimer le mutateur, utilisez simplement {{JSxRef("delete")}}&nbsp;:

```js
delete language.current;
```

### Définir un mutateur sur des objets existants avec `defineProperty`

Pour ajouter un mutateur à un objet _existant_, utilisez {{JSxRef("Object.defineProperty()")}}.

```js
const o = { a: 0 };

Object.defineProperty(o, "b", {
  set(x) {
    this.a = x / 2;
  },
});

o.b = 10;
// Exécute le mutateur, qui affecte 10 / 2 (5) à la propriété 'a'

console.log(o.a); // 5
```

### Utiliser un nom de propriété calculé

```js
const expr = "toto";

const obj = {
  machin: "truc",
  set [expr](v) {
    this.machin = v;
  },
};

console.log(obj.machin); // "truc"

obj.toto = "machin";
// Exécute le mutateur

console.log(obj.machin); // "machin"
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- Le guide [pour travailler avec les objets](/fr/docs/Web/JavaScript/Guide/Working_with_objects)
- [Les fonctions](/fr/docs/Web/JavaScript/Reference/Functions)
- L'opérateur {{JSxRef("Functions/get", "get")}}
- La méthode statique {{JSxRef("Object.defineProperty()")}}
- [L'initialisation d'objet](/fr/docs/Web/JavaScript/Reference/Operators/Object_initializer)
- La déclaration {{JSxRef("Statements/class", "class")}}
- [Les propriétés d'accesseur](/fr/docs/Web/JavaScript/Reference/Operators/Property_accessors)
- [Changement incompatible ES5&nbsp;: les fonctions littérales d'accesseur et mutateur doivent désormais avoir exactement zéro ou un argument <sup>(angl.)</sup>](https://whereswalden.com/2010/08/22/incompatible-es5-change-literal-getter-and-setter-functions-must-now-have-exactly-zero-or-one-arguments/) par Jeff Walden (2010)
- [Changements supplémentaires SpiderMonkey&nbsp;: la syntaxe ancienne, ésotérique et très rarement utilisée pour créer des accesseurs et mutateurs est en cours de suppression <sup>(angl.)</sup>](https://whereswalden.com/2010/04/16/more-spidermonkey-changes-ancient-esoteric-very-rarely-used-syntax-for-creating-getters-and-setters-is-being-removed/) par Jeff Walden (2010)
