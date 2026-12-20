---
title: "ARIA: contentinfo ロール"
short-title: contentinfo
slug: Web/Accessibility/ARIA/Reference/Roles/contentinfo_role
l10n:
  sourceCommit: ea44523accc72919fbe4abf0b36d8ed32b7bd9c8
---

`contentinfo` ロールは、サイト内のすべての文書にあるフッターを表します。フッターには、著作権情報、ナビゲーションリンク、プライバシーに関する説明など、識別情報が含まれます。このセクションは、一般に「フッター」と呼ばれます。

```html
<div role="contentinfo">
  <h2>フッター</h2>
  <!-- フッターのコンテンツ -->
</div>
```

これはウェブサイトのフッターです。代わりに {{HTMLElement('footer')}} 要素を使用することをお勧めします。

```html
<footer>
  <h2>フッター</h2>
  <!-- フッターのコンテンツ -->
</footer>
```

## 解説

`contentinfo` ロールは、ページのフッターを識別するための[ランドマーク](/ja/docs/Web/Accessibility/ARIA/Reference/Roles#3._ランドマークロール)です。ランドマークは、支援技術を使って文書の大きな区分をすばやく識別し、そこに移動するために使用できます。各ページには、最上位の `contentinfo` ランドマークを 1 つだけ含めるようにしてください。

それぞれのページには、`contentinfo` ランドマークを 1 つだけ置く必要があり、これは {{HTMLElement('footer')}} 要素を使用するか、`role="contentinfo"` を宣言することで作成されます。{{HTMLElement('iframe')}} を通じて埋め込まれたコンテンツ内に存在する `contentinfo` ランドマークは、この制限の対象には含まれません。

> [!NOTE]
> {{HTMLElement('footer')}} 要素を使用すると、そのセクションが `contentinfo` ロールを持つことが自動的に示されます。開発者は、ARIA を使うよりも、適切な意味を持つ HTML 要素を常に優先し、VoiceOver における{{HTMLElement('footer#アクセシビリティ', '既知の問題')}}も確認してください。

## アクセシビリティの注意事項

### 控えめに使用する

[ランドマークロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles#3._ランドマークロール)は、文書内の大きな区分を識別するため、必要最小限に使用します。ランドマークロールを使いすぎると、スクリーンリーダーの読み上げで「ノイズ」が生じ、ページ全体のレイアウトを理解しにくくなることがあります。

### ページあたり 1 つの `contentinfo` ランドマーク

#### `<body>` 要素

文書ごとに、{{HTMLElement('body')}} 要素の直接の子孫として使用する `contentinfo` ランドマークは 1 つだけにしてください。

#### 大規模なフッター

文書のフッター内に、追加の {{HTMLElement('footer')}} 要素や `contentinfo` ランドマークを含めないでください。代わりに、他の[コンテンツ区分要素](/ja/docs/Web/HTML/Reference/Elements#コンテンツ区分)を使用してください。

## ベストプラクティス

### 好ましい HTML

{{HTMLElement('footer')}} 要素が {{HTMLElement('body')}} 要素の直接の子孫である場合、セクションが `contentinfo` ロールを持つことが自動的に示されます（VoiceOver における{{HTMLElement('footer#アクセシビリティ', '既知の問題')}}を除きます）。可能であれば、代わりに `<footer>` を使用してください。

なお、`article`、`aside`、`main`、`nav`、`section` 内に入れ子になった `footer` 要素は `contentinfo` とみなされず、代わりに [`sectionfooter`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/sectionfooter_role) ロールを持ちます。

### ランドマークのラベル付け

#### 複数のランドマーク

文書に `contentinfo` ランドマークロールまたは {{HTMLElement('footer')}} 要素が複数ある場合は、それぞれのランドマークに [`aria-label`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-label) 属性でラベルを付けます。このラベルによって、支援技術のユーザーはそれぞれのランドマークの目的をすばやく理解できます。

```html
<body>
  …

  <article>
    <h2>毎日パッタイ</h2>
    <!-- 記事のコンテンツ -->
    <footer aria-label="毎日パッタイのメタデータ">
      <p>
        <a href="#">リサ</a>によって
        <time datetime="2021-09-23 12:17">9 月 23 日</time>に投稿されました。
      </p>
    </footer>
  </article>

  …

  <footer aria-label="フッター">
    <!-- フッターのコンテンツ -->
  </footer>
</body>
```

#### 冗長な説明

スクリーンリーダーはランドマークのロールの種類を読み上げるため、ラベルでその種類を説明する必要はありません。たとえば、`role="contentinfo"` と `aria-label="フッター"` を指定すると、「contentinfo フッター」のように重複して読み上げられることがあります。

### 追加の利点

ブラウザー拡張機能などの技術を使うと、ページ上のすべてのランドマークロールの一覧を生成できます。これにより、スクリーンリーダーを使わないユーザーも、文書内の大きな区分をすばやく識別して移動できます。

- [ランドマークブラウザー拡張機能](https://matatk.agrip.org.uk/landmarks/)<sup>(英語)</sup>

## 例

```html-nolint
<body>
  <!-- 他のページのコンテンツ -->

  <div role="contentinfo">
    <h2>MDN Web Docs</h2>
    <ul>
      <li><a href="#">ウェブ技術</a></li>
      <li><a href="#">ウェブ開発を学ぶ</a></li>
      <li><a href="#">MDN について</a></li>
      <li><a href="#">フィードバック</a></li>
    </ul>
    <p>
      © 2005-2012 Mozilla および個々の協力者。コンテンツは<a href="#">これらのライセンス</a>に基づいて利用できます。
    </p>
  </div>
</body>
```

## 仕様書

{{Specifications}}

## 関連情報

- {{HTMLElement('footer')}}: フッター要素
- [HTML のセクションとアウトラインの使用](/ja/docs/Web/HTML/Reference/Elements/Heading_Elements)
- [Accessible Landmarks | scottohara.me](https://www.scottohara.me/blog/2018/03/03/landmarks.html)<sup>(英語)</sup>
- [The Footer Element Update | HTML5 Doctor](https://html5doctor.com/the-footer-element-update/)<sup>(英語)</sup>
