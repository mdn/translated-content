---
title: "Navigator: doNotTrack プロパティ"
short-title: doNotTrack
slug: Web/API/Navigator/doNotTrack
l10n:
  sourceCommit: ae380dd2b211ab497e064d4074ff81e71cb91a00
---

{{ApiRef("HTML DOM")}}{{non-standard_header}}

**`doNotTrack`** は {{domxref("Navigator")}} インターフェイスの読み取り専用プロパティで、ユーザーの Do Not Track 設定を返します。これは、ユーザーがウェブサイトと広告主に対して追跡しないよう要求しているかどうかを示します。

プロパティの値は HTTP の {{httpheader("DNT")}} ヘッダーの値、つまり、`"1"`、`"0"`、または `null` のいずれかを返します。

DNT (Do Not Track) 仕様全体は廃止されています。この仕組みは、ユーザー、ウェブサイト、ブラウザーの間で協力することを前提としており、設計上の欠陥がありました。ユーザーはウェブサイトに追跡しないように伝えますが、ウェブサイトはその指示に従うことになります。しかし、このポリシーを厳密に強制する方法はないため、広告ウェブサイトは DNT ヘッダーを無視してユーザーを追跡していました。そのため、この機能にはもはや有用性がありません。さらに、ヘッダーに多くのユーザーの[フィンガープリント](/ja/docs/Glossary/Fingerprinting)が残るため、ユーザーをさらに追跡するために利用されるという害もあります。

ブラウザーは、[グローバルプライバシーコントロール](/ja/docs/Web/API/Navigator/globalPrivacyControl)、サードパーティ Cookie の制限など、より強制可能なプライバシー機能を模索しています。

## 値

文字列または `null` です。

## 例

```js
console.log(navigator.doNotTrack);
// DNT が有効な場合は "1"、追跡をオプトインした場合は "0"、それ以外は null
```

## 仕様書

[Tracking Preference Expression (DNT)](https://w3c.github.io/dnt/drafts/tracking-dnt.html#dom-navigator-donottrack) の廃止された仕様の一部です。

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{httpheader("DNT")}} HTTP ヘッダー
