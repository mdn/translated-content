---
title: "ARIA: comment ロール"
short-title: comment
slug: Web/Accessibility/ARIA/Reference/Roles/comment_role
l10n:
  sourceCommit: 5af4f6e12c119ea0d809b35b3fa3266a0fbe4ef4
---

`comment` ロールは、ページ上のコンテンツまたは以前のコメントに対するコメントやリアクションを示します。

> [!NOTE]
> `comment` ロールは WAI-ARIA 1.3（[最新の ARIA ドラフト](https://w3c.github.io/aria/)）で提案されており、まだ草案段階です。

## アクセシビリティの注意事項

なし。

## 例

以下の例では、コメントが付けられた文書のセクションを扱います。コメントの対象となるセクションは `<span role="mark">` を使ってマークアップされています。

関連するコメントは、`role="comment"` を持つ `<div>` で囲んだ HTML 構造でマークアップされています。

```html
<p>
  曲の後半は徐々に盛り上がり、
  <span role="mark" aria-details="thread-1">ギターソロの終わり</span
  >で最高潮に達した後、 急速に静まっていきます。
</p>

<div role="comment" id="thread-1" data-author="chris">
  <h3>クリスのコメント</h3>
  <p class="comment-text">
    この部分には、もっとカウベルを加えるといいと思います。
  </p>
  <p><time datetime="2019-03-30T19:29">2019年3月30日 19:29</time></p>
</div>
```

コメントをコメントの対象テキストに関連付けるには、そのテキストを [`aria-details`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-details) 属性を持つ要素で囲む必要があります。この属性の値にはコメントの ID を指定します。

### 複数のコメント

`aria-details` は複数の ID を指定できるため、次のように同じ注釈に複数のコメントを関連付けられます。

```html
<p>
  曲の後半は徐々に盛り上がり、
  <mark aria-details="thread-1 thread-2">ギターソロの終わり</mark
  >で最高潮に達した後、 急速に静まっていきます。
</p>

<div role="comment" id="thread-1" data-author="chris">
  <h3>クリスのコメント</h3>
  <p class="comment-text">
    この部分には、もっとカウベルを加えるといいと思います。
  </p>
  <p><time datetime="2019-03-30T19:29">2019年3月30日 19:29</time></p>
</div>

<div role="comment" id="thread-2" data-author="chris">
  <h3>マーカスのコメント</h3>
  <p class="comment-text">
    ギターソロにはコーラスをもう少し加えて、音量を少し下げてもよさそうです。
  </p>
  <p><time datetime="2019-03-29T15:35">2019年3月29日 15:35</time></p>
</div>
```

### 入れ子になったコメント

以下のように、コメントを別のコメントの中に入れ子にできます。

```html
<div role="comment" id="thread-1" data-author="chris">
  <h3>クリスのコメント</h3>
  <p class="comment-text">
    この部分には、もっとカウベルを加えるといいと思います。
  </p>
  <p><time datetime="2021-03-30T19:29">2021年3月30日 19:29</time></p>

  <div role="comment" data-author="marcus">
    <h3>マーカスの返信</h3>
    <p class="comment-text">
      そうでしょうか。カウベルがソロの邪魔になるかもしれません。
    </p>
    <p><time datetime="2021-03-30T21:02">2021年3月30日 21:02</time></p>
  </div>
</div>
```

## 仕様書

まだ草案段階である WAI-ARIA 1.3 の一部になる予定です。
