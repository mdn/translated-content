---
title: "ARIA: complementary ロール"
short-title: complementary
slug: Web/Accessibility/ARIA/Reference/Roles/complementary_role
l10n:
  sourceCommit: 5af4f6e12c119ea0d809b35b3fa3266a0fbe4ef4
---

`complementary` [ランドマークロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles#3._ランドマークロール)は、メインコンテンツに関連し、切り離しても単独で意味が通る補助的なセクションを示すために使用します。このようなセクションは、サイドバーやコールアウトボックスとして表示されることがよくあります。可能であれば、代わりに [HTML \<aside> 要素](/ja/docs/Web/HTML/Reference/Elements/aside)を使用してください。

```html
<div role="complementary">
  <h2>当社のパートナー</h2>
  <!-- 補足的なセクションのコンテンツ -->
</div>
```

これは、プロジェクトのスポンサーへのリンクを含むサイドバーです。

## 解説

`complementary` ロールは[ランドマークロール](/ja/docs/Web/Accessibility/ARIA/Guides/Techniques#ランドマークロール)です。ランドマークは、支援技術を使って文書の大きな区分をすばやく識別し、そこに移動するために使用できます。`complementary` ランドマークロールを持つコンテナー内のコンテンツは、文書のメインコンテンツから切り離されても意味が通るものであるべきです。

> [!NOTE]
> {{HTMLElement("aside")}} 要素には、{{glossary("accessible name", "アクセシブル名")}}がなく、[区分コンテンツ](/ja/docs/Web/HTML/Guides/Content_categories#区分コンテンツ)内に入れ子になっている場合を除き、暗黙的な `complementary` ロールがあります。開発者は、ARIA を使うよりも、適切な意味を持つ HTML 要素を常に優先するべきです。

## アクセシビリティの注意事項

[ランドマークロール](/ja/docs/Web/Accessibility/ARIA/Guides/Techniques#ランドマークロール)は、文書内の大きな区分を識別するため、必要最小限に使用します。ランドマークロールを使いすぎると、スクリーンリーダーの読み上げで「ノイズ」が生じ、ページ全体のレイアウトを理解しにくくなることがあります。

## ベストプラクティス

### 好ましい HTML

{{HTMLElement("aside")}} 要素には、{{glossary("accessible name", "アクセシブル名")}}がなく、[区分コンテンツ](/ja/docs/Web/HTML/Guides/Content_categories#区分コンテンツ)内に入れ子になっている場合を除き、暗黙的な `complementary` ロールがあります。可能であれば、`complementary` ロールの代わりに、意味が適切な `<aside>` 要素を使用してください。

### ランドマークのラベル付け

#### 複数のランドマーク

文書に `complementary` ランドマークロールまたは {{HTMLElement("aside")}} 要素が複数ある場合は、[`aria-label`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-label) 属性を使ってそれぞれのランドマークにラベルを付けます。あるいは、`<aside>` に適切で説明的な見出しがある場合は、[`aria-labelledby`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-labelledby) 属性でその見出しを参照します。このラベルによって、支援技術の利用者はそれぞれのランドマークの目的をすばやく理解できます。

```html
<aside aria-label="使用上の注意">
  <!-- コンテンツ -->
</aside>

…

<aside id="sidebar" aria-label="スポンサー">
  <!-- コンテンツ -->
</aside>
```

#### 冗長な説明

スクリーンリーダーはランドマークのロールの種類を読み上げるため、ラベルでその種類を説明する必要はありません。たとえば、`role="complementary"` と `aria-label="サイドバー"` を指定すると、「complementary サイドバー」のように重複して読み上げられることがあります。

### その他の利点

ブラウザー拡張機能などを使うと、ページ上にあるすべてのランドマークロールの一覧を生成できます。これにより、スクリーンリーダーを使わない利用者も、文書の大きな区分をすばやく識別して移動できます。

- [ランドマークブラウザー拡張機能](https://matatk.agrip.org.uk/landmarks/)<sup>(英語)</sup>

## 例

```html
<div role="complementary">
  <h2>話題の記事</h2>
  <ul>
    <li><a href="#">さまざまな感情が湧き上がる 18 件のツイート</a></li>
    <li>
      <a href="#">探すのはもうやめて！理想のランチ容器を見つけたよ。</a>
    </li>
    <li>
      <a href="#">ついに、これらの食べ物を何と呼ぶか決める時が来ました</a>
    </li>
    <li><a href="#">今週 Tumblr で見つけた、とても良い投稿 17 件</a></li>
    <li>
      <a href="#">試して効果を確かめた、子育てのコツ 10 選</a>
    </li>
  </ul>
</div>
```

## 仕様書

{{Specifications}}

## 関連情報

- [\<aside>: 余談要素](/ja/docs/Web/HTML/Reference/Elements/aside)
- [HTML のセクションとアウトラインの使用](/ja/docs/Web/HTML/Reference/Elements/Heading_Elements)
- [ランドマークロール: ARIA を使用する: ロール、ステート、プロパティ](/ja/docs/Web/Accessibility/ARIA/Guides/Techniques#ランドマークロール)
- [Accessible Landmarks | scottohara.me](https://www.scottohara.me/blog/2018/03/03/landmarks.html)<sup>(英語)</sup>
- [Aside Revisited | HTML5 Doctor](https://html5doctor.com/aside-revisited/)<sup>(英語)</sup>
