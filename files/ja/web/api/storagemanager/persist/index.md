---
title: "StorageManager: persist() メソッド"
short-title: persist()
slug: Web/API/StorageManager/persist
l10n:
  sourceCommit: 41a472e5bad6c6d2698d6e85c1172909cb102fa1
---

{{securecontext_header}}{{APIRef("Storage")}}

**`persist()`** は {{domxref("StorageManager")}} インターフェイスのメソッドで、永続的ストレージの使用権限を要求します。
権限が付与され、バケットモードが永続的である場合は `true` に、そうでない場合は `false` に解決する {{jsxref("Promise")}} を返します。
ブラウザー固有のルールに応じて、リクエストを受け入れる場合と受け入れない場合があります（詳しくは、[ストレージのクォータと削除基準](/ja/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria#ブラウザーに格納されるデータは維持されるか)を参照してください）。

> [!NOTE]
> このメソッドは[ウェブワーカー](/ja/docs/Web/API/Web_Workers_API)では利用できませんが、{{domxref("StorageManager")}} インターフェイス自体は利用できます。

## 構文

```js-nolint
persist()
```

### 引数

なし。

### 返値

{{jsxref('Boolean')}} に解決される {{jsxref("Promise")}}。

### 例外

- {{jsxref("TypeError")}}
  - : ローカルストレージのシェルフの取得に失敗した場合に発生します。例えば、現在のオリジンが不透明なオリジンである場合や、ユーザーがストレージを無効にしている場合などです。

## 例

```js
if (navigator.storage && navigator.storage.persist) {
  navigator.storage.persist().then((persistent) => {
    if (persistent) {
      console.log("明示的なユーザー操作以外では、ストレージは消去されません。");
    } else {
      console.log(
        "ストレージは UA によってストレージの圧力により消去されるかもしれません。",
      );
    }
  });
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
