---
title: Suite de cifrado
slug: Glossary/Cipher_suite
l10n:
  sourceCommit: 2547f622337d6cbf8c3794776b17ed377d6aad57
---

Una **suite de cifrado** es una combinación de un algoritmo de intercambio de claves, un método de autenticación, un {{Glossary("cipher", "algoritmo de cifrado")}} masivo y un código de autenticación de mensaje.

En un sistema criptográfico como {{Glossary("TLS")}}, el cliente y el servidor deben acordar una suite de cifrado antes de poder empezar a comunicarse de forma segura. Una suite de cifrado típica tiene un aspecto similar a ECDHE_RSA_WITH_AES_128_GCM_SHA256 o ECDHE-RSA-AES128-GCM-SHA256, e indica:

- ECDHE (Diffie–Hellman efímero de curva elíptica) para el intercambio de claves
- RSA para la autenticación
- AES-128 como algoritmo de cifrado, con el modo de contador de Galois (GCM) como modo de operación del cifrado por bloques
- SHA-256 como código de autenticación de mensaje basado en hash (HMAC)

## Véase también

- [Suites de cifrado para TLS recomendadas por Mozilla](https://wiki.mozilla.org/Security/Server_Side_TLS)
