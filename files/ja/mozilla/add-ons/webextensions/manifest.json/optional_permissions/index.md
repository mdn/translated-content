---
title: optional_permissions
slug: Mozilla/Add-ons/WebExtensions/manifest.json/optional_permissions
l10n:
  sourceCommit: e21e38d7e664b58b5ff6f050dc4f43e247d98d11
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
"optional_permissions": [
  "webRequest"
]</pre>
      </td>
    </tr>
  </tbody>
</table>

`optional_permissions` キーを使用して、拡張機能のインストール後に実行時に要求する権限を列挙します。

[`permissions`](/ja/docs/Mozilla/Add-ons/WebExtensions/manifest.json/permissions) キーは、拡張機能のインストール前に必要な権限を列挙します。これに対して、`optional_permissions` は、インストール時には必要ないがインストール後に要求できる権限を列挙します。権限を要求するには、{{webextapiref("permissions.request()")}} API を使用します。権限を要求すると、要求した権限がすべて暗黙的に許可されない限り、ユーザーに拡張機能への権限の付与を求めるダイアログが表示されます。

ユーザーが権限を付与する可能性を高めるための実行時権限リクエストの設計については、[実行時に権限を要求する](https://extensionworkshop.com/documentation/develop/request-the-right-permissions/#request_permissions_at_runtime)<sup>(英語)</sup>を参照してください。

> [!NOTE]
> ユーザーは [Firefox アドオンマネージャーからオプション権限を管理](https://support.mozilla.org/en-US/kb/manage-optional-permissions-extensions)できます。オプション権限を使用する拡張機能は、ユーザーが付与した権限を {{webextapiref("permissions.getAll()")}} で確認し、{{webextapiref("permissions.onAdded")}} と {{webextapiref("permissions.onRemoved")}} を監視することで、ユーザーが権限を付与または取り消したタイミングを把握できます。

このキーには、ホスト権限と API 権限を含めることができます。

## ホスト権限

ホスト権限は、[照合パターン](/ja/docs/Mozilla/Add-ons/WebExtensions/Match_patterns)を使用して指定します。これは、[`permissions`](/ja/docs/Mozilla/Add-ons/WebExtensions/manifest.json/permissions#host_permissions) キーで指定するホスト権限と同じです。

> [!NOTE]
> マニフェストバージョン 3 以降では、オプションホスト権限は [`optional_host_permissions`](/ja/docs/Mozilla/Add-ons/WebExtensions/manifest.json/optional_host_permissions) マニフェストキーを使用して指定する必要があります。
>
> Firefox ではリリース 128 で `optional_host_permissions` を導入しました。詳細については [bug 1766026](https://bugzil.la/1766026) を参照してください。Firefox ではオプションホストを指定するための `optional_permissions` の継続使用が許可されていますが、サポートは[非推奨](https://bugzil.la/1897580)です。そのため、`optional_host_permissions` の使用が推奨されます。
>
> Chrome（マニフェストバージョン 3）では、`optional_permissions` でオプションホストを指定できず、`optional_host_permissions` を使用する必要があります。

## API 権限

オプション API 権限は次のとおりです。

- [`activeTab`](/ja/docs/Mozilla/Add-ons/WebExtensions/activeTab_permission)
- `background`
- `bookmarks`
- `browserSettings`
- `browsingData`
- `clipboardRead`
- `clipboardWrite`
- `contentSettings`
- `contextMenus`
- `cookies`
- `debugger`
- `declarativeNetRequest`
- `declarativeNetRequestFeedback`
- `declarativeNetRequestWithHostAccess`
- `devtools`
- `downloads`
- `downloads.open`
- `find`
- `geolocation`
- `history`
- `idle`
- `management`
- `nativeMessaging`
- `notifications`
- `pageCapture`
- `pkcs11`
- `privacy`
- `proxy`
- `publicSuffix`
- `scripting`
- `search`
- `sessions`
- `tabHide`
- `tabGroups`
- `tabs`
- `topSites`
- `userScripts` ([オプション専用権限](#オプション専用権限))
- `webNavigation`
- `webRequest`
- `webRequestBlocking`
- `webRequestFilterResponse`
- `webRequestFilterResponse.serviceWorkerScript`

ブラウザー固有の対応状況については互換性テーブルを確認してください。

次のオプション権限は、ユーザーへのプロンプトなしで暗黙的に付与されます。

- `activeTab`
- `cookies`
- `idle`
- `publicSuffix`
- `tabGroups`
- `webRequest`
- `webRequestBlocking`
- `webRequestFilterResponse`
- `webRequestFilterResponse.serviceWorkerScript`

### オプション専用権限

オプション権限は一般に [`permissions`](/ja/docs/Mozilla/Add-ons/WebExtensions/manifest.json/permissions#api_permissions) キーで使用できるため、インストール時に要求できます。しかし、一部のブラウザーではオプション専用権限という概念に対応しており、オプション専用権限は実行時にのみ要求できます。例えば Firefox では、ユーザーが[拡張機能のオプションページ](/ja/docs/Mozilla/Add-ons/WebExtensions/user_interface/Options_pages)から、または {{webextapiref("permissions.request()")}} を使用して、オプション専用権限を付与できます。オプション専用権限は、{{webextapiref("permissions.request()")}} API を使用して個別かつ単独で要求する必要があります。

オプション専用 API 権限は次のとおりです。

- `userScripts` ([`userScripts` 権限](/ja/docs/Mozilla/Add-ons/WebExtensions/API/userScripts#permissions))

## 例

```json
 "optional_permissions": ["*://developer.mozilla.org/*"]
```

マニフェストバージョン 2 の場合に限り、拡張機能に developer.mozilla.org 配下のページへの特権アクセスを要求できるようにします。

```json
  "optional_permissions": ["tabs"]
```

拡張機能に `tabs` API の特権的な部分へのアクセスを要求できるようにします。

```json
  "optional_permissions": ["*://developer.mozilla.org/*", "tabs"]
```

マニフェストバージョン 2 の場合に限り、拡張機能に上記の両方を要求できるようにします。

## ブラウザーの互換性

{{Compat}}
