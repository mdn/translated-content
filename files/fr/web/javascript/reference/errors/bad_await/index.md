---
title: "SyntaxError: await is only valid in async functions, async generators and modules"
slug: Web/JavaScript/Reference/Errors/Bad_await
l10n:
  sourceCommit: 696a0436bb4dd20eb4d30ac3f1d4fc5140d1eee9
---

L'exception JavaScript «&nbsp;await is only valid in async functions, async generators and modules&nbsp;» se produit lorsqu'une expression {{JSxRef("await")}} est utilisée en dehors des [fonctions asynchrones](/fr/docs/Web/JavaScript/Reference/Statements/async_function) ou des [modules](/fr/docs/Web/JavaScript/Guide/Modules) ou d'autres contextes asynchrones.

## Message

```plain
SyntaxError: await is only valid in async functions and the top level bodies of modules (basé sur le moteur V8)
SyntaxError: await is only valid in async functions, async generators and modules (Firefox)
SyntaxError: Unexpected identifier (Safari)
```

## Type d'erreur

{{JSxRef("SyntaxError")}}.

## Quel est le problème ?

L'exécution de JavaScript n'est jamais bloquante&nbsp;: un `await` ne peut jamais bloquer l'exécution du programme. Il suspend plutôt l'exécution de la tâche asynchrone environnante, tout en permettant à d'autres tâches de continuer à s'exécuter. Par conséquent, `await` ne peut pas être utilisé dans des tâches synchrones, telles que les fonctions, les fonctions génératrices ou le niveau supérieur des scripts. Il n'est pas toujours évident de savoir si le fichier actuel est un script ou un module — voir le [guide sur les modules](/fr/docs/Web/JavaScript/Guide/Modules#await_au_plus_haut_niveau) pour plus d'informations.

## Exemples

### `await` au plus haut niveau

Vous ne pouvez pas utiliser `await` au niveau supérieur d'un script&nbsp;:

```html example-bad
<script>
  await fetch("https://example.com");
  // SyntaxError: await is only valid in async functions, async generators and modules
</script>
```

À la place, faites en sorte que le script soit un module&nbsp;:

```html example-good
<script type="module">
  await fetch("https://example.com");
</script>
```

### Fonctions de rappel asynchrones

Vous ne pouvez pas utiliser `await` dans une fonction de rappel synchrone&nbsp;:

```js-nolint example-bad
urls.forEach((url) => {
  await fetch(url);
  // SyntaxError: await is only valid in async functions, async generators and modules
});
```

À la place, faites en sorte que la fonction de rappel soit asynchrone. Voir plus d'explications dans le [guide sur l'utilisation des promesses](/fr/docs/Web/JavaScript/Guide/Using_promises#composition).

```js example-good
Promise.all(
  urls.map(async (url) => {
    await fetch(url);
  }),
);
```

## Voir aussi

- L'opérateur {{JSxRef("await")}}
