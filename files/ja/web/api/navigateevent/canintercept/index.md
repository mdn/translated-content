---
title: "NavigateEvent: canIntercept プロパティ"
short-title: canIntercept
slug: Web/API/NavigateEvent/canIntercept
l10n:
  sourceCommit: 7e14795a6ef2bf5e760c315ce64800dd1cd98c29
---

{{APIRef("Navigation API")}}

**`canIntercept`** は {{domxref("NavigateEvent")}} インターフェイスの読み取り専用プロパティで、ナビゲーションに介入して URL を書き換えることができる場合は `true`、それ以外の場合は `false` を返します。

ナビゲーションに介入できるタイミングにはいくつかの規則があります。例えば、次のとおりです。

- オリジンをまたぐナビゲーションには介入できません。
- 新しい URL の `path`、`query`、`fragment` の部分だけが現在の URL と異なる場合、`http` または `https` の URL に介入できます。
- 新しい URL の `query` と `fragment` の部分だけが異なる場合、`file` の URL に介入できます。
- その他の URL 型では、`fragment` の部分だけが異なる場合にナビゲーションに介入できます。

[文書の URL をいつ書き換えることができるか](https://html.spec.whatwg.org/multipage/nav-history-apis.html#can-have-its-url-rewritten)<sup>(英語)</sup>については、仕様の例を示す表を含め、より詳しく説明されています。

## 値

論理値です。ナビゲーションに介入できる場合は `true`、そうでない場合は `false` です。

## 例

```js
navigation.addEventListener("navigate", (event) => {
  // オリジンをまたぐナビゲーションなど、一部のナビゲーションには
  // 介入できません。ブラウザーが通常通り処理できるようにします。
  if (!event.canIntercept) {
    return;
  }

  // フラグメントナビゲーションやダウンロードには介入しません。
  if (event.hashChange || event.downloadRequest !== null) {
    return;
  }

  event.intercept({
    handler() {
      if (event.formData) {
        processFormDataAndUpdateUI(event.formData, event.signal);
      } else {
        doSinglePageAppNav(event.destination, event.signal);
      }
    },
  });
});
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [Modern client-side routing: the Navigation API](https://developer.chrome.com/docs/web-platform/navigation-api/)<sup>(英語)</sup>
- [Navigation API explainer](https://github.com/WICG/navigation-api/blob/main/README.md)<sup>(英語)</sup>
