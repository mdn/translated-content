---
title: browser_specific_settings
slug: Mozilla/Add-ons/WebExtensions/manifest.json/browser_specific_settings
l10n:
  sourceCommit: 5ea16dbadbd11a2718f7ffba9dd02efe1b69c322
---

<table class="fullwidth-table standard-table">
  <tbody>
    <tr>
      <th scope="row">型</th>
      <td><code>Object</code></td>
    </tr>
    <tr>
      <th scope="row">必須</th>
      <td>
        <ul>
          <li>Firefox の場合:
            <br/>
            2025 年 11 月 3 日以降に addons.mozilla.org に提出される新しい拡張機能では、<a href="#data_collection_permissions"><code>browser_specific_settings.gecko.data_collection_permissions</code></a>で指定された詳細を提供することが必要です。
            <br/>
            上記以外の場合:
            <ul>
              <li>Manifest V3: addons.mozilla.org (AMO) または自己配布を介して配布する拡張機能の署名には、拡張機能 ID の指定が必須です。</li>
              <li>Manifest V2: 拡張機能 ID を指定する必要がない限り必須ではありません。ただし、ID を設定することを推奨します。</li>
            </ul>
            詳細については、<a href="#id"><code>browser_specific_settings.gecko.id</code></a>を参照してください。</li>
          <li>Safari の場合、必須ではありません。</li>
        </ul>
      </td>
    </tr>
    <tr>
      <th scope="row">例</th>
      <td>
        <pre class="brush: json">
"browser_specific_settings": {
  "gecko": {
    "id": "@addon-example",
    "data_collection_permissions": {
      "required": [
        "none"
      ]
    },
    "strict_min_version": "140.0"
  }
}
</pre
        >
      </td>
    </tr>
  </tbody>
</table>

## 解説

`browser_specific_settings` キーには、特定のホストアプリケーション固有のキーが含まれます。

### Firefox (Gecko) プロパティ

Firefox はブラウザー固有の設定を次のプロパティに格納します。

- `gecko`: デスクトップ版および有効化されている場合は Android 版 Firefox。
- `gecko_android`: Android 版 Firefox。

`gecko` サブキーは次のプロパティに対応しています。

- `data_collection_permissions`
  - : 拡張機能が収集し、拡張機能外の保管または処理のために送信する任意および必須のデータ型です。これは次のプロパティで表されます。
    - `required`
      - : 拡張機能の動作に必要な収集および送信データです。値 `none`、または `authenticationInfo`、`bookmarksInfo`、`browsingActivity`、`financialAndPaymentInfo`、`healthInfo`、`locationInfo`、`personalCommunications`、`personallyIdentifyingInfo`、`searchTerms`、`websiteActivity`、`websiteContent` のうち 1 つ以上を含める必要があります。
    - `optional` {{optional_inline}}
      - : ユーザーが提供を選択できるデータです。`authenticationInfo`、`bookmarksInfo`、`browsingActivity`、`financialAndPaymentInfo`、`healthInfo`、`locationInfo`、`personalCommunications`、`personallyIdentifyingInfo`、`searchTerms`、`technicalAndInteraction`、`websiteActivity`、`websiteContent` のうち 1 つ以上を含めることができます。

    詳細については、Extension Workshop の記事「[Firefox の組み込みデータ収集と送信の同意](https://extensionworkshop.com/documentation/develop/firefox-builtin-data-consent/)」を参照してください。

- `id`
  - : 拡張機能 ID です。Manifest V2 では任意（ただし ID を設定することを推奨）で、Manifest V3 の署名では必須です。Manifest V2 拡張機能で値を指定しない場合、署名時に AMO が GUID を割り当てます。Manifest V3 拡張機能の署名には ID を作成する必要があります。AMO は ID を割り当てません。このプロパティを指定する場合は、次のいずれかでなければなりません。
    - （推奨）メールアドレスのような形式で 80 文字以下の文字列です（`^[a-zA-Z0-9-._]*@[a-zA-Z0-9-._]+$`）。実在するメールアドレスを使用することもできますが（スパムが送られる可能性があります）、正しくフォーマットされた文字列ならどれでも使用できます。例えば、`great_app@developers.company` です。
    - [GUID](https://en.wikipedia.org/wiki/Universally_unique_identifier)（`^\{[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}\}$`）

    拡張機能を初めて署名する際、addons.mozilla.org (AMO) は ID が一意であることを確認します。

    例:

    ```json
      "id": "extensionname@example.org"
    ```

    ```json
      "id": "{daf44bf7-a45e-4450-979c-91cf07434c3d}"
    ```

    拡張機能 ID の設定についての詳細は、[拡張機能と Add-on ID](https://extensionworkshop.com/documentation/develop/extensions-and-the-add-on-id/)を参照してください。

- `strict_min_version`
  - : 対応する Gecko の最小バージョンです。拡張機能がインストールまたは実行される Firefox のバージョンがこのバージョンより古い場合、拡張機能はインストールされないか、実行されません。指定しない場合、`strict_max_version` より古いすべてのバージョンに対応します。このフィールドでは `"*"` は無効です。
    > [!NOTE]
    > 更新を受け取れる最小対応バージョンは 115.0 (ESR) で、ESR バージョンが含まれない場合は 128.0 です。これは Firefox のルート証明書の有効期限が 2025 年 3 月に切れるためです。そのため、古いバージョンの Firefox は拡張機能の署名を認識しません。詳細については、[ルート証明書の有効期限切れによるアドオンの問題を防ぐ Firefox の更新](https://support.mozilla.org/en-US/kb/root-certificate-expiration)を参照してください。
- `strict_max_version`
  - : 対応する Gecko の最大バージョンです。拡張機能がインストールまたは実行される Firefox のバージョンがこのバージョンより新しい場合、拡張機能はインストールされないか、実行されません。デフォルトは `"*"` で、最大バージョンのチェックを無効にします。

    > [!CALLOUT]
    > [有効な Gecko バージョンのリスト](https://addons.mozilla.org/api/v5/applications/firefox/)を参照してください。

- `update_url`
  - : [拡張機能の更新マニフェスト](https://extensionworkshop.com/documentation/manage/updating-your-extension/)へのリンクです。リンクは "https" で始まる必要があります。このキーは、AMO 以外での拡張機能の更新を自身で管理する場合に使用します。

`gecko_android` サブキーは次のプロパティに対応しています。

- `strict_min_version`
  - : Android で対応する Gecko の最小バージョンです。拡張機能がインストールまたは実行される Android 版 Firefox のバージョンがこのバージョンより古い場合、拡張機能はインストールされないか、実行されません。指定しない場合、デフォルトは `gecko.strict_min_version` により決定されるバージョンです。このフィールドでは `"*"` は無効です。
- `strict_max_version`
  - : Android で対応する Gecko の最大バージョンです。拡張機能がインストールまたは実行される Firefox のバージョンがこのバージョンより新しい場合、拡張機能はインストールされないか、実行されません。デフォルトは `gecko.strict_max_version` により決定されるバージョンです。

バージョン範囲を指定せずに Android 版 Firefox に対応するには、`gecko_android` サブキーを空のオブジェクト、つまり `"gecko_android": {}` にする必要があります。指定しない場合、拡張機能はデスクトップ版 Firefox でのみ利用できます。

#### 拡張機能 ID の書式

拡張機能 ID は次のいずれかでなければなりません。

- [GUID](https://en.wikipedia.org/wiki/Universally_unique_identifier)
- メールアドレスのような形式の文字列: `extensionname@example.org` ただし、`@string` 形式の使用を推奨します。

後者の形式は生成や操作が簡単です。本当のメールアドレスをここで使用するとスパムを引き寄せる可能があります。

例:

```json
"id": "@extension-name.developer-name"
```

```json
"id": "{daf44bf7-a45e-4450-979c-91cf07434c3d}"
```

### Safari プロパティ

Safari はブラウザー固有の設定を `safari` サブキーに格納し、このサブキーには次のプロパティがあります。

- `strict_min_version`
  - : 対応する Safari の最小バージョンです。
- `strict_max_version`
  - : 対応する Safari の最大バージョンです。

### Chrome プロパティ

Chrome はこのキーを使用せず、拡張機能の `manifest.json` ファイルに存在する場合は無視します。

## 例

使用可能なキーをすべて含む例です。ほとんどの拡張機能では `strict_max_version` と `update_url` を省略することに注意してください。

```json
"browser_specific_settings": {
  "gecko": {
    "id": "@addon-example",
    "strict_min_version": "128.0",
    "strict_max_version": "159.*",
    "update_url": "https://example.com/updates.json"
  },
  "gecko_android": {
    "strict_min_version": "128.0",
    "strict_max_version": "159.*"
  },
  "safari": {
    "strict_min_version": "14",
    "strict_max_version": "26"
  }
}
```

## ブラウザーの互換性

{{Compat}}
