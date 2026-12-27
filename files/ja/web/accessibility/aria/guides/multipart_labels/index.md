---
title: "複数の部分に分かれたラベル: 埋め込みフィールドを伴うラベルに ARIA を使用"
short-title: 埋め込みフィールドを伴うラベルに ARIA を使用
slug: Web/Accessibility/ARIA/Guides/Multipart_labels
l10n:
  sourceCommit: 7d55f113b5a05afe6ada6bb9b76bd3b0458f077d
---

## 問題

フォームでユーザーに質問をしているが、答えが質問文の中に含まれている場合があります。ブラウザーの設定でよくある例は、「履歴を x 日後に削除」という設定です。「履歴を」はテキストボックスの左側にあり、x は 21 などの数値で、「日後に削除」がテキストボックスの後ろに続き、理解しやすい文になります。

スクリーンリーダーを使用している場合、Firefox でこの設定項目に移動すると、「履歴を 21 日後に削除」と読み上げられ、続けてテキストボックス内にあり、数値 21 が入力されていることが読み上げられるでしょう。便利です。単位を確認するために移動する必要はありません。「日」は簡単に「か月」や「年」に変更できるため、多くの通常のダイアログでは、画面レビューコマンドで移動しない限り、この単位を確認する方法がありません。

解決策は、`aria-labelledby` という ARIA 属性です。その引数は、単一のアクセシブル名に連結したい HTML 要素の ID で構成された文字列です。

`aria-labelledby` と `aria-describedby` はどちらも、ラベルを付ける対象のフォーム要素、例えば `<input>` に指定します。どちらの場合も、label とコントロールの関連付けが存在していても、`aria-labelledby` が優先します。HTML ページで `aria-labelledby` を提供する場合は、まだ ARIA に対応していない古いブラウザーにも対応できるよう、label の構造も併せて提供してください。Firefox 3 では、新しい属性により視覚障碍ユーザーが自動的にアクセシビリティを改善できるようになりますが、古いブラウザーのユーザーはこの方法ではアクセシビリティを得られません。

## 例

{{ EmbedLiveSample("Example") }}

```css hidden
body {
  margin: 1rem;
}
```

```html
<input
  aria-labelledby="labelShutdown shutdownTime shutdownUnit"
  type="checkbox" />

<span id="labelShutdown">コンピューターをシャットダウンするまでの時間:</span>

<input
  aria-labelledby="labelShutdown shutdownTime shutdownUnit"
  id="shutdownTime"
  type="text"
  value="10" />

<span id="shutdownUnit"> 分</span>
```

## JAWS 8 ユーザーへの注意

JAWS 8.0 には独自のラベル検出ロジックがあり、HTML 文書内のテキストボックスが得るアクセシブル名を常に上書きします。JAWS 8 で上記の例のラベルを受け入れさせる方法は見つかっていません。しかし、NVDA と Window-Eyes は問題なく動作し、Linux の Orca も問題ありません。

> [!NOTE]
> TBD: より多くの互換性情報を追加

## ARIA を使用せずに実現できるか

コミュニティメンバーの Ben Millard は、ブログ投稿で、[上記の例のようにコントロールをラベル内に埋め込むことで、HTML 4 を使用して実現できる](https://projectcerbera.com/blog/2008/03/#day24)と指摘しました。Ben、情報ありがとうございます。これは非常に有用で、長年利用されている技術であっても、時には専門家ですら見落とすことがあることを示しています。この技術は Firefox で動作します。しかし、IE を含むその他の多くのブラウザーでは、現在動作しません。埋め込みフォームコントロールを伴うラベルでは、`aria-labelledby` を使用することが今でも最善の方法です。
