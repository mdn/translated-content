---
title: "`<small>` 付随コメント要素"
short-title: <small>
slug: Web/HTML/Reference/Elements/small
l10n:
  sourceCommit: 87adaa5384b1015690f3435ce0ba64ac097764eb
---

**`<small>`** は [HTML](/ja/docs/Web/HTML) の要素で、スタイル設定とは独立して、著作権表示や法的表記のような、注釈や小さい文字の文を表します。デフォルトでは、`small` から `x-small` のように、一段階小さいフォントでテキストが表示されます。

{{InteractiveExample("HTML デモ: &lt;small&gt;", "tabbed-shorter")}}

```html-nolint interactive-example
<p>
  MDN Web Docs は、ウェブ技術およびウェブを支えるソフトウェアについて学ぶプラットフォームです。
</p>

<hr />

<p>
  <small
    >本コンテンツは、クリエイティブ・コモンズ 表示 - 継承 2.5 一般ライセンスの下で提供されています。</small
  >
</p>
```

```css interactive-example
small {
  font-size: 0.7em;
}
```

## 属性

この要素には[グローバル属性](/ja/docs/Web/HTML/Reference/Global_attributes)のみがあります。

## 例

### 基本的な使用

```html
<p>
  これは最初の文です。
  <small>この文全体が小さい文字で表記されています。</small>
</p>
```

#### 結果

{{EmbedLiveSample("Basic_usage")}}

### CSS による代替

```html
<p>
  これは最初の文です。
  <span class="small">この文全体が小さい文字で表記されています。</span>
</p>
```

```css
.small {
  font-size: 0.8em;
}
```

#### 結果

{{EmbedLiveSample("CSS_alternative")}}

## 注

`<small>` 要素は {{htmlelement("b")}} 要素や {{htmlelement("i")}} 要素と同様に、構造と表現の分離原則に反するものと認識されることがありますが、これら 3 つの要素はすべて HTML で有効です。制作者は、`<small>` を使用するか CSS を使用するかを決定する際に、最善の判断を行うことが推奨されています。

## 技術的概要

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">
        <a href="/ja/docs/Web/HTML/Guides/Content_categories"
          >コンテンツカテゴリー</a
        >
      </th>
      <td>
        <a href="/ja/docs/Web/HTML/Guides/Content_categories#フローコンテンツ"
          >フローコンテンツ</a
        >,
        <a href="/ja/docs/Web/HTML/Guides/Content_categories#記述コンテンツ"
          >記述コンテンツ</a
        >
      </td>
    </tr>
    <tr>
      <th scope="row">許可されている内容</th>
      <td>
        <a href="/ja/docs/Web/HTML/Guides/Content_categories#記述コンテンツ"
          >記述コンテンツ</a
        >
      </td>
    </tr>
    <tr>
      <th scope="row">タグの省略</th>
      <td>不可。開始タグと終了タグの両方が必要です。</td>
    </tr>
    <tr>
      <th scope="row">許可されている親要素</th>
      <td>
        <a href="/ja/docs/Web/HTML/Guides/Content_categories#記述コンテンツ"
          >記述コンテンツ</a
        >を受け入れるすべての要素、または<a
          href="/ja/docs/Web/HTML/Guides/Content_categories#フローコンテンツ"
          >フローコンテンツ</a
        >を受け入れるすべての要素。
      </td>
    </tr>
    <tr>
      <th scope="row">暗黙の ARIA ロール</th>
      <td>
        <code
          ><a href="/ja/docs/Web/Accessibility/ARIA/Reference/Roles/generic_role"
            >generic</a
          ></code
        >
      </td>
    </tr>
    <tr>
      <th scope="row">許可されている ARIA ロール</th>
      <td>すべて</td>
    </tr>
    <tr>
      <th scope="row">DOM インターフェイス</th>
      <td>{{domxref("HTMLElement")}}</td>
    </tr>
  </tbody>
</table>

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{HTMLElement("b")}}
- {{HTMLElement("sub")}} と {{HTMLElement("sup")}}
- {{HTMLElement("font")}}
- {{HTMLElement("style")}}
