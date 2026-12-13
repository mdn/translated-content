---
title: JSON type representation （JSON 型表現）
slug: Glossary/JSON_type_representation
l10n:
  sourceCommit: 2547f622337d6cbf8c3794776b17ed377d6aad57
---

{{glossary("JSON")}} は、オブジェクト、配列、数値、文字列、論理値、null をシリアル化するための便利で広く使われている形式です。[JSON は JavaScript で許されるすべてのデータ型をサポートしているわけではない](/ja/docs/Web/JavaScript/Reference/Global_Objects/JSON#javascript_と_json_の違い)ため、これらの互換性のない型を使う JavaScript オブジェクトは、直接 JSON にシリアル化できません。

JSON と互換性のないオブジェクトの _JSON 型表現_ は、情報を JSON にシリアル化できるようにプロパティがエンコードされた、同等の JavaScript オブジェクトです。これは通常、互換性のあるデータ型については元のオブジェクトと同じプロパティを持ち、互換性のないプロパティは互換性のある型に変換/シリアル化されます。たとえば、元のオブジェクトのバッファープロパティは、JSON 型表現では文字列に {{Glossary("base64", "base64url")}} エンコードされることがあります。

[`JSON.stringify()`](/ja/docs/Web/JavaScript/Reference/Global_Objects/JSON/stringify) メソッドで自動的に JSON にシリアル化できないオブジェクトは、`toJSON()` というインスタンスメソッドを定義でき、これは元のオブジェクトの _JSON 型表現_ を返します。[`JSON.stringify()`](/ja/docs/Web/JavaScript/Reference/Global_Objects/JSON/stringify) はその後、元のオブジェクトの代わりに `toJSON()` を使ってシリアル化するオブジェクトを取得します。[`PublicKeyCredential.toJSON()`](/ja/docs/Web/API/PublicKeyCredential/toJSON) と [`Performance.toJSON()`](/ja/docs/Web/API/Performance/toJSON) がこのアプローチの例です。

この方法でシリアル化された JSON 文字列は、[`JSON.parse()`](/ja/docs/Web/JavaScript/Reference/Global_Objects/JSON/parse) を使って _JSON 型表現_ オブジェクトにデシリアル化して戻すことができます。{{domxref("PublicKeyCredential.parseCreationOptionsFromJSON_static", "PublicKeyCredential.parseCreationOptionsFromJSON()")}} のような変換メソッドを用意して、_JSON 型表現_ を元のオブジェクトに戻すのが一般的です。
