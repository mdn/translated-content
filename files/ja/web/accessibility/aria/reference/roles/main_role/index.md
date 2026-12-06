---
title: "ARIA: main ロール"
short-title: main
slug: Web/Accessibility/ARIA/Reference/Roles/main_role
l10n:
  sourceCommit: 5af4f6e12c119ea0d809b35b3fa3266a0fbe4ef4
---

`main` ランドマークロールは、文書の主要なコンテンツを示すために使用します。メインコンテンツ領域は、文書の中心的な話題やアプリケーションの主な機能に直接関係する、またはそれらを拡張するコンテンツで構成されます。

```html
<div id="main" role="main">
  <h1>アボカド</h1>
  <!-- メインセクションのコンテンツ -->
</div>
```

これは、アボカドについて説明する文書のメインセクションです。この文書のサブセクションでは、その歴史、さまざまな種類、生育地域などについて説明することがあります。

## 解説

`main` ロールは、文書のメインコンテンツを識別するナビゲーション用の[ランドマークロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles#3._ランドマークロール)です。ランドマークは、スクリーンリーダーなどの支援技術が文書の大きなセクションをすばやく識別して移動するために使用できます。

ページのセクションを分類してラベル付けすることで、レイアウトを通じて視覚的に伝えられる構造上の情報をプログラム的に表現できます。スクリーンリーダーはランドマークロールを使用して、ページの重要なセクションへのキーボードナビゲーションを提供します。ランドマークロールで移動する人にとって、`main` ロールは「メインコンテンツへスキップ」リンクの代替手段になります。

文書ごとに `main` ランドマークロールが 1つだけあるべきです。

{{HTMLElement('main')}} 要素には `main` ロールがあります。開発者は、ARIA を使用するよりも、この場合のように意味論的な HTML の {{HTMLElement('main')}} 要素を使用するべきです。

### 関連する ARIA のロール、ステート、プロパティ

- [`aria-owns`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-owns)
  - : `aria-owns` 属性は、DOM に存在しないアクセシビリティレイヤー内の関係を確立します。文書とアプリケーションは DOM 内に入れ子にできるため、複数のメイン要素が DOM の子孫になることがあります。この場合は、`aria-owns` を含めて、メイン要素と祖先の文書またはアプリケーションとの関係を識別します。

- [`aria-label`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-label) または `aria-labelledby`
  - : 表示されている見出しがある場合は [`aria-labelledby`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-labelledby) を使用してアクセス可能な名前を識別します。そうでない場合は [`aria-label`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-label) を含めると、支援技術のユーザーが位置を把握しやすくなります。特に、ページの読み込みイベントを発生させずにメインコンテンツが変更される単一ページアプリケーションで役立ちます。

## アクセシビリティの注意事項

### 文書ごとに 1 つだけ `main` ロールを使用する

`main` [ランドマークロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles#3._ランドマークロール)は、文書ごとに 1 回だけ使用するべきです。

JavaScript によってトリガーされるページコンテンツの更新などにより、文書に 2 つの `main` ロールが含まれる場合は、[`hidden` 属性](/ja/docs/Web/HTML/Reference/Global_attributes/hidden)の切り替えなどの手法によって、非アクティブな `main` ロールが支援技術から見えなくなるようにするべきです。

```html
<main>
  <h1>アクティブな <code>main</code> 要素</h1>
  <!-- コンテンツ -->
</main>

<main hidden>
  <h1>非アクティブな <code>main</code> 要素</h1>
  <!-- コンテンツ -->
</main>
```

特に、ページの読み込みイベントを発生させずにメインコンテンツが変更される単一ページアプリケーションでは、支援技術のユーザーが位置を把握しやすくなるように、アクセス可能な名前を含めることも役立ちます。コンテンツ内に適切な名前がある場合は `aria-labelledby` で、ない場合は `aria-label` で追加できます。

## ベストプラクティス

### HTML を推奨

{{HTMLElement('main')}} 要素を使用すると、その要素に `main` ロールがあることをブラウザーが自動的に伝えます。可能であれば、`main` ロールの代わりに意味論的な `<main>` 要素を使用してください。

### スキップナビゲーション

「スキップナビゲーション」は "skipnav" とも呼ばれ、支援技術のユーザーが繰り返される大きなコンテンツセクション（メインナビゲーション、情報バナーなど）をすばやくバイパスできるようにする手法です。これにより、ユーザーはページのメインコンテンツにすばやくアクセスできます。

`role="main"` を宣言した要素に [`id` 属性](/ja/docs/Web/HTML/Reference/Global_attributes/id)を追加すると、スキップナビゲーションリンクのターゲットにできます。

```html
<body>
  <a href="#main-content">メインコンテンツへスキップ</a>

  <!-- ナビゲーションとヘッダーコンテンツ -->

  <div id="main-content" role="main">
    <!-- メインページのコンテンツ -->
  </div>
</body>
```

これは次と同等です。

```html
<body>
  <a href="#main-content">メインコンテンツへスキップ</a>

  <!-- ナビゲーションとヘッダーコンテンツ -->

  <main id="main-content">
    <!-- メインページのコンテンツ -->
  </main>
</body>
```

- [WebAIM: "Skip Navigation" Links](https://webaim.org/techniques/skipnav/)<sup>(英語)</sup>

## 例

```html
<body>
  <!-- 主要なナビゲーション -->

  <div role="main">
    <h1>第一次インドシナ戦争</h1>
    <!-- 記事のコンテンツ -->
  </div>

  <!-- サイドバーとフッター -->
</body>
```

## 仕様書

{{Specifications}}

## 関連情報

- {{HTMLElement('main')}} 要素
- [HTML のセクションとアウトラインの使用](/ja/docs/Web/HTML/Reference/Elements/Heading_Elements)
- [Accessible Landmarks | scottohara.me](https://www.scottohara.me/blog/2018/03/03/landmarks.html)<sup>(英語)</sup>
- [The main element | HTML5 Doctor](https://html5doctor.com/the-main-element/)<sup>(英語)</sup>
