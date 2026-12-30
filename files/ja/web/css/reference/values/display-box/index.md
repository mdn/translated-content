---
title: "`<display-box>` データ型"
short-title: <display-box>
slug: Web/CSS/Reference/Values/display-box
l10n:
  sourceCommit: c88e03530319b73272fd4f9a9f6ebe878f026004
---

これらのキーワードは、要素が表示ボックスを作るかどうかを定義します。

## 構文

有効な `<display-box>` の値は以下のとおりです。

- `contents`
  - : これらの要素は自身のために特定のボックスを生成しません。擬似ボックスや子ボックスで置き換えられます。なお、CSS Display Level 3 仕様書では、`contents` の値が「通常とは異なる要素」—置換要素のように、CSS ボックスモデルの概念だけでは描画されない要素—にどう影響するかを定義しています。詳しくは [Appendix B: Effects of display: contents on Unusual Elements](https://drafts.csswg.org/css-display/#unbox) を参照してください。

    _現在のブラウザーのバグにより、この値を指定した要素がアクセシビリティツリーから削除されることがあります。そのため、スクリーンリーダーはその要素の内容を読み上げません。詳しくは後述の[アクセシビリティ](#アクセシビリティ)の節をご覧ください。_

- `none`
  - : 要素の表示を無くし、レイアウトに影響を与えなくなります (文書は要素が存在しないかのように表示されます)。すべての子孫要素も表示がなくなります。
    要素が通常占める空間を確保しつつ、実際には何も表示しないようにしたいのであれば、代わりに {{CSSxRef("visibility")}} プロパティを使用してください。

## アクセシビリティ

現在、多くのブラウザーでは、`display` の値が `contents` の要素を[アクセシビリティツリー](/ja/docs/Learn_web_development/Core/Accessibility/What_is_accessibility#accessibility_apis)から削除します。これにより、その要素と、一部のブラウザーのバージョンではその子孫要素も、読み上げ技術で読み上げられなくなります。[CSSWG 仕様書](https://drafts.csswg.org/css-display/#the-display-properties)によれば、これは正しくない動作です。

- [More accessible markup with display: contents | Hidde de Vries](https://hidde.blog/more-accessible-markup-with-display-contents/)<sup>(英語)</sup>
- [Display: Contents Is Not a CSS Reset | Adrian Roselli](https://adrianroselli.com/2018/05/display-contents-is-not-a-css-reset.html)<sup>(英語)</sup>

## 形式文法

{{csssyntax}}

## 例

最初の例では、`secret` クラスの段落に `display: none` を設定します。ボックスとその内容は表示されなくなります。

### display: none

#### HTML

```html
<p>表示されるテキスト</p>
<p class="secret">表示されないテキスト</p>
```

#### CSS

```css
p.secret {
  display: none;
}
```

#### 結果

{{EmbedLiveSample("display_none", "100%", 60)}}

### display: contents

この例では、外側の {{htmlelement("div")}} に 2 ピクセルの赤い境界線と 300px の幅を指定しています。しかし、`display: contents` も指定されているため、この `<div>` のボックスは生成されず、境界線や幅も適用されません。子要素は、親要素が存在しなかったかのように表示されます。

#### HTML

```html
<div class="outer">
  <div>内部の div 要素</div>
</div>
```

#### CSS

```css
.outer {
  border: 2px solid red;
  width: 300px;
  display: contents;
}

.outer > div {
  border: 1px solid green;
}
```

#### 結果

{{EmbedLiveSample("display_contents", 300, 60)}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{CSSxRef("display")}}
  - {{CSSxRef("&lt;display-outside&gt;")}}
  - {{CSSxRef("&lt;display-inside&gt;")}}
  - {{CSSxRef("&lt;display-listitem&gt;")}}
  - {{CSSxRef("&lt;display-internal&gt;")}}
  - {{CSSxRef("&lt;display-legacy&gt;")}}

- [Display: Contents Is Not a CSS Reset | Adrian Roselli](https://adrianroselli.com/2018/05/display-contents-is-not-a-css-reset.html)<sup>(英語)</sup>
- [More accessible markup with display: contents](https://hidde.blog/more-accessible-markup-with-display-contents/)<sup>(英語)</sup> (Hidde de Vries, 2018)
