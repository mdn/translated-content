---
title: background
slug: Mozilla/Add-ons/WebExtensions/manifest.json/background
l10n:
  sourceCommit: 8adfa9f21be15f90b5ee73dbfb9bc441038ac55d
---

<table class="fullwidth-table standard-table">
  <tbody>
    <tr>
      <th scope="row">型</th>
      <td><code>Object</code></td>
    </tr>
    <tr>
      <th scope="row">必須</th>
      <td>いいえ</td>
    </tr>
    <tr>
      <th scope="row">マニフェストバージョン</th>
      <td>2 以上</td>
    </tr>
    <tr>
      <th scope="row">例</th>
      <td>
        <pre class="brush: json">
"background": {
  "scripts": ["background.js"]
}</pre
        >
      </td>
    </tr>
  </tbody>
</table>

`background` キーを使用して、拡張機能に1つ以上のバックグラウンドスクリプト、バックグラウンドページ、サービスワーカーを含めます。

バックグラウンドスクリプトは、特定のウェブページやブラウザーウィンドウの存続期間とは独立して、長期間の状態を維持したり、長期間の操作を実行したりする必要があるコードを配置する場所です。

バックグラウンドスクリプトは拡張機能の読み込みと同時に読み込まれ、`persistent` が `false` に指定されていない限り、拡張機能が無効化またはアンインストールされるまで読み込まれたままになります。スクリプト内では、必要な[権限](/ja/docs/Mozilla/Add-ons/WebExtensions/manifest.json/permissions)を要求している場合、すべての WebExtension API を使用できます。

詳細は[バックグラウンドスクリプト](/ja/docs/Mozilla/Add-ons/WebExtensions/Background_scripts)を参照してください。

`background` キーはオブジェクトで、次のいずれか1つのプロパティを持つ必要があります（対応状況については[ブラウザーの対応状況](#ブラウザーの対応状況)を参照してください）。

<table class="standard-table">
  <tbody>
    <tr>
      <td><code>page</code></td>
      <td>
        <p>
          バックグラウンドページに特定のコンテンツが必要な場合、<code>"page"</code> プロパティを使ってページを定義できます。
          これは、拡張機能バンドルに含まれる HTML 文書への、manifest.json ファイルからの相対パスを表す <code>string</code> です。
        </p>
        <p>
          このプロパティを使用する場合、<code>"scripts"</code> を使ってバックグラウンドスクリプトを指定できません。
          ただし、通常のウェブページと同じように、ページ内からスクリプトを読み込むことができます。
        </p>
      </td>
    </tr>
    <tr>
      <td><code>scripts</code></td>
      <td>
        <p>
          JavaScript ソースへのパスを表す文字列の配列です。
          パスは manifest.json ファイル自体からの相対パスです。
          これらは拡張機能のバックグラウンドコンテキストで実行されるスクリプトです。
        </p>
        <p>スクリプトは同じグローバル <code>window</code> コンテキストを共有します。</p>
        <p>スクリプトは配列内の出現順で読み込まれます。</p>
        <p><code>scripts</code> を指定すると、スクリプトを実行する空のページが作成されます。</p>
        <div class="note">
          <p>
            <strong>メモ:</strong> <code>&#x3C;script></code> タグを使ってリモートの場所からスクリプトを読み込む場合（例: <code>&#x3C;script src="https://code.jquery.com/jquery-3.6.0.min.js"></code>）は、拡張機能の manifest.json ファイルで <code><a href="/ja/docs/Mozilla/Add-ons/WebExtensions/manifest.json/content_security_policy">content_security_policy</a></code> キーを変更する必要があります。
          </p>
        </div>
      </td>
    </tr>
    <tr>
      <td><code>service_worker</code></td>
      <td>
        <p>
        JavaScript ファイルを拡張機能の<a href="/ja/docs/Web/API/Service_Worker_API">サービスワーカー</a>として指定します。サービスワーカーは、拡張機能の主なイベントハンドラーとして機能するバックグラウンドスクリプトです。
        </p>
      </td>
    </tr>
  </tbody>
</table>

`background` は次の追加キーも含めることができます。

<table class="standard-table">
  <tbody>
    <tr>
      <td><code>persistent</code></td>
      <td>
        <p><code>boolean</code> 値です。</p>
        <p>省略した場合、Manifest V2 では <code>true</code>、Manifest V3 では <code>false</code> が既定になります。Manifest V3 で <code>true</code> に設定するとエラーになります。</p>
        <ul>
          <li>
            <code>true</code> は、拡張機能の読み込み時またはブラウザー起動時から、拡張機能がアンロードまたは無効化されるかブラウザーが終了するまで、バックグラウンドページをメモリー上に保持することを示します。
          </li>
          <li>
            <code>false</code> は、バックグラウンドページをアイドル時にメモリーからアンロードし、必要時に再生成できることを示します。
            リスナーを登録したイベントを処理するために読み込まれるため、このようなページはイベントページとも呼ばれます。
            アンロード時にリスナーの登録は永続化されますが、他の値は永続化されません。
            データを永続化するには<a href="/ja/docs/Mozilla/Add-ons/WebExtensions/API/storage">storage API</a>を使用してください。
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td><code>preferred_environment</code></td>
      <td>
        <p>優先度順に並べた、推奨環境を表す文字列の配列です。</p>
        <p><code>background</code> が <code>service_worker</code> と <code>page</code> または <code>scripts</code> を指定している場合、このプロパティを使って利用可能なバックグラウンドコンテキストをブラウザーへ伝えます。主要ブラウザーで対応する環境については、<a href="#ブラウザーの互換性">ブラウザーの互換性</a>を参照してください。</p>
        <ul>
          <li>
            <code>document</code> は、対応している場合バックグラウンドスクリプトを文書として使用するようブラウザーに要求します。
          </li>
          <li>
            <code>service_worker</code> は、対応している場合バックグラウンドスクリプトをサービスワーカーとして実行するようブラウザーに要求します。
          </li>
        </ul>
        <p>Chrome はサービスワーカーのみ対応するため、このキーを無視します。省略した場合、Firefox と Safari はバックグラウンドスクリプトを文書として実行します。Safari は、拡張機能が <code>scripts</code> を指定していて <code>preferred_environment</code> が <code>service_worker</code> の場合にサービスワーカーコンテキストを使用します。</p>
      </td>
    </tr>
    <tr>
      <td><code>type</code></td>
      <td>
        <p><code>string</code> 値です。</p>
        <p><code>scripts</code> で指定したスクリプトを ES モジュールとして読み込むかを決定します。</p>
        <ul>
          <li>
            <code>classic</code> は、バックグラウンドスクリプトまたはサービスワーカーを ES モジュールとして含めないことを示します。
          </li>
          <li>
            <code>module</code> は、バックグラウンドスクリプトまたはサービスワーカーを ES モジュールとして含めることを示します。これによりバックグラウンドページやサービスワーカーでコードを <code>import</code> できます。
          </li>
        </ul>
        <p>省略した場合、このプロパティは <code>classic</code> が既定になります。</p>
      </td>
    </tr>
  </tbody>
</table>

## ブラウザーの対応状況

`scripts`、`page`、`service_worker` プロパティの対応はブラウザーによって異なります。

- Chrome:
  - `background.service_worker` に対応します。
  - Manifest V2 拡張機能では `background.scripts` (および `background.page`) に対応します。
  - Chrome 121 より前は、Manifest V3 拡張機能で `background.scripts` または `background.page` があると読み込みを拒否します。Chrome 121以降は、Manifest V3 拡張機能でこれらが指定されても無視されます。
- Firefox:
  - `background.service_worker` に対応しません（[Firefox バグ 1573659](https://bugzil.la/1573659)を参照）。
  - `service_worker` が指定されていないか、サービスワーカー機能が無効な場合、`background.scripts` (または `background.page`) に対応します。Firefox 120 より前は、`service_worker` が存在するとバックグラウンドページを起動しませんでした（[Firefox バグ 1860304](https://bugzil.la/1860304)を参照）。Firefox 121以降は、`service_worker` の有無にかかわらずバックグラウンドページを起動します。
- Safari:
  - `background.scripts` (または `background.page`) と `background.service_worker` に対応します。
  - 両方指定された場合、`preferred_environment` が `service_worker` に設定されていない限り、`background.scripts` (または `background.page`) を使用します。
  - `preferred_environment` が `service_worker` で、`background.service_worker` が指定されていない場合、`scripts` があるとそのスクリプトからサービスワーカーを生成します。

### クロスブラウザーの Manifest V3 バックグラウンドスクリプト

異なる Manifest V3 バックグラウンドスクリプト実装を持つブラウザーに対応するには、`background` キーで `scripts` と `service_worker` の両方を指定します。拡張機能のバックグラウンドサービスワーカーに対応するブラウザーでは `service_worker` を使用し、この場合にイベントページを使用するブラウザーでは `scripts` を使用します。

フォールバック動作には `preferred_environment` は不要です。複数のバックグラウンド環境に対応する Safariなどのブラウザーで利用可能な場合に `service_worker` を優先させたい場合にのみ使用してください。

次の例は、`scripts` と `service_worker` の両方を含むマニフェストの関連部分を示しています。

```json
{
  "name": "Demo of service worker + event page",
  "version": "1",
  "manifest_version": 3,
  "background": {
    "scripts": ["background.js"],
    "service_worker": "background.js"
  }
}
```

`background.js`には次のような内容があります。

```js
browser.runtime.onInstalled.addListener(() => {
  browser.tabs.create({ url: "http://example.com/first-run.html" });
});
```

この `background` 設定では、次の動作になります。

- Chrome では `service_worker` プロパティが使用され、Manifest V3 拡張機能では Chrome がバックグラウンドスクリプトに対応するサービスワーカーしか使用しないため、サービスワーカーが起動します。
- Firefox では `scripts` プロパティが使用され、Firefox はバックグラウンドスクリプトとしてスクリプトのみ対応しているため、イベントページが起動します。
- Safari ではデフォルトで `scripts` プロパティが使用され、イベントページが起動します。

[script-on-click](https://github.com/mdn/webextensions-examples/tree/main/script-on-click) の例にも、このパターンのデモがあります。

## 例

```json
  "background": {
    "scripts": ["jquery.js", "my-background.js"]
  }
```

２つのバックグラウンドスクリプトを読み込みます。

```json
  "background": {
    "page": "my-background.html"
  }
```

カスタムのバックグラウンドページを読み込みます。

## ブラウザーの互換性

{{Compat}}
