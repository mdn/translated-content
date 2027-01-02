---
title: default_locale
slug: Mozilla/Add-ons/WebExtensions/manifest.json/default_locale
l10n:
  sourceCommit: 19337ada99ac76020b6d16fbc979056cd4d3f117
---

<table class="fullwidth-table standard-table">
  <tbody>
    <tr>
      <th scope="row">型</th>
      <td><code>String</code></td>
    </tr>
    <tr>
      <th scope="row">必須</th>
      <td>
        条件による。<code>_locales</code> サブディレクトリーがある場合は必要で、そうでない場合は不要。
      </td>
    </tr>
    <tr>
      <th scope="row">例</th>
      <td><pre class="brush: json">"default_locale": "en"</pre></td>
    </tr>
  </tbody>
</table>

このキーは拡張機能が `_locales` ディレクトリーを含んでいる場合は必要で、そうでない場合は不要です。これは `_locales` のサブディレクトリーを識別し、このサブディレクトリーは拡張機能のデフォルトのローカライズ文字列を国際化システムが検索する場所です。

詳細については[国際化](/ja/docs/Mozilla/Add-ons/WebExtensions/Internationalization)をご覧ください。

## 例

```json
"default_locale": "en"
```

## ブラウザーの互換性

{{Compat}}
