---
title: "TypeError: can't access/set private field or method: object is not the right class"
slug: Web/JavaScript/Reference/Errors/Get_set_missing_private
l10n:
  sourceCommit: 06e6e54baef7032c4e81ca93291fde0a0585de8b
---

L'exception JavaScript «&nbsp;can't access private field or method: object is not the right class&nbsp;» ou «&nbsp;can't set private field: object is not the right class&nbsp;» se produit lorsqu'un champ ou une méthode privée est lu ou écrit sur un objet qui ne possède pas cet [élément privé](/fr/docs/Web/JavaScript/Reference/Classes/Private_elements) défini.

## Message

```plain
TypeError: Cannot read private member #x from an object whose class did not declare it (basé sur le moteur V8)
TypeError: Cannot write private member #x to an object whose class did not declare it (basé sur le moteur V8)
TypeError: can't access private field or method: object is not the right class (Firefox)
TypeError: can't set private field: object is not the right class (Firefox)
TypeError: Cannot access invalid private field (evaluating 'this.#x') (Safari)
```

## Type d'erreur

{{JSxRef("TypeError")}}.

## Quel est le problème ?

Vous essayez de lire ou d'écrire un champ ou une méthode privée sur un objet, mais cet objet ne contient pas cet élément privé. Les propriétés d'instance privées ne peuvent être accessibles que sur les instances de la classe (y compris ses sous-classes) qui les déclare&nbsp;; les propriétés statiques privées ne peuvent être accessibles que sur la classe elle-même qui les déclare, et non sur les sous-classes.

Cette erreur se produit lorsque le nom privé existe dans la portée de la classe, mais que l'objet sur lequel il est accédé est invalide. Si le nom privé n'existe pas, vous obtenez plutôt une [erreur de syntaxe](/fr/docs/Web/JavaScript/Reference/Errors/Undeclared_private_field_or_method).

## Exemples

### Champs statiques/instance qui ne correspondent pas

Vous avez peut-être déclaré le champ comme un champ statique, mais vous essayez de l'accéder sur une instance, ou inversement.

```js example-bad
class MaClasse {
  static #x = 0;
  faireQuelqueChose() {
    console.log(this.#x);
  }
}

const obj = new MaClasse();
obj.faireQuelqueChose();
// TypeError: can't access private field: object is not the right class
```

Pour corriger cela, soit vous changez le champ pour qu'il soit un champ d'instance, soit vous accédez au champ sur la classe elle-même, soit vous déclarez un autre champ sur l'instance. Notez que l'espace de noms privé est partagé entre les propriétés statiques et d'instance, donc vous ne pouvez pas avoir un élément privé statique et d'instance portant le même nom.

```js example-good
class MaClasse {
  #x = 0;
  faireQuelqueChose() {
    console.log(this.#x);
  }
}

class MaClasse2 {
  static #x = 0;
  faireQuelqueChose() {
    console.log(MaClasse2.#x);
  }
}
```

### Mauvais objet utilisé

Vous avez peut-être une méthode qui accède à `this.#x`, mais elle est appelée avec une autre valeur de `this`.

```js example-bad
class RemplacementJSON {
  #compte = 0;
  fonc(cle, valeur) {
    if (typeof valeur === "object") {
      this.#compte++;
    }
    return valeur;
  }
}

JSON.stringify({ a: 1, b: { c: 2 } }, new RemplacementJSON().fonc);
// TypeError: can't access private field: object is not the right class
```

Ceci est dû au fait que {{JSxRef("JSON.stringify()")}} appelle la fonction de remplacement avec l'objet contenant `valeur` comme `this`, donc le champ privé n'est pas accessible. Pour corriger cela, vous pouvez lier la méthode à l'objet, ou utiliser une fonction fléchée, pour vous assurer que `remplaceur.fonc` est appelé avec la bonne valeur de `this`.

```js example-good
const remplaceur = new RemplacementJSON();
JSON.stringify({ a: 1, b: { c: 2 } }, remplaceur.fonc.bind(remplaceur));
JSON.stringify({ a: 1, b: { c: 2 } }, (...args) => remplaceur.fonc(...args));
```

La plupart du temps, si vous détachez accidentellement une méthode, la méthode s'appelle avec `undefined` comme `this`, ce qui entraîne une erreur différente (<i lang="en">TypeError: can't convert undefined to object</i>). Cette erreur ne se produit que lorsque la méthode est appelée avec un objet différent comme `this`, soit en utilisant {{JSxRef("Function/call", "call()")}} ou {{JSxRef("Function/apply", "apply()")}}, soit en passant la méthode comme rappel à une fonction qui l'appelle avec une valeur `this` différente.

Si vous ne savez pas avec certitude que l'objet contient l'élément privé, comme dans le code suivant&nbsp;:

```js
class MaClasse {
  #x = 0;
  static faireQuelqueChose(obj) {
    console.log(obj.#x); // Levée si obj n'est pas une instance de MaClasse
  }
}
```

Vous pouvez d'abord utiliser l'opérateur {{JSxRef("Operators/in", "in")}} pour effectuer une _vérification de marque_.

```js
class MaClasse {
  #x = 0;
  static faireQuelqueChose(obj) {
    if (!(#x in obj)) {
      return;
    }
    console.log(obj.#x);
  }
}
```

### Accéder aux éléments statiques des sous-classes

Si vous avez une [propriété statique privée](/fr/docs/Web/JavaScript/Reference/Classes/Private_elements#champs_statiques_privés), vous pouvez y accéder uniquement sur la classe qui la déclare, pas sur les sous-classes.

```js example-bad
class MaClasse {
  static #x = 0;
  faireQuelqueChose() {
    console.log(this.#x);
  }
}

class MaSousClasse extends MaClasse {}

MaSousClasse.faireQuelqueChose();
// TypeError: can't access private field: object is not the right class
```

Pour corriger cela, n'accédez jamais aux propriétés statiques privées par l'intermédiaire de `this`. À la place, indiquez toujours explicitement le nom de la classe.

```js example-good
class MaClasse {
  static #x = 0;
  faireQuelqueChose() {
    console.log(MaClasse.#x);
  }
}
```

### Accéder aux éléments privés de même nom dans une autre classe

Contrairement aux propriétés normales de chaîne de caractères ou de symbole, les classes ne partagent pas les noms privés. Si vous avez un élément privé de même nom dans deux classes, les éléments restent différents, et vous ne pouvez pas accéder à l'élément privé d'une classe depuis une autre classe.

```js example-bad
class MaClasse {
  #x = 0;
}

class MonAutreClasse {
  #x = 1;
  faireQuelqueChose(o) {
    console.log(o.#x);
  }
}

const obj = new MaClasse();
new MonAutreClasse().faireQuelqueChose(obj);
// TypeError: can't access private field: object is not the right class
```

### Ajouter des éléments privés à des objets sans lien

Vous ne pouvez pas ajouter dynamiquement des éléments privés à des objets sans lien.

```js example-bad
class MaClasse {
  #x = 0;
  static tamponner(obj) {
    obj.#x = 1;
  }
}

MaClasse.tamponner({});
// TypeError: can't set private field: object is not the right class
```

Si vous voulez vraiment faire cela, envisagez l'astuce du [remplacement de la valeur de retour](/fr/docs/Web/JavaScript/Reference/Classes/Private_elements#retourner_un_objet_différent). Cependant, en général, vous voulez probablement utiliser un {{JSxRef("WeakMap")}} à la place.

```js example-good
class MaClasse {
  static #objToX = new WeakMap();
  static tamponner(obj) {
    MaClasse.#objToX.set(obj, 1);
  }
}

MaClasse.tamponner({});
```

## Voir aussi

- [Les classes](/fr/docs/Web/JavaScript/Reference/Classes)
- [Les éléments privés](/fr/docs/Web/JavaScript/Reference/Classes/Private_elements)
