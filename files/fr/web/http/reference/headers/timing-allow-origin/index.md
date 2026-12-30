---
title: En-tête Timing-Allow-Origin
short-title: Timing-Allow-Origin
slug: Web/HTTP/Reference/Headers/Timing-Allow-Origin
l10n:
  sourceCommit: e8712755654ac056f2fb02282177e13d7b9ce780
---

{{Glossary("response Header", "L'en-tête de réponse")}} HTTP **`Timing-Allow-Origin`** définit les origines qui sont autorisées à voir les valeurs des attributs récupérés avec les fonctionnalités de [l'API Resource Timing](/fr/docs/Web/API/Performance_API/Resource_timing) qui sont autrement restreintes pour les ressources inter-origine.
Sans cet en-tête, le navigateur signale ces valeurs comme étant nulles, une chaîne de caractères vide ou un tableau vide.
Pour la liste des propriétés affectées, voir [Restrictions inter-origine](/fr/docs/Web/API/PerformanceResourceTiming#cross-origin_restrictions) dans la référence {{DOMxRef("PerformanceResourceTiming")}}.

Le navigateur vérifie cet en-tête sur les réponses inter-origine&nbsp;: les ressources de même origine exposent les informations de temporisation complètes sans celui-ci.

Cet en-tête est indépendant de [CORS](/fr/docs/Web/HTTP/Guides/CORS).
Réussir la vérification CORS ne donne pas accès aux informations de temporisation détaillées.
Inversement, `Timing-Allow-Origin` n'expose pas les propriétés qui décrivent la réponse elle-même, telles que la taille de son corps, le type de contenu ou le code d'état.

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">Type d'en-tête</th>
      <td>{{Glossary("Response header", "En-tête de réponse")}}</td>
    </tr>
  </tbody>
</table>

## Syntaxe

```http
Timing-Allow-Origin: *
Timing-Allow-Origin: <origin>, …, <originN>
```

## Directives

- `*` (joker)
  - : Toute origine peut voir les ressources de temporisation.
- `<origin>`
  - : Définit une URI qui peut voir les ressources de temporisation. Vous pouvez définir plusieurs origines, séparées par des virgules.

## Exemples

### Utiliser `Timing-Allow-Origin`

Pour permettre à n'importe quelle ressource de voir les ressources de temporisation&nbsp;:

```http
Timing-Allow-Origin: *
```

Pour permettre à `https://developer.mozilla.org` de voir les ressources de temporisation, vous pouvez définir&nbsp;:

```http
Timing-Allow-Origin: https://developer.mozilla.org
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- L'interface {{DOMxRef("PerformanceResourceTiming")}}
- [L'API Resource Timing](/fr/docs/Web/API/Performance_API/Resource_timing)
- L'en-tête {{HTTPHeader("Server-Timing")}}
- L'en-tête {{HTTPHeader("Vary")}}
