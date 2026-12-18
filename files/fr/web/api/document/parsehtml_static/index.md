---
title: "Document : méthode statique parseHTML()"
short-title: parseHTML()
slug: Web/API/Document/parseHTML_static
l10n:
  sourceCommit: 41a472e5bad6c6d2698d6e85c1172909cb102fa1
---

{{APIRef("DOM")}}

La méthode statique **`parseHTML()`** de l'interface {{DOMxRef("Document")}} fournit une méthode sécurisée contre les XSS pour analyser et assainir une chaîne de caractères HTML afin de créer une nouvelle instance de {{DOMxRef("Document")}}.

## Syntaxe

```js-nolint
Document.parseHTML(input)
Document.parseHTML(input, options)
```

### Paramètres

- `input`
  - : Une chaîne de caractères définissant le HTML à analyser et à injecter dans la racine d'ombre.
- `options` {{Optional_Inline}}
  - : Un objet d'options avec les paramètres optionnels suivants&nbsp;:
    - `sanitizer`
      - : Un objet {{DOMxRef("Sanitizer")}} ou {{DOMxRef("SanitizerConfig")}} qui définit quels éléments de l'entrée sont autorisés ou supprimés, ou la chaîne de caractères `"default"` pour la [configuration par défaut de l'assainisseur](/fr/docs/Web/API/HTML_Sanitizer_API/Default_sanitizer_configuration).
        La méthode supprime tous les éléments et attributs non sécurisés pour les XSS, même s'ils sont autorisés par l'assainisseur.
        Si aucun objet n'est défini, la configuration par défaut du `Sanitizer` est utilisée.

        Notez que si vous utilisez la même configuration plusieurs fois, il est prévu qu'il soit plus efficace d'utiliser un `Sanitizer` et de le modifier lorsque vous en avez besoin.

### Valeur de retour

Un objet {{DOMxRef("Document")}}.

### Exceptions

- {{JSxRef("TypeError")}}
  - : Est levée si `options.sanitizer` reçoit&nbsp;:
    - {{DOMxRef("SanitizerConfig")}} qui n'est pas [valide](/fr/docs/Web/API/SanitizerConfig#configuration_valide).
      Par exemple, une configuration qui inclut à la fois les paramètres `"allowed"` et `"removed"`.
    - une chaîne de caractères qui n'a pas la valeur `"default"`.
    - une valeur qui n'est pas un {{DOMxRef("Sanitizer")}}, {{DOMxRef("SanitizerConfig")}}, ou une chaîne de caractères.

## Description

La méthode **`parseHTML()`** analyse et assainit une chaîne de caractères HTML afin de créer une nouvelle instance de {{DOMxRef("Document")}} sécurisée contre les XSS.
Le `Document` résultant a un [type de contenu](/fr/docs/Web/API/Document/contentType) de `"text/html"`, un [encodage de caractères](/fr/docs/Web/API/Document/characterSet) UTF-8 et une URL «&nbsp;about:blank&nbsp;».

Si aucun assainisseur n'est défini dans le paramètre `options.sanitizer`, `parseHTML()` utilise la [configuration par défaut de l'assainisseur](/fr/docs/Web/API/HTML_Sanitizer_API/Default_sanitizer_configuration).
Cette configuration est adaptée à la majorité des cas d'utilisation, car elle empêche les attaques XSS, ainsi que d'autres attaques comme l'usurpation de clics ou l'usurpation d'identité.

Un assainisseur personnalisé ou une configuration d'assainissement peut être défini pour choisir quels éléments, attributs et commentaires sont autorisés ou supprimés.
Notez que même si des options non sécurisées sont autorisées par l'assainisseur, elles sont néanmoins supprimées lors de l'utilisation de cette méthode (qui appelle implicitement {{DOMxRef("Sanitizer.removeUnsafe()")}}).

Le HTML d'entrée peut inclure des [racines d'ombre déclaratives](/fr/docs/Web/HTML/Reference/Elements/template#dom_dombre_déclaratif).
Si la chaîne de caractères HTML définit plus d'une [racine d'ombre déclarative](/fr/docs/Web/HTML/Reference/Elements/template#dom_dombre_déclaratif) dans un hôte d'ombre donné, seule la première {{DOMxRef("ShadowRoot")}} est créée — les déclarations suivantes sont analysées comme des éléments {{HTMLElement("template")}} à l'intérieur de cette racine d'ombre.

`parseHTML()` doit être utilisé plutôt que {{DOMxRef("Document.parseHTMLUnsafe_static", "Document.parseHTMLUnsafe()")}}, sauf s'il existe un besoin spécifique d'autoriser des éléments et attributs non sécurisés.
Si le HTML à analyser n'a pas besoin de contenir des entités HTML non sécurisées, vous devez utiliser `Document.parseHTML()`.

Notez que, comme cette méthode assainit toujours les chaînes de caractères d'entrée contenant des entités non sécurisées au regard des XSS, elle n'est pas sécurisée ni validée à l'aide de [l'API Trusted Types](/fr/docs/Web/API/Trusted_Types_API).

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- La méthode statique {{DOMxRef("Document.parseHTMLUnsafe_static", "Document.parseHTMLUnsafe()")}}
- Les méthodes {{DOMxRef("Element.setHTML()")}} et {{DOMxRef("Element.setHTMLUnsafe()")}}
- Les méthodes {{DOMxRef("ShadowRoot.setHTML()")}} et {{DOMxRef("ShadowRoot.setHTMLUnsafe()")}}
- La méthode {{DOMxRef("DOMParser.parseFromString()")}} pour analyser du HTML ou XML en un arbre DOM
- [L'API HTML Sanitizer](/fr/docs/Web/API/HTML_Sanitizer_API)
