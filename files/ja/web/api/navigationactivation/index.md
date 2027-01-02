---
title: NavigationActivation
slug: Web/API/NavigationActivation
l10n:
  sourceCommit: 7e14795a6ef2bf5e760c315ce64800dd1cd98c29
---

{{APIRef("Navigation API")}}

**`NavigationActivation`** は[ナビゲーション API](/ja/docs/Web/API/Navigation_API) のインターフェイスで、直近の文書間ナビゲーションを表します。ナビゲーションの種類と、移動元および移動先の文書の履歴項目が含まれます。

このオブジェクトには、{{domxref("PageSwapEvent.activation")}} プロパティおよび {{domxref("Navigation.activation")}} プロパティを介してアクセスします。それぞれの場合において、`NavigationActivation` は異なるナビゲーションを表すことに注意してください。

- `Navigation.activation` は現在のページへのナビゲーションに関する情報を表します。
- `PageSwapEvent.activation` は次のページへのナビゲーションに関する情報を表します。

## インスタンスプロパティ

- {{domxref("NavigationActivation.entry", "entry")}} {{ReadOnlyInline}}
  - : ナビゲーションにおける移動先 ("to") 文書の履歴項目を表す {{domxref("NavigationHistoryEntry")}} オブジェクトを含みます。移動先の文書がアクティブ化された時点の {{domxref("Navigation.currentEntry")}} プロパティと等価です。
- {{domxref("NavigationActivation.from", "from")}} {{ReadOnlyInline}}
  - : ナビゲーションにおける移動元 ("from") 文書の履歴項目を表す {{domxref("NavigationHistoryEntry")}} オブジェクトを含みます。
- {{domxref("NavigationActivation.navigationType", "navigationType")}} {{ReadOnlyInline}}
  - : ナビゲーションの種類を示す文字列を含みます。

## 例

```js
window.addEventListener("pagereveal", async (e) => {
  // 「移動元」の履歴項目が存在しない場合は終了
  if (!navigation.activation.from) return;

  // 有効なビュー遷移が存在する場合のみ実行
  if (e.viewTransition) {
    const fromUrl = new URL(navigation.activation.from.url);
    const currentUrl = new URL(navigation.activation.entry.url);

    // プロフィールページからホームページへ移動
    // ~> 関連するリスト項目に VT 名を設定
    if (isProfilePage(fromUrl) && isHomePage(currentUrl)) {
      const profile = extractProfileNameFromUrl(fromUrl);

      // アニメーションする要素に view-transition-name の値を設定
      document.querySelector(`#${profile} span`).style.viewTransitionName =
        "name";
      document.querySelector(`#${profile} img`).style.viewTransitionName =
        "avatar";

      // スナップショット取得後に名前を削除
      // 次のナビゲーションに備える
      await e.viewTransition.ready;
      document.querySelector(`#${profile} span`).style.viewTransitionName =
        "none";
      document.querySelector(`#${profile} img`).style.viewTransitionName =
        "none";
    }

    // プロフィールページへ移動
    // ~> メインの見出しと画像に VT 名を設定
    if (isProfilePage(currentUrl)) {
      // アニメーションする要素に view-transition-name の値を設定
      document.querySelector(`#detail main h1`).style.viewTransitionName =
        "name";
      document.querySelector(`#detail main img`).style.viewTransitionName =
        "avatar";

      // スナップショット取得後に名前を削除
      // 次のナビゲーションに備える
      await e.viewTransition.ready;
      document.querySelector(`#detail main h1`).style.viewTransitionName =
        "none";
      document.querySelector(`#detail main img`).style.viewTransitionName =
        "none";
    }
  }
});
```

> [!NOTE]
> このコードの元になったライブデモについては、[Chrome DevRel チームメンバーの一覧](https://view-transitions.chrome.dev/profiles/mpa/)<sup>(英語)</sup>を参照してください。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [ナビゲーション API](/ja/docs/Web/API/Navigation_API)
- [ビュー遷移 API](/ja/docs/Web/API/View_Transition_API)
