---
title: "`<geolocation>` 位置情報要素"
short-title: <geolocation>
slug: Web/HTML/Reference/Elements/geolocation
l10n:
  sourceCommit: bc2f6d4665ee18bf7d2b6eba69b29a92f7245894
---

{{SeeCompatTable}}

**`<geolocation>`** は [HTML](/ja/docs/Web/HTML) の要素で、ユーザーが位置情報をページと共有するために操作可能なコントロールを作成します。

提供するものは次の通りです。

- 直感的なブラウザーによって定義された UI。
- `geolocation` 機能に必要な権限を処理する手続き。
- 位置情報データをアクセスする機能、受信した位置情報データへの対応、および権限変更への対応のための API 機能。

## 属性

この要素には[グローバル属性](/ja/docs/Web/HTML/Reference/Global_attributes)があります。

- `autolocate` {{experimental_inline}}
  - : 論理属性で、`true` に設定すると、事前にその権限が与えられている場合に限り、`<geolocation>` 要素がレンダリングされた時点でブラウザーが直ちに位置情報を取得することを指定します。`false` に設定すると、ユーザーがコントロールを起動するまで位置情報は取得されません。デフォルトは `false` です。

    事前に許可が与えられていない場合、この属性は効果がありません。

- `watch` {{experimental_inline}}
  - : 論理属性で、`true` に設定すると、ユーザーの端末の位置が変更されるたびにブラウザーが位置情報を取得することを指定します。`false` に設定すると、位置情報は一度だけ取得されます。デフォルトは `false` です。

## 解説

`<geolocation>` 要素は、位置情報を共有するための宣言的なブラウザー定義のコントロールを提供します。例えば Chrome では、このボタンには「地図のピン」アイコンと直感的なテキスト（英語コンテンツでは「Use location」）があります。これは[権限要素](/ja/docs/Web/HTML/Guides/Permission_elements)です。

また、ユーザー権限の直感的な管理を実現します。
例えば Chrome では、ユーザーが以前に位置情報のアクセス許可を拒否した場合、または選択せずに許可ダイアログを閉じた場合、ボタンを再度押して選択を更新できます。
以前に許可を拒否した場合、以降のダイアログで「位置情報の共有を許可していません」と通知され、引き続き許可しないか、許可するかを尋ねられます。

この要素の DOM API インターフェイスである {{domxref("HTMLGeolocationElement")}} は、取得された位置データ、現在の許可状態、およびデータ取得が失敗した場合のエラーにアクセスする機能を提供し、JavaScript ロジックを書かなければならない量を削減します。また、位置データの受信、許可状態の変更、および許可ダイアログに対するユーザーの操作に応じてコードを実行するためのイベントも利用可能です。

> [!NOTE]
> パフォーマンス上の理由から、1 ページあたり最大 3 つの `<geolocation>` 要素のみが許可されます。この制限を超えると、すべての `<geolocation>` 要素の機能が無効化されます。

`<geolocation>` と他の権限要素で共有される機能の詳細については、[権限要素](/ja/docs/Web/HTML/Guides/Permission_elements)ガイドを参照してください。例えば、ボタンの言語の設定、代替コンテンツの記載、検証およびブロックの仕組み、スタイル指定の制約、アクセシビリティ機能などがあります。

### 位置情報 API との関係

[位置情報 API](/ja/docs/Web/API/Geolocation_API) は、位置データ処理のための古い代替手段を提供しています。この API にはいくつか欠点があり、`<geolocation>` 要素はその解決を目指しています。特に顕著なのは、データリクエストのための UI と基盤となるロジックを毎回ゼロから実装する必要がある点、および権限の処理が直感的でない場合がある点です。

`<geolocation>` 要素は、バックグラウンドで位置情報 API の機能を使用します。デフォルトでは、ブラウザーは位置データを一度だけリクエストします。これは、{{domxref("Geolocation.getCurrentPosition()")}} メソッドが呼び出された場合と同様です。ただし、`watch` 属性が `true` に設定されている場合、ブラウザーは端末の位置が変化するたびにデータを更新します。これは、{{domxref("Geolocation.watchPosition()")}} が呼び出された場合と同様です。

データが正常に取得された場合、{{domxref("HTMLGeolocationElement.position")}} プロパティで利用でき、このプロパティには {{domxref("GeolocationPosition")}} オブジェクトが含まれます。データの取得に失敗した場合、エラー情報は {{domxref("HTMLGeolocationElement.error")}} プロパティで利用でき、このプロパティには {{domxref("GeolocationPositionError")}} オブジェクトが含まれています。

## 例

### 基本的な使い方の例

この例では `<geolocation>` 要素を使用して現在の位置情報を取得し、ボタンの下にある {{htmlelement("p")}} 要素内に表示します。また非対応ブラウザー向けに通常の `<button>` による代替手段を実装し、位置データ取得を保証しています。

#### HTML

`<geolocation>` 要素を含み、その内部に `<button>` による代替処理を内包します。これは `<geolocation>` に対応していないブラウザーで表示されます。また位置情報データやエラーを出力するための `<p>` 要素も同時に配置します。

```html
<geolocation>
  <button id="fallback">位置情報を使用</button>
</geolocation>
<p id="output"></p>
```

#### JavaScript

このスクリプトでは、まず出力用 `<p>` 要素への参照を取得します。次に `typeof HTMLGeolocationElement === "function"` を検査し、`<geolocation>` 要素に対応しているかどうかを判定します。

- 対応している場合、まず `<geolocation>` 要素への参照を取得し、次に {{domxref("HTMLGeolocationElement.location_event", "location")}} イベントリスナーを追加します。
  ボタンが押されデータが取得されると、リスナーは（緯度、経度）座標を出力先の `<p>` に表示します（{{domxref("HTMLGeolocationElement.position", "position")}} プロパティから取得）。データ取得に失敗した場合はエラーメッセージを表示します（{{domxref("HTMLGeolocationElement.error", "error")}} プロパティから取得）。
- 対応していない場合、代替の `<button>` 要素への参照を取得し、同じデータを取得して出力しますが、ボタンに `click` イベントリスナーを適用し、データを取得するために {{domxref("Geolocation.getCurrentPosition()")}} 呼び出しを使用している点が異なります。

```js
const outputElem = document.querySelector("#output");

if (typeof HTMLGeolocationElement === "function") {
  const geo = document.querySelector("geolocation");
  geo.addEventListener("location", () => {
    if (geo.position) {
      outputElem.textContent += `(${geo.position.coords.latitude},${geo.position.coords.longitude}), `;
    } else if (geo.error) {
      outputElem.textContent += `${geo.error.message}, `;
    }
  });
} else {
  const fallback = document.querySelector("#fallback");
  fallback.addEventListener("click", () => {
    navigator.geolocation.getCurrentPosition(
      (position) => {
        outputElem.textContent += `(${position.coords.latitude}, ${position.coords.longitude}), `;
      },
      (error) => {
        outputElem.textContent += `${error.message}, `;
      },
    );
  });
}
```

#### 結果

このコードを[ライブ実行](https://mdn.github.io/dom-examples/geolocation-element/basic-example/)（[ソースコード](https://github.com/mdn/dom-examples/tree/main/geolocation-element/basic-example)）で確認できます。この例には、`<geolocation>` 要素に `watch` 属性を記載したバージョンも存在します。これにより、ユーザーの端末位置が変更されるたびに位置データを取得します（[ライブ実行](https://mdn.github.io/dom-examples/geolocation-element/basic-watch-example/) および[ソースコード](https://github.com/mdn/dom-examples/tree/main/geolocation-element/basic-watch-example)も参照してください）。

可能であれば、対応しているブラウザーと非対応のブラウザーでデモを表示し、`geolocation` を使用する際に許可または拒否することができる権限ダイアログのフローの違いを確認してください。

位置情報データを使用して地域のマップを作成する、より完全な例の詳細な手順については、 {{domxref("HTMLGeolocationElement")}} リファレンスページを参照してください。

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
        >、対話型コンテンツ、知覚可能コンテンツ。
      </td>
    </tr>
    <tr>
      <th scope="row">許可されているコンテンツ</th>
      <td>透過的な代替コンテンツに合うものすべて。</td>
    </tr>
    <tr>
      <th scope="row">タグの省略</th>
      <td>なし。開始タグと終了タグは必須です。</td>
    </tr>
    <tr>
      <th scope="row">許可されている親要素</th>
      <td>記述コンテンツを受け入れるすべての要素。</td>
    </tr>
    <tr>
      <th scope="row">暗黙の ARIA ロール</th>
      <td>
        <a href="https://w3c.github.io/html-aria/#dfn-no-corresponding-role"
          >対応するロールなし</a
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
      <td>{{domxref("HTMLGeolocationElement")}}</td>
    </tr>
  </tbody>
</table>

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("HTMLGeolocationElement")}}
- {{httpheader("Permissions-Policy/geolocation", "geolocation")}} [権限ポリシー](/ja/docs/Web/HTTP/Guides/Permissions_Policy)
- [位置情報 API](/ja/docs/Web/API/Geolocation_API)
- [権限 API](/ja/docs/Web/API/Permissions_API)
- [`<geolocation>` HTML 要素の導入](https://developer.chrome.com/blog/geolocation-html-element) - developer.chrome.com (2026)
