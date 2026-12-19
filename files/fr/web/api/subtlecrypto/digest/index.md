---
title: "SubtleCrypto : méthode digest()"
short-title: digest()
slug: Web/API/SubtleCrypto/digest
page-type: web-api-instance-method
browser-compat: api.SubtleCrypto.digest
---

{{APIRef("Web Crypto API")}}{{SecureContext_header}}{{AvailableInWorkers}}

La méthode **`digest()`** de l'interface {{domxref("SubtleCrypto")}} génère un _condensat_ des données fournies à l'aide de la {{glossary("hash function", "fonction de hachage")}} spécifiée.
Un condensat est une valeur courte de longueur fixe dérivée d'une entrée de longueur variable.
Les condensats cryptographiques doivent présenter une résistance aux collisions, c'est-à-dire qu'il doit être difficile de trouver deux entrées différentes produisant la même valeur de condensat.

La méthode prend en arguments un identifiant de l'algorithme de condensat à utiliser et les données à traiter.
Elle retourne une {{jsxref("Promise")}} qui est satisfaite avec le condensat.

Notez que cette API ne prend pas en charge le traitement des données en continu : vous devez lire l'intégralité des données en mémoire avant de les transmettre à la fonction de condensat.

## Syntaxe

```js-nolint
digest(algorithm, data)
```

### Paramètres

- `algorithm`
  - : Il peut s'agir d'une chaîne de caractères ou d'un objet doté d'une unique propriété `name` dont la valeur est une chaîne de caractères. Cette chaîne indique la fonction de hachage à utiliser. Les valeurs prises en charge sont :
    - `"SHA-1"` (à ne pas utiliser pour des applications cryptographiques)
    - `"SHA-256"`
    - `"SHA-384"`
    - `"SHA-512"`.
- `data`
  - : Un objet {{jsxref("ArrayBuffer")}}, {{jsxref("TypedArray")}} ou {{jsxref("DataView")}} contenant les données à traiter.

### Valeur de retour

Une {{jsxref("Promise")}} qui est satisfaite avec un {{jsxref("ArrayBuffer")}} contenant le condensat.

## Algorithmes pris en charge

Les algorithmes de condensat, également appelés {{glossary("Hash function", "fonctions de hachage")}}, transforment un bloc de données de taille arbitraire en une sortie de taille fixe, généralement bien plus courte que l'entrée.
Ils ont de nombreuses applications en cryptographie.

<table class="standard-table">
  <tbody>
    <tr>
      <th scope="col">Algorithme</th>
      <th scope="col">Longueur de sortie (bits)</th>
      <th scope="col">Taille de bloc (bits)</th>
      <th scope="col">Spécification</th>
    </tr>
    <tr>
      <th scope="row">SHA-1</th>
      <td>160</td>
      <td>512</td>
      <td>
        <a href="https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf"
          >FIPS 180-4</a
        >, section 6.1
      </td>
    </tr>
    <tr>
      <th scope="row">SHA-256</th>
      <td>256</td>
      <td>512</td>
      <td>
        <a href="https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf"
          >FIPS 180-4</a
        >, section 6.2
      </td>
    </tr>
    <tr>
      <th scope="row">SHA-384</th>
      <td>384</td>
      <td>1024</td>
      <td>
        <a href="https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf"
          >FIPS 180-4</a
        >, section 6.5
      </td>
    </tr>
    <tr>
      <th scope="row">SHA-512</th>
      <td>512</td>
      <td>1024</td>
      <td>
        <a href="https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf"
          >FIPS 180-4</a
        >, section 6.4
      </td>
    </tr>
  </tbody>
</table>

> [!WARNING]
> SHA-1 est désormais considéré comme vulnérable et ne doit pas être utilisé pour des applications cryptographiques.

> [!NOTE]
> Si vous cherchez à créer un code d'authentification de message à clé ([HMAC](/fr/docs/Glossary/HMAC)), vous devez utiliser {{domxref("SubtleCrypto.sign()", "SubtleCrypto.sign()")}}.

## Exemples

Pour découvrir d'autres exemples d'utilisation de l'API `digest()`, consultez [Utiliser SubtleCrypto à des fins non cryptographiques](/fr/docs/Web/API/Web_Crypto_API/Non-cryptographic_uses_of_subtle_crypto).

### Exemple simple

Cet exemple encode un message, calcule son condensat SHA-256, puis affiche la longueur du condensat :

```js
const text =
  "An obscure body in the S-K System, your majesty. The inhabitants refer to it as the planet Earth.";

async function digestMessage(message) {
  const encoder = new TextEncoder();
  const data = encoder.encode(message);
  const hash = await window.crypto.subtle.digest("SHA-256", data);
  return hash;
}

digestMessage(text).then((digestBuffer) =>
  console.log(digestBuffer.byteLength),
);
```

### Convertir un condensat en chaîne hexadécimale

Le condensat est retourné sous forme d'`ArrayBuffer`, mais on le représente souvent sous forme de chaîne hexadécimale pour le comparer ou l'afficher.
Cet exemple calcule un condensat, puis convertit l'`ArrayBuffer` en chaîne hexadécimale :

```js
const text =
  "An obscure body in the S-K System, your majesty. The inhabitants refer to it as the planet Earth.";

async function digestMessage(message) {
  const msgUint8 = new TextEncoder().encode(message); // encoder en Uint8Array (UTF-8)
  const hashBuffer = await window.crypto.subtle.digest("SHA-256", msgUint8); // calculer le condensat du message
  const hashHex = new Uint8Array(hashBuffer).toHex(); // convertir l’ArrayBuffer en chaîne hexadécimale
  return hashHex;
}

digestMessage(text).then((digestHex) => console.log(digestHex));
```

L'exemple ci-dessus utilise {{jsxref("Uint8Array.toHex()")}}, disponible depuis 2025.
Pour prendre en charge les navigateurs plus anciens, vous pouvez utiliser l'alternative suivante :

```js
const text =
  "An obscure body in the S-K System, your majesty. The inhabitants refer to it as the planet Earth.";

async function digestMessage(message) {
  const msgUint8 = new TextEncoder().encode(message); // encoder en Uint8Array (UTF-8)
  const hashBuffer = await window.crypto.subtle.digest("SHA-256", msgUint8); // calculer le condensat du message
  if (Uint8Array.prototype.toHex) {
    // Utiliser toHex si cette méthode est prise en charge.
    return new Uint8Array(hashBuffer).toHex(); // convertir l’ArrayBuffer en chaîne hexadécimale
  }
  // Si toHex() n’est pas prise en charge, utiliser une autre implémentation.
  const hashArray = Array.from(new Uint8Array(hashBuffer)); // convertir le buffer en tableau d’octets
  const hashHex = hashArray
    .map((b) => b.toString(16).padStart(2, "0"))
    .join(""); // convertir les octets en chaîne hexadécimale
  return hashHex;
}

digestMessage(text).then((digestHex) => console.log(digestHex));
```

## Spécifications

{{Specifications}}

## Compatibilité des navigateurs

{{Compat}}

## Voir aussi

- [Utiliser SubtleCrypto à des fins non cryptographiques](/fr/docs/Web/API/Web_Crypto_API/Non-cryptographic_uses_of_subtle_crypto)
- [Spécification Chromium sur les origines sécurisées](https://www.chromium.org/Home/chromium-security/prefer-secure-origins-for-powerful-new-features/)
- [FIPS 180-4](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf) définit la famille des algorithmes de condensat SHA.
- {{jsxref("Uint8Array.toHex()")}}
