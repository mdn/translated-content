---
title: "Navigator: oscpu プロパティ"
short-title: oscpu
slug: Web/API/Navigator/oscpu
l10n:
  sourceCommit: ae380dd2b211ab497e064d4074ff81e71cb91a00
---

{{ ApiRef("HTML DOM") }}

**`oscpu`** は {{domxref("Navigator")}} インターフェイスの読み取り専用プロパティで、現在のオペレーティングシステムを識別する文字列を返します。

## 値

文字列で、ブラウザーが実行されているオペレーティングシステムを識別する文字列を提供します。

| オペレーティングシステム      | `oscpuInfo` の文字列形式                             |
| ----------------------------- | ---------------------------------------------------- |
| OS/2                          | `OS/2 Warp x (either 3, 4 or 4.5)`                   |
| Windows CE                    | `WindowsCE x.y`                                      |
| Windows 64-bit (64-bit build) | `Windows NT x.y; Win64; x64`                         |
| Windows 64-bit (32-bit build) | `Windows NT x.y; WOW64`                              |
| Windows 32-bit                | `Windows NT x.y`                                     |
| Mac OS X (PPC build)          | `PowerPC Mac OS X version x.y`                       |
| Mac OS X (i386/x64 build)     | `Intel Mac OS X` または `macOS version x.y`          |
| Linux 64 ビット (32 ビット版) | `uname -s` の出力結果に `i686 on x86_64`を加えたもの |
| Linux                         | `uname -sm` の出力結果                               |

表中の `x.y` はオペレーティングシステムのバージョンを参照

## 使用上の注意

コードが特権を持つ (chrome または少なくとも UniversalBrowserRead 権限を持つ) 場合を除き、実際のプラットフォームではなく、`general.oscpu.override` 設定項目の値を取得することがあります。

## 例

```js
function osInfo() {
  alert(navigator.oscpu);
}

osInfo(); // 例えば "Windows NT 6.0" を警告表示
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
