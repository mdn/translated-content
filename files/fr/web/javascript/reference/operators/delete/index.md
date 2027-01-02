---
title: delete
slug: Web/JavaScript/Reference/Operators/delete
l10n:
  sourceCommit: 20093e6d064fe1a7efd57e70b99b4af9bb5fa970
---

L'opérateur **`delete`** permet de retirer une propriété d'un objet. Si la valeur de la propriété est un objet et qu'il n'existe plus de références vers cet objet, l'objet détenu par cette propriété est éventuellement libéré automatiquement.

{{InteractiveExample("Démonstration JavaScript&nbsp;: l'opérateur delete")}}

```js interactive-example
const employee = {
  firstName: "Maria",
  lastName: "Sanchez",
};

console.log(employee.firstName);
// Résultat attendu : "Maria"

delete employee.firstName;

console.log(employee.firstName);
// Résultat attendu : undefined
```

## Syntaxe

```js-nolint
delete expression
```

### Paramètres

- `expression`
  - : Une expression avec une [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence#tableau) de 14 (opérateurs préfixes) ou plus, envoyée aux [restrictions ci-dessous](#description). En général, seuls les [accesseurs de propriété](/fr/docs/Web/JavaScript/Reference/Operators/Property_accessors) conduisent à des comportements significatifs.

### Valeur de retour

`true` pour tous les cas sauf lorsque la propriété est une propriété [propre](/fr/docs/Web/JavaScript/Reference/Global_Objects/Object/hasOwn) [n'est pas configurable](/fr/docs/Web/JavaScript/Reference/Global_Objects/Object/defineProperty#attributs_configurables), auquel cas `false` est retourné hors mode strict.

### Exceptions

- {{JSxRef("TypeError")}}
  - : Levée en [mode strict](/fr/docs/Web/JavaScript/Reference/Strict_mode) si la propriété est une propriété propre qui n'est pas configurable.
- {{JSxRef("ReferenceError")}}
  - : Levée si `object` est un [`super`](/fr/docs/Web/JavaScript/Reference/Operators/super).

## Description

L'opérateur `delete` a la même [précédence](/fr/docs/Web/JavaScript/Reference/Operators/Operator_precedence) que les autres opérateurs unaire comme {{JSxRef("typeof")}}. Par conséquent, il accepte toute expression formée par des opérateurs de plus haute précédence. Cependant, les formes suivantes entraînent des erreurs de syntaxe précoces en [mode strict](/fr/docs/Web/JavaScript/Reference/Strict_mode)&nbsp;:

```js-nolint example-bad
delete identifier;
delete object.#privateProperty;
```

Parce que les [classes](/fr/docs/Web/JavaScript/Reference/Classes) sont automatiquement en mode strict, et que les [éléments privés](/fr/docs/Web/JavaScript/Reference/Classes/Private_elements) ne peuvent être légalement référencés que dans les corps de classe, cela signifie que les éléments privés ne peuvent jamais être supprimés. Bien que `delete identifier` [puisse fonctionner](#supprimer_des_propriétés_globales) si `identifier` fait référence à une propriété configurable de l'objet global, vous devez éviter cette forme et la préfixer avec {{JSxRef("globalThis")}} à la place.

D'autres expressions sont acceptées, mais elles ne conduisent pas à des comportements significatifs&nbsp;:

```js example-bad
delete console.log(1);
// Journalise 1, retourne true, mais rien n'est supprimé
```

L'opérateur `delete` supprime une propriété donnée d'un objet. En cas de suppression réussie, il retourne `true`, sinon `false` est retourné. Contrairement à ce que suggère la croyance populaire (peut-être en raison d'autres langages de programmation comme [delete en C++ <sup>(angl.)</sup>](https://learn.microsoft.com/en-us/cpp/cpp/delete-operator-cpp?view=msvc-170)), l'opérateur `delete` n'a **rien** à voir avec la libération directe de la mémoire. La gestion de la mémoire se fait indirectement avec la rupture des références. Voir la page sur la [gestion de la mémoire](/fr/docs/Web/JavaScript/Guide/Memory_management) pour plus de détails.

Il est important de considérer les scénarios suivants&nbsp;:

- Si la propriété que vous essayez de supprimer n'existe pas, `delete` n'a aucun effet et retourne `true`.
- `delete` n'a d'effet que sur les propriétés propres. Si une propriété portant le même nom existe dans la chaîne de prototypes de l'objet, alors après la suppression, l'objet utilise la propriété de la chaîne de prototypes.
- Les propriétés non configurables ne peuvent pas être supprimées. Cela inclut les propriétés des objets intégrés comme {{JSxRef("Math")}}, {{JSxRef("Array")}}, {{JSxRef("Object")}} et les propriétés créées comme non configurables avec des méthodes comme {{JSxRef("Object.defineProperty()")}}.
- La suppression de variables, y compris les paramètres de fonction, ne fonctionne jamais. `delete variable` lève une {{JSxRef("SyntaxError")}} en mode strict, et n'a aucun effet en mode non strict.
  - Toute variable déclarée avec {{JSxRef("var")}} ne peut pas être supprimée de la portée globale ou de la portée d'une fonction, car bien qu'elle puisse être attachée à {{Glossary("Global_object", "l'objet global")}}, elle n'est pas configurable.
  - Toute variable déclarée avec {{JSxRef("let")}} ou {{JSxRef("const")}} ne peut pas être supprimée de la portée dans laquelle elle a été définie, car elle n'est pas attachée à un objet.

## Exemples

### Utiliser `delete`

> [!NOTE]
> L'exemple suivant utilise uniquement des fonctionnalités du mode non strict, comme la création implicite de variables globales et la suppression d'identifiants, ce qui est interdit en mode strict.

```js
// Crée la propriété empCount dans la portée globale.
// Comme nous utilisons var, elle est marquée comme non configurable.
var empCount = 43;

// Crée la propriété DetailsEmployee dans la portée globale.
// Comme elle a été définie sans "var", elle est marquée comme configurable.
DetailsEmployee = {
  name: "xyz",
  age: 5,
  designation: "Développeur",
};

// delete peut être utilisé pour supprimer des propriétés d'objets.
delete DetailsEmployee.name; // retourne true

// Même lorsque la propriété n'existe pas, delete retourne "true".
delete DetailsEmployee.salary; // retourne true

// DetailsEmployee est une propriété de la portée globale.
delete DetailsEmployee; // retourne true

// En revanche, empCount n'est pas configurable
// puisque var a été utilisé.
delete empCount; // retourne false

// delete n'affecte pas non plus les propriétés statiques intégrées
// qui ne sont pas configurables.
delete Math.PI; // retourne false

function f() {
  var z = 44;

  // delete n'affecte pas les noms de variables locales
  delete z; // retourne false
}
```

### `delete` et la chaîne de prototypes

Dans l'exemple suivant, nous supprimons une propriété propre à un objet alors qu'une propriété portant le même nom est disponible dans la chaîne de prototypes&nbsp;:

```js
function Toto() {
  this.truc = 10;
}

Toto.prototype.truc = 42;

const toto = new Toto();

// toto.truc est associé à la
// propriété propre.
console.log(toto.truc); // 10

// Supprime la propriété propre de
// l'objet toto.
delete toto.truc; // retourne true

// toto.truc est toujours disponible dans la
// chaîne de prototypes.
console.log(toto.truc); // 42

// Supprime la propriété sur le prototype.
delete Toto.prototype.truc; // retourne true

// La propriété « truc » ne peut plus être
// héritée de Toto puisqu'elle a été
// supprimée.
console.log(toto.truc); // undefined
```

### Supprimer des éléments de tableau

Lorsque vous supprimez un élément de tableau, la propriété `length` du tableau n'est pas affectée. Cela reste vrai même si vous supprimez le dernier élément du tableau.

Lorsque l'opérateur `delete` supprime un élément de tableau, cet élément n'est plus présent dans le tableau. Dans l'exemple suivant, `arbres[3]` est supprimé avec `delete`.

```js
const arbres = ["pin écossais", "laurier", "cèdre", "chêne", "érable"];
delete arbres[3];
console.log(3 in arbres); // false
```

Cela crée un [tableau creux](/fr/docs/Web/JavaScript/Guide/Indexed_collections#tableaux_creux) avec un emplacement vide. Si vous voulez qu'un élément de tableau existe mais ait une valeur `undefined`, utilisez la valeur `undefined` au lieu de l'opérateur `delete`. Dans l'exemple suivant, `arbres[3]` se voit attribuer la valeur `undefined`, mais l'élément du tableau existe toujours&nbsp;:

```js
const arbres = ["pin écossais", "laurier", "cèdre", "chêne", "érable"];
arbres[3] = undefined;
console.log(3 in arbres); // true
```

Si, au contraire, vous voulez supprimer un élément de tableau en modifiant le contenu du tableau, utilisez la méthode {{JSxRef("Array/splice", "splice()")}}. Dans l'exemple suivant, `arbres[3]` est supprimé complètement du tableau en utilisant {{JSxRef("Array/splice", "splice()")}}&nbsp;:

```js
const arbres = ["pin écossais", "laurier", "cèdre", "chêne", "érable"];
arbres.splice(3, 1);
console.log(arbres); // ["pin écossais", "laurier", "cèdre", "érable"]
```

### Supprimer des propriétés non configurable

Lorsqu'une propriété est marquée comme non configurable, `delete` n'a aucun effet et retourne `false`. En mode strict, cela lève une `TypeError`.

```js
const Employee = {};
Object.defineProperty(Employee, "nom", { configurable: false });

console.log(delete Employee.nom); // retourne false
```

{{JSxRef("var")}} crée des propriétés non configurables qui ne peuvent pas être supprimées avec l'opérateur `delete`&nbsp;:

```js
// Comme "autreNom" est ajouté en utilisant
// le mot-clé var, il est marqué comme non configurable
var autreNom = "XYZ";

// Nous pouvons accéder à cette propriété globale en utilisant :
Object.getOwnPropertyDescriptor(globalThis, "autreNom");
// {
//   value: "XYZ",
//   writable: true,
//   enumerable: true,
//   configurable: false
// }

delete globalThis.autreNom; // retourne false
```

En mode strict, cela lève une exception.

### Supprimer des propriétés globales

Si une propriété globale est configurable (par exemple, avec une affectation directe de propriété), elle peut être supprimée, et les références ultérieures à celle-ci en tant que variable globale produisent une {{JSxRef("ReferenceError")}}.

```js
globalThis.globalVar = 1;
console.log(globalVar); // 1
// Hors mode strict, vous pouvez également utiliser `delete globalVar`
delete globalThis.globalVar;
console.log(globalVar); // ReferenceError: globalVar is not defined
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- La méthode statique {{JSxRef("Reflect.deleteProperty()")}}
- La méthode {{JSxRef("Map.prototype.delete()")}}
