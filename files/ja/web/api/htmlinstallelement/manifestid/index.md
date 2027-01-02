---
title: "HTMLInstallElement: manifestId プロパティ"
short-title: manifestId
slug: Web/API/HTMLInstallElement/manifestId
l10n:
  sourceCommit: bc2f6d4665ee18bf7d2b6eba69b29a92f7245894
---

{{APIRef("HTML DOM")}}{{SeeCompatTable}}

**`manifestId`** は {{domxref("HTMLInstallElement")}} インターフェイスのプロパティで、インストールする[プログレッシブウェブアプリ (PWA)](/ja/docs/Glossary/Progressive_web_apps) の ID を取得および設定します。

`<install>` 要素の [`manifestId`](/ja/docs/Web/HTML/Reference/Elements/install#manifestid) 属性の値を反映します。

## 値

インストールする PWA の ID を表す文字列です。

要素に `manifestId` 属性が設定されている場合、このプロパティはウェブアプリマニフェストの URL を表す文字列です。プロパティの値は常に絶対 URL です。属性値が相対 URL として指定されている場合、現在の文書のベース URL を基準に解決されます。

この要素に `manifestId` 属性が設定されていない場合、この値は `null` です。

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

- {{domxref("HTMLInstallElement.manifest", "manifest")}} プロパティ
- {{htmlelement("install")}} 要素
  - [`manifestId`](/ja/docs/Web/HTML/Reference/Elements/install#manifestid) 属性
