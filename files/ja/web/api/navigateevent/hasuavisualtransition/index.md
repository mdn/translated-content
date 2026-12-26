---
title: "NavigateEvent: hasUAVisualTransition プロパティ"
short-title: hasUAVisualTransition
slug: Web/API/NavigateEvent/hasUAVisualTransition
l10n:
  sourceCommit: b2c48c8b7c097aeab4bc15a388c913f466f40e25
---

{{APIRef("Navigation API")}}

**`hasUAVisualTransition`** は {{domxref("NavigateEvent")}} インターフェイスの読み取り専用プロパティで、このイベントを配信する前にユーザーエージェントがこのナビゲーションに対して視覚的な遷移を実行した場合は `true`、それ以外の場合は `false` を返します。

ユーザーエージェントは、サイトナビゲーションの実行時に組み込みの視覚的な遷移を提供する場合があります。サイト作成者も視覚的な遷移を追加した場合、ユーザーエージェントと作成者による遷移が競合し、訪問者を混乱させる可能性があります。このプロパティを使用すると、UA による遷移が提供されたかどうかを検出できるため、作成者による遷移を省略してユーザー体験を向上できます。

## 値

論理値です。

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
    async handler() {
      // 新しいコンテンツを取得
      const newContent = await fetchNewContent(event.destination.url, {
        signal: event.signal,
      });

      // UA がビュー遷移に対応していない、または UA がすでに
      // 独自の視覚的な遷移（スワイプバックなど）を提供している。
      // いずれの場合も、DOM を直接更新
      if (!document.startViewTransition || event.hasUAVisualTransition) {
        doSinglePageAppNav(newContent);
        return;
      }

      // ビュー遷移を使用してコンテンツを更新
      document.startViewTransition(() => {
        doSinglePageAppNav(newContent);
      });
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
- [単一ページアプリケーション向けの同一文書ビュー遷移](https://developer.chrome.com/docs/web-platform/view-transitions/same-document)<sup>(英語)</sup>
