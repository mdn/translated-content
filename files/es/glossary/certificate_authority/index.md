---
title: Autoridad de certificación
slug: Glossary/Certificate_authority
l10n:
  sourceCommit: 2547f622337d6cbf8c3794776b17ed377d6aad57
---

Una **autoridad de certificación** (CA, por sus siglas en inglés) es una organización que {{Glossary("Signature/Security", "firma")}} {{Glossary("Digital certificate", "certificados digitales")}} y sus {{Glossary("Key", "claves públicas")}} asociadas, afirmando así que la información y las claves que contienen son correctas.

En el caso del certificado digital de un sitio web, esta información incluye, como mínimo, el nombre de la organización que solicitó el certificado digital (por ejemplo, Mozilla Corporation), el sitio al que corresponde (por ejemplo, mozilla.org) y la autoridad de certificación.

Las autoridades de certificación son la parte de la [infraestructura de clave pública](https://en.wikipedia.org/wiki/Public_key_infrastructure) de Internet que permite a los navegadores verificar la identidad de los sitios web y conectarse de forma segura mediante TLS (y por lo tanto HTTPS).

> [!NOTE]
> Los navegadores web incluyen una lista de "certificados raíz". El navegador puede usarlos para comprobar, de forma fiable, que el certificado del sitio web lo firmó una autoridad de certificación que "se encadena" hasta el certificado raíz (es decir, que contaba con la confianza del propietario del certificado raíz o de una CA intermedia). ¡En última instancia, este proceso depende de que cada CA haga las comprobaciones de identidad adecuadas antes de firmar un certificado!

## Véase también

- [Autoridad de certificación](https://en.wikipedia.org/wiki/Certificate_authority) en Wikipedia
- [Infraestructura de clave pública](https://en.wikipedia.org/wiki/Public_key_infrastructure) en Wikipedia
- [Lista de certificados de CA incluidos en Mozilla](https://wiki.mozilla.org/CA/Included_Certificates)
