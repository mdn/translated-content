---
title: Définir une méthode
slug: Web/JavaScript/Reference/Functions/Method_definitions
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

La **définition de méthode** est une syntaxe plus courte pour définir une propriété de fonction dans une initialisation d'objet. Elle peut également être utilisée dans les [classes](/fr/docs/Web/JavaScript/Reference/Classes).

{{InteractiveExample("Démonstration JavaScript&nbsp;: Définitions de méthodes")}}

```js interactive-example
const obj = {
  toto() {
    return "truc";
  },
};

console.log(obj.toto());
// Résultat attendu : "truc"
```

## Syntaxe

```js-nolint
({
  property(parameters) {},
  *generator(parameters) {},
  async property(parameters) {},
  async *generator(parameters) {},

  // avec les clés calculées
  [expression](parameters) {},
  *[expression](parameters) {},
  async [expression](parameters) {},
  async *[expression](parameters) {},
})
```

## Description

La syntaxe raccourcie est similaire aux [accesseurs](/fr/docs/Web/JavaScript/Reference/Functions/get) et [mutateurs](/fr/docs/Web/JavaScript/Reference/Functions/set).

Le code suivant&nbsp;:

```js
const obj = {
  toto: function () {
    // …
  },
  truc: function () {
    // …
  },
};
```

Vous êtes maintenant en mesure de raccourcir cela en&nbsp;:

```js
const obj = {
  toto() {
    // …
  },
  truc() {
    // …
  },
};
```

Les propriétés définies en utilisant cette syntaxe sont des propriétés propres de l'objet créé, et elles sont configurables, énumérables et modifiables, tout comme les propriétés normales.

Les propriétés [`function*`](/fr/docs/Web/JavaScript/Reference/Statements/function*), [`async function`](/fr/docs/Web/JavaScript/Reference/Statements/async_function) et [`async function*`](/fr/docs/Web/JavaScript/Reference/Statements/async_function*) ont toutes leur propre syntaxe de méthode&nbsp;; voir les exemples ci-dessous.

Cependant, notez que la syntaxe des méthodes n'est pas équivalente à une propriété normale ayant une fonction comme valeur — il existe des différences sémantiques. Cela rend les méthodes définies dans les littéraux d'objet plus cohérentes avec les méthodes des [classes](/fr/docs/Web/JavaScript/Reference/Classes).

### Les définitions de méthodes ne sont pas constructibles

Les méthodes ne peuvent pas être des constructeurs&nbsp;! Elles lancent une {{JSxRef("TypeError")}} si vous essayez de les instancier. En revanche, une propriété créée en tant que fonction peut être utilisée comme constructeur.

```js example-bad
const obj = {
  methode() {},
};
new obj.methode(); // TypeError: obj.methode is not a constructor
```

### Utiliser `super` dans les définitions de méthodes

Seules les fonctions définies en tant que méthodes ont accès au mot-clé {{JSxRef("super")}}. `super.prop` recherche la propriété sur le prototype de l'objet sur lequel la méthode a été initialisée.

```js-nolint example-bad
const obj = {
  __proto__: {
    prop: "toto",
  },
  pasUneMethode: function () {
    console.log(super.prop); // SyntaxError: 'super' keyword unexpected here
  },
};
```

## Exemples

### Utiliser les définitions de méthodes

```js
const obj = {
  a: "toto",
  b() {
    return this.a;
  },
};
console.log(obj.b()); // "toto"
```

### Définir des méthodes dans les classes

Vous pouvez utiliser exactement la même syntaxe pour définir des méthodes d'instance publiques accessibles sur les instances de classe. Dans les classes, vous n'avez pas besoin de virgule entre les méthodes.

```js
class ClasseAvecMethodesInstancePublique {
  methodePublique() {
    return "bonjour le monde";
  }
  secondeMethodePublique() {
    return "au revoir le monde";
  }
}

const instance = new ClasseAvecMethodesInstancePublique();
console.log(instance.methodePublique()); // "bonjour le monde"
```

Les méthodes d'instance publiques sont définies sur la propriété `prototype` de la classe et sont ainsi partagées par toutes les instances de la classe. Elles sont modifiables, non énumérables et configurables.

Dans les méthodes d'instance, {{JSxRef("this")}} et {{JSxRef("super")}} fonctionnent comme dans les méthodes normales. En général, `this` fait référence à l'instance elle-même. Dans les sous-classes, `super` permet d'accéder au prototype de l'objet auquel la méthode est attachée, ce qui permet d'appeler les méthodes de la super-classe.

```js
class ClasseSimple {
  msg = "bonjour le monde";
  methodeSimplePublique() {
    return this.msg;
  }
}

class SousClasse extends ClasseSimple {
  sousMethodePublique() {
    return super.methodeSimplePublique();
  }
}

const instance = new SousClasse();
console.log(instance.sousMethodePublique()); // "bonjour le monde"
```

Les méthodes statiques et privées utilisent des syntaxes similaires, décrites dans les pages [`static`](/fr/docs/Web/JavaScript/Reference/Classes/static) et [éléments privés](/fr/docs/Web/JavaScript/Reference/Classes/Private_elements).

### Noms de propriétés calculés

La syntaxe des méthodes prend également en charge les [noms de propriétés calculés](/fr/docs/Web/JavaScript/Reference/Operators/Object_initializer#noms_de_propriétés_calculés).

```js
const truc = {
  toto0: function () {
    return 0;
  },
  toto1() {
    return 1;
  },
  ["toto".toUpperCase()]() {
    return 2;
  },
};

console.log(truc.toto0()); // 0
console.log(truc.toto1()); // 1
console.log(truc.TOTO()); // 2
```

### Méthodes génératrices

Notez que l'astérisque (`*`) dans la syntaxe des méthodes génératrices doit se trouver _avant_ le nom de propriété de la méthode génératrice. (Ainsi, `* g(){}` fonctionne, mais `g *(){}` ne fonctionne pas.)

```js
// Utilise une propriété nommée
const obj = {
  g: function* () {
    let index = 0;
    while (true) {
      yield index++;
    }
  },
};

// Le même objet utilisant la syntaxe raccourcie
const obj2 = {
  *g() {
    let index = 0;
    while (true) {
      yield index++;
    }
  },
};

const it = obj2.g();
console.log(it.next().value); // 0
console.log(it.next().value); // 1
```

### Méthodes asynchrones

```js
// Utilise une propriété nommée
const obj = {
  f: async function () {
    await unePromesse;
  },
};

// Le même objet utilisant la syntaxe raccourcie
const obj2 = {
  async f() {
    await unePromesse;
  },
};
```

### Méthodes génératrices asynchrones

```js
// Utilise une propriété nommée
const obj = {
  f: async function* () {
    yield 1;
    yield 2;
    yield 3;
  },
};

// Le même objet utilisant la syntaxe raccourcie
const obj2 = {
  async *f() {
    yield 1;
    yield 2;
    yield 3;
  },
};
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- Le guide [pour travailler avec les objets](/fr/docs/Web/JavaScript/Guide/Working_with_objects)
- [Les fonctions](/fr/docs/Web/JavaScript/Reference/Functions)
- L'opérateur {{JSxRef("Functions/get", "get")}}
- L'opérateur {{JSxRef("Functions/set", "set")}}
- [Initialisation d'objet](/fr/docs/Web/JavaScript/Reference/Operators/Object_initializer)
- La déclaration {{JSxRef("Statements/class", "class")}}
