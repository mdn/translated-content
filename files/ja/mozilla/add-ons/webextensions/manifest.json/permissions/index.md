---
title: permissions
slug: Mozilla/Add-ons/WebExtensions/manifest.json/permissions
l10n:
  sourceCommit: 674fbb492c76a45adf433810f0f5737a0405bd9c
---

<table class="fullwidth-table standard-table">
  <tbody>
    <tr>
      <th scope="row">型</th>
      <td><code>Array</code></td>
    </tr>
    <tr>
      <th scope="row">必須</th>
      <td>いいえ</td>
    </tr>
    <tr>
      <th scope="row">マニフェストのバージョン</th>
      <td>2 またはそれ以降</td>
    </tr>
    <tr>
      <th scope="row">例</th>
      <td>
        <pre class="brush: json">
"permissions": [
  "webRequest"
]</pre
        >
      </td>
    </tr>
  </tbody>
</table>

拡張機能が特別な権限を必要とする場合は、`permissions` キーを使用します。このキーは文字列の配列で、それぞれが権限のリクエストです。

このキーを使用して権限をリクエストすると、ブラウザーはインストール時に、拡張機能が特定の権限をリクエストしていることをユーザーに通知し、権限を付与してもよいか確認を求める場合があります。ブラウザーによっては、インストール後にユーザーが拡張機能の権限を確認できるようにすることもあります。権限をリクエストするとユーザーが拡張機能をインストールしようとする意欲に影響する可能性があるため、慎重に検討する必要があります。例えば、不要な権限のリクエストは避け、拡張機能のストア説明で権限をリクエストする理由を説明してください。検討事項の詳細については、[適切な権限をリクエストする](https://extensionworkshop.com/documentation/develop/request-the-right-permissions/)の記事を参照してください。

権限リクエストのテストとプレビューについては、Extension Workshop サイトの[権限リクエストのテスト](https://extensionworkshop.com/documentation/develop/test-permission-requests/)を参照してください。

キーには以下の 3 種類の権限を含めることができます。

- ホスト権限（マニフェスト V2 のみ。マニフェスト V3 以降ではホスト権限は [`host_permissions`](/ja/docs/Mozilla/Add-ons/WebExtensions/manifest.json/host_permissions) マニフェストキーで指定します。）
- API 権限
- [`activeTab` 権限](/ja/docs/Mozilla/Add-ons/WebExtensions/activeTab_permission)

## ホスト権限

> [!NOTE]
> ホスト権限のリクエスト方法は、インストール時または実行時にリクエストするか、拡張機能が使用するマニフェストバージョンによって異なります。
>
> - マニフェスト V2:
>   - インストール時のリクエスト: この（`permissions`）マニフェストキーを使用します。
>   - 実行時のリクエスト: [`optional_permissions`](/ja/docs/Mozilla/Add-ons/WebExtensions/manifest.json/optional_permissions) マニフェストキーを使用します。
> - マニフェスト V3 以降:
>   - インストール時のリクエスト: [`host_permissions`](/ja/docs/Mozilla/Add-ons/WebExtensions/manifest.json/host_permissions) マニフェストキーを使用します。
>   - 実行時のリクエスト: [`optional_host_permissions`](/ja/docs/Mozilla/Add-ons/WebExtensions/manifest.json/optional_host_permissions) マニフェストキーを使用します。

ホスト権限は[マッチパターン](/ja/docs/Mozilla/Add-ons/WebExtensions/Match_patterns)として指定し、それぞれのパターンは拡張機能が追加の権限をリクエストする URL のグループを識別します。例えば、ホスト権限は `"*://developer.mozilla.org/*"` のようになります。

追加の権限には次のものがあります。

- オリジン間の制約なく、それらのオリジンに対して [XMLHttpRequest](/ja/docs/Web/API/XMLHttpRequest) と [fetch](/ja/docs/Web/API/Fetch_API) にアクセスする権限
  > [!NOTE]
  > Firefox のマニフェスト V2 拡張機能の場合のみ、コンテンツスクリプトからのリクエストも含まれます。
- "tabs" 権限なしに、{{WebExtAPIRef("tabs.Tab")}} オブジェクトの `url`、`title`、`favIconUrl` プロパティなどタブ固有のメタデータを読み取る権限
- [コンテンツスクリプトやスタイルを読み込む](/ja/docs/Mozilla/Add-ons/WebExtensions/Content_scripts#loading_content_scripts)ため、それらのオリジンから配信されるページにプログラムから挿入する権限
- これらのホストについて {{WebExtAPIRef("webRequest")}} API のイベントを受け取る権限
- `"cookies"` API 権限がある場合、{{WebExtAPIRef("cookies")}} API を使用してそのホストの Cookie にアクセスする権限
- ホストが完全修飾ドメインまたはワイルドカードで指定されている拡張機能ページで、トラッキング防止をバイパスする権限。ただし、コンテンツスクリプトでは完全修飾ドメインで指定されたホストだけトラッキング防止をバイパスできます。
- WebAuthn 資格情報を作成および取得する権限。詳細については、[ウェブ拡張機能で Web Authn API を使用する](/ja/docs/Mozilla/Add-ons/WebExtensions/Use_the_web_authn_api)を参照してください。

## API 権限

API 権限はキーワードとして指定し、それぞれのキーワードは拡張機能が使用する [WebExtension API](/ja/docs/Mozilla/Add-ons/WebExtensions/API) を示します。

特に断りがない限り、以下の権限はマニフェスト V2 以降で使用できます。

- `activeTab`
- `alarms`
- `background`
- `bookmarks`
- `browserSettings`
- `browsingData`
- `captivePortal`
- `clipboardRead`
- `clipboardWrite`
- `contentSettings`
- `contextMenus`
- `contextualIdentities`
- `cookies`
- `debugger`
- `declarativeNetRequest`
- `declarativeNetRequestFeedback`
- `declarativeNetRequestWithHostAccess`
- `devtools`（[`devtools_page`](/ja/docs/Mozilla/Add-ons/WebExtensions/manifest.json/devtools_page) マニフェストキーが存在するとこの権限が暗黙的に付与されます。）
- `dns`
- `downloads`
- `downloads.open`
- `find`
- `geolocation`
- `history`
- `identity`
- `idle`
- `management`
- `menus`
- `menus.overrideContext`
- `nativeMessaging`
- `notifications`
- `pageCapture`
- `pkcs11`
- `privacy`
- `publicSuffix`
- `proxy`
- `scripting`
- `search`
- `sessions`
- `storage`
- `tabGroups`
- `tabHide`
- `tabs`
- `theme`
- `topSites`
- `unlimitedStorage`
- `userScripts`（[`userScripts` 権限](/ja/docs/Mozilla/Add-ons/WebExtensions/API/userScripts#permissions)を参照）
- `webNavigation`
- `webRequest`
- `webRequestAuthProvider`（マニフェスト V3 以降）
- `webRequestBlocking`
- `webRequestFilterResponse`
- `webRequestFilterResponse.serviceWorkerScript`

ほとんどの場合、権限は API へのアクセスのみを付与しますが、以下の例外があります。

- `tabs` は、[ホスト権限](#ホスト権限)がなくても [`tabs` API の特権が必要な部分](/ja/docs/Mozilla/Add-ons/WebExtensions/API/tabs)へのアクセスを付与します。対象は `Tab.url`、`Tab.title`、`Tab.faviconUrl`です。
  - Firefox 85 以前では、{{WebExtAPIRef("tabs.query()")}} の `queryInfo` 引数に `url` を含める場合にも `tabs` が必要です。拡張機能は他の `tabs` API の部分を権限なしで使用できます。
  - Firefox 86 および Chrome 50 以降では、"tabs" 権限の代わりに一致する[ホスト権限](#ホスト権限)を使用できます。

- `webRequestBlocking` は、リクエストの変更やキャンセルに使用できる [`"blocking"` 引数](/ja/docs/Mozilla/Add-ons/WebExtensions/API/webRequest)の使用を可能にします。
- `downloads.open` は {{WebExtAPIRef("downloads.open()")}} API の使用を許可します。
- `tabHide` は {{WebExtAPIRef("tabs.hide()")}} API の使用を許可します。

## activeTab 権限

ユーザーが `activeTab` 権限を持つ拡張機能と対話すると、拡張機能は対話が発生したタブに対する追加の権限を付与されます。これにより、拡張機能はユーザーの要求に応じて現在のページに対して動作できますが、広範な[ホスト権限](#ホスト権限)はリクエストしません。

権限の付与方法、可能になる操作、アクセスが終了するタイミング、ブラウザー間の動作の違いについては、[`activeTab` 権限](/ja/docs/Mozilla/Add-ons/WebExtensions/activeTab_permission)の記事を参照してください。

## クリップボードのアクセス

拡張機能にクリップボードとやりとりできるようにする、 2 つの権限があります。

- `clipboardWrite`
  - : {{DOMxRef("Clipboard.write()")}}, {{DOMxRef("Clipboard.writeText()")}}, `document.execCommand("copy")`, `document.execCommand("cut")` を用いたクリップボードへの書き込み
- `clipboardRead`
  - : {{DOMxRef("Clipboard.read()")}}, {{DOMxRef("Clipboard.readText()")}}, `document.execCommand("paste")` を用いたクリップボードからの読み込み

これについての詳細は[クリップボードと相互作用する](/ja/docs/Mozilla/Add-ons/WebExtensions/Interact_with_the_clipboard)を見てください。

## 無制限ストレージ

`unlimitedStorage` 権限は次のことを可能にします。

- {{WebExtAPIRef("storage/local", "storage.local")}} API によって課されるクォータを超えること
- Firefox では、データベース作成時にブラウザーからユーザーに許可を求めずに、[「永続的な」IndexedDB データベース](/ja/docs/Web/API/IndexedDB_API)を作成すること

## 例

```json
"permissions": ["*://developer.mozilla.org/*"]
```

マニフェスト V2 の場合に限り、`developer.mozilla.org` 配下のページへの特権アクセスをリクエストします。

```json
"permissions": ["tabs"]
```

`tabs` API の特権が必要な部分へのアクセスをリクエストします。

```json
"permissions": ["*://developer.mozilla.org/*", "tabs"]
```

マニフェスト V2 の場合に限り、上記の両方の権限をリクエストします。

## ブラウザーの互換性

{{Compat}}
