---
title: 423 Locked
slug: Web/HTTP/Reference/Status/423
l10n:
  sourceCommit: fd83713d75ce357d3f75067180ab79f017bbc2f2
---

Le code de statut de [réponse d'erreur client](/fr/docs/Web/HTTP/Reference/Status#réponses_derreur_côté_client) HTTP **`423 Locked`** indique qu'une requête n'a pas réussi parce qu'une ressource sur laquelle elle agit est verrouillée.

Pour les requêtes {{Glossary("WebDAV")}}, le corps de la réponse XML doit inclure un code de précondition ou de postcondition qui explique l'erreur de verrouillage, tel que `lock-token-submitted`.
D'autres API web l'utilisent également pour indiquer qu'une ressource est verrouillée, et leur réponse peut contenir des informations supplémentaires sur l'état du verrouillage.

## Statut

```http
423 Locked
```

## Exemples

### Réponse WebDAV 423 Locked

```http
HTTP/1.1 423 Locked
Content-Type: application/xml; charset="utf-8"
Content-Length: xxxx

<?xml version="1.0" encoding="utf-8" ?>
<D:error xmlns:D="DAV:">
  <D:lock-token-submitted>
    <D:href>/workspace/web-dav/</D:href>
  </D:lock-token-submitted>
</D:error>
```

## Spécifications

{{Specifications}}

## Voir aussi

- [Les codes de statut de réponse HTTP](/fr/docs/Web/HTTP/Reference/Status)
