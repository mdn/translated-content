---
title: "HTMLInstallElement: manifest プロパティ"
short-title: manifest
slug: Web/API/HTMLInstallElement/manifest
l10n:
  sourceCommit: bc2f6d4665ee18bf7d2b6eba69b29a92f7245894
---

{{APIRef("HTML DOM")}}{{SeeCompatTable}}

**`manifest`** は {{domxref("HTMLInstallElement")}} インターフェイスのプロパティで、インストールする[プログレッシブウェブアプリ (PWA)](/ja/docs/Glossary/Progressive_web_apps) を表す[ウェブアプリマニフェスト](/ja/docs/Web/Progressive_web_apps/Manifest)を指す URL を取得および設定します。

`<install>` 要素の [`manifest`](/ja/docs/Web/HTML/Reference/Elements/install#manifest) 属性の値を反映します。

## 値

ウェブアプリマニフェストの URL を表す文字列です。

要素に `manifest` 属性が設定されている場合、このプロパティはウェブアプリマニフェストの URL を表す文字列です。プロパティの値は常に絶対 URL です。属性値が相対 URL として指定されている場合、現在の文書のベース URL を基準に解決されます。

この要素に `manifest` 属性が設定されていない場合、この値は `null` です。

## 例

### 基本的な使い方

次の `<install>` 要素を考えます。

```html
<install manifest="manifest.json" manifestId="https://example.com/index.html">
  このアプリをインストール
</install>
```

次のように `manifest` と `manifestId` を記録できます（コメント内のログは、サイトのベース URL が `https://example.com` であることを前提としています）。

```js
const installElem = document.querySelector("install");
console.log(installElem.manifest);
// https://example.com/manifest.json
console.log(installElem.manifestId);
// https://example.com/index.html
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("HTMLInstallElement.manifestId", "manifestId")}} プロパティ
- {{htmlelement("install")}} 要素
  - [`manifest`](/ja/docs/Web/HTML/Reference/Elements/install#manifest) 属性
