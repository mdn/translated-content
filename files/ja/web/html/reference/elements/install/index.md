---
title: "`<install>` インストール要素"
short-title: <install>
slug: Web/HTML/Reference/Elements/install
l10n:
  sourceCommit: bc2f6d4665ee18bf7d2b6eba69b29a92f7245894
---

{{SeeCompatTable}}

**`<install>`** は [HTML](/ja/docs/Web/HTML) 要素で、ボタンが押されたときに、インストール可能な場合はブラウザーに[プログレッシブウェブアプリ (PWA)](/ja/docs/Glossary/Progressive_web_apps) のインストールを指示します。対象は、インストールボタンのあるアプリ、または同じオリジンまたは別のオリジン上の別の場所にあるアプリです。

## 属性

この要素には[グローバル属性](/ja/docs/Web/HTML/Reference/Global_attributes)があります。

- `manifest` {{experimental_inline}}
  - : インストールする PWA の[ウェブアプリマニフェスト](/ja/docs/Web/Progressive_web_apps/Manifest)を指す URL に等しい文字列です。この属性を省略すると、ブラウザーは現在の文書を PWA としてインストールしようとします。

- `manifestId` {{experimental_inline}}
  - : インストールする PWA の ID を表す URL に等しい文字列です。`manifest` 属性も省略した場合、または `manifest` を指定し、参照されたマニフェストに [`id`](/ja/docs/Web/Progressive_web_apps/Manifest/Reference/id) フィールドが含まれている場合、この属性は省略できます。

    `manifest` 属性なしで `manifestId` 属性を指定した場合、インストールは失敗します。

`manifest` および `manifestId` の値には絶対 URL または相対 URL を指定できますが、これらが表す値は常に絶対 URLになります。相対 URL を指定した場合、現在の文書のベース URL を基準に解決されます。

## 解説

`<install>` 要素は、宣言的なブラウザー定義のコントロールで、ユーザーの端末に[プログレッシブウェブアプリ (PWA)](/ja/docs/Glossary/Progressive_web_apps) をインストールするようブラウザーに指示します。これは[権限要素](/ja/docs/Web/HTML/Guides/Permission_elements)です。

これはブラウザー内蔵のインストール機能と同じインストール確認ダイアログを使用しますが、いくつかの利点があります。開発者は、対応ブラウザー間で一貫性のあるインストール操作を作成できるほか、実装場所の柔軟性が高まり、発見しやすくなります。

> [!NOTE]
> 同等の DOM メソッド {{domxref("Navigator.install()")}} があり、このようなインストールボタンをプログラムで作成する仕組みを提供します。

この要素の DOM API インターフェイスである {{domxref("HTMLInstallElement")}} は、現在の有効性状態、マニフェスト URL、およびマニフェスト ID にアクセスする機能を提供します。また、有効性状態の変更に応答したり、インストールの試行結果を報告したりするためのイベントもあります。

ボタンの言語の設定、代替コンテンツの記載、検証およびブロックの仕組み、スタイル指定の制約、アクセシビリティ機能など、`<install>` が他の権限要素と共有する機能の詳細については、[権限要素](/ja/docs/Web/HTML/Guides/Permission_elements)ガイドを参照してください。

### 使用コンテキスト

`<install>` が役立つ明確に異なる使用コンテキストは 3 つあります。

1. **同一オリジンでのインストール: 現在のサイトをインストール**。閲覧中の現在のサイトを PWA としてインストールできるようにするだけの場合、属性を指定しない `<install>` 要素を記載できます。ブラウザーは、[`<link rel="manifest">`](/ja/docs/Web/HTML/Reference/Attributes/rel/manifest)要素を介してアプリのマニフェストを検索します。

   ```html
   <install></install>
   ```

2. **同一オリジンでのインストール: ランディングページから複数のアプリをインストール**。別々のサブディレクトリーに複数の PWA があるサイトでは、インストールする各アプリのマニフェストを示す異なる `manifest` 属性を指定した複数の `<install>` 要素をサイトのホームページに記載できます。

   ```html
   <p>
     app1 をインストール:
     <install manifest="https://example.com/app1/manifest.json"></install>
   </p>
   <p>
     app2 をインストール:
     <install manifest="https://example.com/app2/manifest.json"></install>
   </p>
   <p>
     app3 をインストール:
     <install manifest="https://example.com/app3/manifest.json"></install>
   </p>
   ```

3. **オリジンをまたぐインストール: サードパーティのアプリストア**。サードパーティのアプリカタログは、アプリのマニフェストを指定することで、希望する任意のアプリをワンクリックでインストールできるようにできます。

   ```html
   <p>
     app1 をインストール:
     <install manifest="https://example1.com/app/manifest.json"></install>
   </p>
   <p>
     app2 をインストール:
     <install manifest="https://example2.com/app/manifest.json"></install>
   </p>
   ```

### `manifestId` の記載

アプリをインストールするには、アプリの識別情報を表すマニフェスト ID が必要です。このページですでに確認した例では、アプリのマニフェストに [`id`](/ja/docs/Web/Progressive_web_apps/Manifest/Reference/id)フィールドが指定されていることを想定しています。これはベストプラクティスです。[`id` メンバー](/ja/docs/Web/Progressive_web_apps/Manifest/Reference/id)を参照してください。ブラウザーはマニフェストから ID を検索するため、`<install>` 要素に `manifestId` 属性は必須ではありません。

マニフェストに `id` フィールドが含まれていない場合、ブラウザーはマニフェストの [`start_url`](/ja/docs/Web/Progressive_web_apps/Manifest/Reference/start_url)を ID として使用しますが、`<install>` 要素の `manifestId` 属性にも含める必要があります。これがアプリの ID と一致しない場合、インストールは失敗します（{{domxref("InstallResultEvent.result")}} は `invalid-data` になります）。

例:

```html
<p>
  app1 をインストール:
  <install
    manifest="https://example1.com/app/manifest.json"
    manifestId="https://example1.com/app/index.html">
  </install>
</p>
```

### `<install>` を介した PWA のインストール基準

`<install>` 要素を介してアプリをインストールするには、次の基準を満たす必要があります。

- アプリが基本的な PWA の[インストール可能性](/ja/docs/Web/Progressive_web_apps/Guides/Making_PWAs_installable#インストール可能性)基準を満たしていること。具体的には、有効なマニフェストがあり、HTTPS または `localhost` アドレスから配信されていること。
- マニフェストファイルの `id` フィールド、または `<install>` 要素の `manifestId` 属性で、アプリのマニフェスト ID を利用できること。
- `<install>` 要素が最上位の閲覧コンテキストに含まれていること。{{htmlelement("iframe")}} 内に埋め込むと機能しません。

## セキュリティ上の注意事項

`<install>` 要素は[保護されたコンテキスト](/ja/docs/Web/Security/Defenses/Secure_Contexts) (HTTPS) に制限されています。

## 例

完全なデモについては、次を参照してください。

- [`<install>` で現在のアプリをインストールする](https://mdn.github.io/pwa-examples/install-demos/install-element-app/)（[ソースコード](https://github.com/mdn/pwa-examples/tree/main/install-demos/install-element-app)）
- [`<install>` でカタログページから複数のアプリをインストールする](https://mdn.github.io/pwa-examples/install-demos/install-element-catalog/)（[ソースコード](https://github.com/mdn/pwa-examples/tree/main/install-demos/install-element-catalog)）

### 現在の文書をインストール

現在の文書を PWA としてインストールするには、属性を指定しない `<install>` 要素を記載できます。ウェブマニフェストに [`id`](/ja/docs/Web/Progressive_web_apps/Manifest/Reference/id)フィールドが指定されている場合、生成されたインストールボタンが動作します。ブラウザーは、[`<link rel="manifest">`](/ja/docs/Web/HTML/Reference/Attributes/rel/manifest)要素を介してアプリのマニフェストを検索します。

```html
<install></install>
```

### 他の文書をインストール

サードパーティのアプリカタログは、アプリのマニフェストを `manifest` 属性で指定した `<install>` 要素を記載することで、希望する任意のアプリをワンクリックでインストールできるようにできます。

```html
<p>
  app1 をインストール:
  <install manifest="https://example1.com/app/manifest.json"></install>
</p>
<p>
  app2 をインストール:
  <install manifest="https://example2.com/app/manifest.json"></install>
</p>
```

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
        >、
        <a href="/ja/docs/Web/HTML/Guides/Content_categories#記述コンテンツ"
          >記述コンテンツ</a
        >、対話型コンテンツ、知覚可能コンテンツ。
      </td>
    </tr>
    <tr>
      <th scope="row">許可されているコンテンツ</th>
      <td>適切な透過的代替コンテンツすべて。</td>
    </tr>
    <tr>
      <th scope="row">タグの省略</th>
      <td>なし。開始タグと終了タグはどちらも必須です。</td>
    </tr>
    <tr>
      <th scope="row">許可されている親要素</th>
      <td>記述コンテンツを受け入れるすべての要素。</td>
    </tr>
    <tr>
      <th scope="row">暗黙の ARIA ロール</th>
      <td>
        <a href="/ja/docs/Web/Accessibility/ARIA/Reference/Roles/button_role"
          ><code>button</code></a
        >
      </td>
    </tr>
    <tr>
      <th scope="row">許可されている ARIA ロール</th>
      <td>
        <a href="/ja/docs/Web/Accessibility/ARIA/Reference/Roles/button_role"><code>button</code></a>
      </td>
    </tr>
    <tr>
      <th scope="row">DOM インターフェイス</th>
      <td>{{domxref("HTMLInstallElement")}}</td>
    </tr>
  </tbody>
</table>

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("HTMLInstallElement")}}
- {{domxref("Navigator.install()")}}
- [PWA からインストールを起動する](/ja/docs/Web/Progressive_web_apps/How_to/Trigger_install_prompt)
- [PWA をインストール可能にする](/ja/docs/Web/Progressive_web_apps/Guides/Making_PWAs_installable)
- [ウェブアプリのインストールとアンインストール](/ja/docs/Web/Progressive_web_apps/Guides/Installing)
