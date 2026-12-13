---
title: "SyntaxError: await/yield expression can't be used in parameter"
slug: Web/JavaScript/Reference/Errors/await_yield_in_parameter
l10n:
  sourceCommit: fad67be4431d8e6c2a89ac880735233aa76c41d4
---

L'exception JavaScript «&nbsp;await expression can't be used in parameter&nbsp;» ou «&nbsp;yield expression can't be used in parameter&nbsp;» se produit lorsque l'expression de [paramètre par défaut](/fr/docs/Web/JavaScript/Reference/Functions/Default_parameters) contient le mot-clé {{JSxRef("await")}} ou {{JSxRef("yield")}} et a pour effet de suspendre l'évaluation du paramètre par défaut.

## Message

```plain
SyntaxError: Illegal await-expression in formal parameters of async function (basé sur le moteur V8)
SyntaxError: await expression can't be used in parameter (Firefox)
SyntaxError: Cannot use 'await' within a parameter default expression. (Safari)

SyntaxError: Yield expression not allowed in formal parameter (basé sur le moteur V8)
SyntaxError: yield expression can't be used in parameter (Firefox)
SyntaxError: Unexpected keyword 'yield'. Cannot use yield expression within parameters. (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

L'expression par défaut doit pouvoir être évaluée _synchroniquement_. Si elle contient une expression `await` ou `yield`, elle suspend l'évaluation de l'expression par défaut, ce qui n'est pas autorisé.

> [!NOTE]
> Cette erreur n'est générée que lorsque `await` ou `yield` sont des opérateurs valides dans le contexte de cette fonction. Sinon, `await` ou `yield` sont analysés comme un identifiant, et ne provoquent soit pas d'erreur, soit une erreur du type «&nbsp;identifiant réservé&nbsp;», ou «&nbsp;jeton inattendu&nbsp;» si une expression suit.

## Exemples

### Cas invalides

```js example-bad
function *gen(a = yield 1) {}

async function f(a = await Promise.resolve(1)) {}
```

### Cas valides

Vous pouvez utiliser [l'affectation par coalescence nulle](/fr/docs/Web/JavaScript/Reference/Operators/Nullish_coalescing_assignment) pour fournir une valeur par défaut à la place. Si vous souhaitez traiter `null` et `undefined` différemment, vous devez utiliser une condition.

```js example-good
function* gen(a) {
  a ??= yield 1;
}

async function f(a) {
  a ??= await Promise.resolve(1);
}
```

Vous êtes également autorisé à utiliser `await` ou `yield` si l'expression est contenue dans une expression de fonction d'initialisation et ne suspend pas l'évaluation de l'expression par défaut.

```js example-good
async function f(a = (async () => await Promise.resolve(1))()) {}
```

## Voir aussi

- [Paramètres par défaut](/fr/docs/Web/JavaScript/Reference/Functions/Default_parameters)
- L'opérateur {{JSxRef("await")}}
- L'opérateur {{JSxRef("yield")}}
