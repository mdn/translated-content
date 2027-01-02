---
title: Compression par dictionnaire pour le transport
slug: Glossary/Compression_dictionary_transport
l10n:
  sourceCommit: be35405059b9fb289689a9c168e0833fb76faa29
---

Le **compression par dictionnaire pour le transport** (<i lang="en">Compression Dictionary Transport</i> en anglais) est une méthode qui consiste à utiliser un dictionnaire de compression partagé, plutôt que le dictionnaire statique standard de la {{Glossary("Brotli compression", "compression Brotli")}} ou de la {{Glossary("Zstandard compression", "compression Zstandard")}}, afin de réduire considérablement la taille des réponses HTTP à transporter.

Par exemple, lors du téléchargement de `app.v2.js`, si le client possède déjà `app.v1.js`, il peut référencer le texte de ce fichier en l'utilisant comme dictionnaire et ainsi ne télécharger que le delta et une petite quantité de références au fichier `v1`.

Voir le [guide Compression Dictionary Transport](/fr/docs/Web/HTTP/Guides/Compression_dictionary_transport) pour plus d'informations.

## Voir aussi

- [Guide de compression par dictionnaire pour le transport](/fr/docs/Web/HTTP/Guides/Compression_dictionary_transport)
- Termes associés du glossaire&nbsp;:
  - {{Glossary("Brotli compression", "compression Brotli")}}
  - {{Glossary("Zstandard compression", "compression Zstandard")}}
- [`<link rel="compression-dictionary">`](/fr/docs/Web/HTML/Reference/Attributes/rel/compression-dictionary)
- {{HTTPHeader("Accept-encoding")}}
- {{HTTPHeader("Content-encoding")}}
- {{HTTPHeader("Available-Dictionary")}}
- {{HTTPHeader("Dictionary-ID")}}
- {{HTTPHeader("Use-As-Dictionary")}}
- [RFC 9842&nbsp;: Compression Dictionary Transport <sup>(angl.)</sup>](https://httpwg.org/specs/rfc9842.html)
