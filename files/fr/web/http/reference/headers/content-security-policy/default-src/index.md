---
title: "Content-Security-Policy : directive default-src"
short-title: default-src
slug: Web/HTTP/Reference/Headers/Content-Security-Policy/default-src
l10n:
  sourceCommit: 5a50d7535f75ed08d808fd8e4060d0b1cd9eff2b
---

La directive HTTP {{HTTPHeader("Content-Security-Policy")}} (CSP) **`default-src`** sert de valeur par défaut pour les autres {{Glossary("fetch directive", "directives de récupération")}} CSP. Pour chacune des directives suivantes, l'agent utilisateur consulte la directive `default-src` et utilise sa valeur pour la directive demandée si celle-ci est absente&nbsp;:

- {{CSP("child-src")}}
- {{CSP("connect-src")}}
- {{CSP("font-src")}}
- {{CSP("frame-src")}}
- {{CSP("img-src")}}
- {{CSP("manifest-src")}}
- {{CSP("media-src")}}
- {{CSP("object-src")}}
- {{CSP("prefetch-src")}}
- {{CSP("script-src")}}
- {{CSP("script-src-elem")}}
- {{CSP("script-src-attr")}}
- {{CSP("style-src")}}
- {{CSP("style-src-elem")}}
- {{CSP("style-src-attr")}}
- {{CSP("worker-src")}}

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">Version de CSP</th>
      <td>1</td>
    </tr>
    <tr>
      <th scope="row">Type de directive</th>
      <td>{{Glossary("Fetch directive", "Directive de récupération")}}</td>
    </tr>
  </tbody>
</table>

## Syntaxe

```http
Content-Security-Policy: default-src 'none';
Content-Security-Policy: default-src <source-expression-list>;
```

Cette directive peut avoir l'une des valeurs suivantes&nbsp;:

- `'none'`
  - : Aucune ressource de ce type ne peut être chargée. Les guillemets simples sont obligatoires.
- `<source-expression-list>`
  - : Une liste _d'expressions de source_ séparées par des espaces. Les ressources de ce type peuvent être chargées si elles correspondent à l'une des expressions de source données. Pour cette directive, toutes les valeurs d'expression de source listées dans [Syntaxe des directives de récupération](/fr/docs/Web/HTTP/Reference/Headers/Content-Security-Policy#syntaxe_des_directives_de_récupération) sont applicables.

## Exemples

### Absence d'héritage avec `default-src`

S'il y a d'autres directives définies, `default-src` ne les affecte pas. Soit l'en-tête suivant&nbsp;:

```http
Content-Security-Policy: default-src 'self'; script-src https://example.com
```

Est identique à&nbsp;:

```http
Content-Security-Policy: connect-src 'self';
                         font-src 'self';
                         frame-src 'self';
                         img-src 'self';
                         manifest-src 'self';
                         media-src 'self';
                         object-src 'self';
                         script-src https://example.com;
                         style-src 'self';
                         worker-src 'self'
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- L'en-tête {{HTTPHeader("Content-Security-Policy")}}
- Directives CSP (<https://www.w3.org/TR/CSP/#csp-directives>)&nbsp;:
  - {{Glossary("Fetch directive")}}
  - {{Glossary("Document directive")}}
  - {{Glossary("Navigation directive")}}
  - {{Glossary("Reporting directive")}}
  - {{CSP("upgrade-insecure-requests")}}
  - {{CSP("block-all-mixed-content")}}
