---
title: "Navigator: install() メソッド"
short-title: install()
slug: Web/API/Navigator/install
l10n:
  sourceCommit: 832482e02d94d0a0fa864620c922366c09522ae1
---

{{APIRef("HTML DOM")}}{{SeeCompatTable}}

**`navigator.install()`** メソッドは、インストール可能な場合に、ブラウザーに[プログレッシブウェブアプリ (PWA)](/ja/docs/Glossary/Progressive_web_apps) のインストールを指示します。対象は、メソッドを呼び出したアプリ、同じオリジンまたは別のオリジン上の別の場所にあるアプリです。

## 構文

```js-nolint
install()
install(options)
```

### 引数

- `options` {{optional_inline}}
  - : オプションオブジェクトです。省略した場合、ブラウザーは現在の文書を PWA としてインストールしようとします。このオブジェクトには、次のプロパティを指定できます。
    - `manifest`
      - : インストールする PWA の[ウェブアプリマニフェスト](/ja/docs/Web/Progressive_web_apps/Manifest)を指す URL に等しい文字列です。
    - `manifestId` {{optional_inline}}
      - : インストールする PWA の ID を表す URL に等しい文字列です。`manifest` のマニフェストに有効な [`id`](/ja/docs/Web/Progressive_web_apps/Manifest/Reference/id)フィールドが含まれている場合、省略できます。

### 返値

インストールに成功した場合、空のオブジェクトで履行されるプロミスです。

### 例外

プロミスは、次の例外で拒否されることがあります。

- `AbortError` {{domxref("DOMException")}}
  - : ユーザーまたはユーザーエージェントによってインストールが中止されました。
- `DataError` {{domxref("DOMException")}}
  - : 指定されたデータが不十分だったため、インストールに失敗しました。例えば、マニフェストが正しく作成されていない場合や、メソッド呼び出しまたはマニフェストで `manifestId` が指定されていない場合です。
- {{jsxref("TypeError")}}
  - : 次の場合に発生します。

    - `options` オブジェクトが指定されているが、`manifest` プロパティが省略されている場合。
    - `manifest` または `manifestId` の値が不正または空である場合。

次の例外は、同期的に発生することがあります。

- `InvalidStateError` {{domxref("DOMException")}}
  - : 埋め込まれた `<iframe>` 内、またはプリレンダリング中に `install()` メソッドが呼び出されました。
- `NotAllowedError` {{domxref("DOMException")}}
  - : 一時的な活性化がない状態で `install()` メソッドが呼び出されました。
- `SecurityError` {{domxref("DOMException")}}
  - : Permissions Policy またはサンドボックスの制約により、`install()` メソッドが許可されませんでした。

## 解説

`install()` 関数は、開発者がユーザーの端末に[プログレッシブウェブアプリ (PWA)](/ja/docs/Glossary/Progressive_web_apps) をインストールする {{htmlelement("button")}} またはその他のコントロールをプログラム的に作成する方法を提供します。アプリは基本的な PWA の[インストール可能性](/ja/docs/Web/Progressive_web_apps/Guides/Making_PWAs_installable#インストール可能性)基準を満たす必要があります。

これはブラウザー内蔵のインストール機能と同じインストール確認ダイアログを使用しますが、いくつかの利点があります。開発者は、対応ブラウザー間で一貫性のあるインストール操作を作成できるほか、実装場所の柔軟性が高まり、発見しやすくなります。

> [!NOTE]
> 同等の HTML 要素として {{htmlelement("install")}} があり、このようなインストールボタンを宣言的に作成する仕組みを提供します。

> [!NOTE]
> {{htmlelement("iframe")}} 要素内で実行されるコードは、`Navigator.install()` を使用できません。

### 使用コンテキスト

`install()` が役立つ明確に異なる使用コンテキストは 3 つあります。

1. **同一オリジンでのインストール: 現在のサイトをインストール**。閲覧中の現在のサイトを PWA としてインストールできるようにするだけの場合、ユーザー操作イベント内で `options` オブジェクトを指定せずに `install()` メソッドを呼び出せます。ブラウザーは、[`<link rel="manifest">`](/ja/docs/Web/HTML/Reference/Attributes/rel/manifest) 要素を介してアプリのマニフェストを検索します。

   ```js
   installBtn.addEventListener("click", () => {
     navigator.install();
   });
   ```

2. **同一オリジンでのインストール: ランディングページから複数のアプリをインストール**。別々のサブディレクトリーに複数の PWA があるサイトでは、インストールする各アプリのマニフェストを示す異なる `manifest` オプションを指定して `install()` を呼び出す複数のインストールボタンを、サイトのホームページに記載できます。

   ```js
   installBtn1.addEventListener("click", () => {
     navigator.install({
       manifest: "https://example.com/app1/manifest.json",
     });
   });

   installBtn2.addEventListener("click", () => {
     navigator.install({
       manifest: "https://example.com/app2/manifest.json",
     });
   });

   installBtn3.addEventListener("click", () => {
     navigator.install({
       manifest: "https://example.com/app3/manifest.json",
     });
   });
   ```

3. **オリジンをまたぐインストール: サードパーティのアプリストア**。サードパーティのアプリカタログは、アプリのマニフェストを指定することで、希望する任意のアプリをワンクリックでインストールできるようにできます。

   ```js
   installBtn1.addEventListener("click", () => {
     navigator.install({
       manifest: "https://example1.com/app/manifest.json",
     });
   });

   installBtn2.addEventListener("click", () => {
     navigator.install({
       manifest: "https://example2.com/app/manifest.json",
     });
   });
   ```

`manifest` および `manifestId` の値には、絶対 URL または相対 URL を指定できます。相対 URL を指定した場合、現在の文書のベース URL を基準に解決されます。

`install()` 呼び出しに `manifest` が含まれる場合、権限フローは異なります。個々のアプリのインストールをユーザーに確認するだけでなく、現在のサイトがアプリをインストールする権限を付与するかどうかも確認されます。この仕組みの権限機能は `web-app-installation` であり、[権限 API](/ja/docs/Web/API/Permissions_API)を使用してプログラムから監視できます。

### `manifestId` の記載

アプリをインストールするには、アプリの識別情報を表すマニフェスト ID が必要です。前述の例では、アプリのマニフェストに [`id`](/ja/docs/Web/Progressive_web_apps/Manifest/Reference/id)フィールドが指定されていることを想定しています。これはベストプラクティスです。[`id` メンバー](/ja/docs/Web/Progressive_web_apps/Manifest/Reference/id)を参照してください。ブラウザーはマニフェストから ID を検索するため、`install()` 呼び出しに `manifestId` プロパティは必須ではありません。

マニフェストに `id` フィールドが含まれていない場合、ブラウザーはマニフェストの [`start_url`](/ja/docs/Web/Progressive_web_apps/Manifest/Reference/start_url)を ID として使用しますが、`install()` メソッドの `manifestId` プロパティにも指定する必要があります。これがアプリの ID と一致しない場合、インストールは `DataError` で失敗します。

例:

```js
installBtn.addEventListener("click", () => {
  navigator.install({
    manifest: "https://example.com/app1/manifest.json",
    manifestId: "https://example1.com/app/index.html",
  });
});
```

## セキュリティ上の注意事項

`Navigator.install()` メソッドは[保護されたコンテキスト](/ja/docs/Web/Security/Defenses/Secure_Contexts) (HTTPS) に制限されており、ユーザーが最近ページを操作している必要があります（[一時的なユーザー操作の活性化](/ja/docs/Web/Security/Defenses/User_activation)が必要です）。

API へのアクセスは、{{httpheader("Permissions-Policy/web-app-installation", "web-app-installation")}} の {{httpheader("Permissions-Policy")}} ディレクティブでも制御します。{{htmlelement("iframe")}} 要素内で実行されるコードは `install()` を使用できないため、このポリシーディレクティブの唯一の用途は、値を `()` に設定して自身の文書が `install()` を使用することをブロックすることです。

さらに、オプションオブジェクトを指定して `Navigator.install()` を呼び出す場合、現在のサイトにアプリをインストールする権限を付与するようユーザーに確認します。現在のユーザー権限の状態は、[権限 API](/ja/docs/Web/API/Permissions_API)を介して照会できます（機能名は `web-app-installation`）。

## 例

完全なデモについては、次を参照してください。

- [`install()` で現在のアプリをインストールする](https://mdn.github.io/pwa-examples/install-demos/install-method-app/)（[ソースコード](https://github.com/mdn/pwa-examples/tree/main/install-demos/install-method-app)）
- [`install()` でカタログページから複数のアプリをインストールする](https://mdn.github.io/pwa-examples/install-demos/install-method-catalog/)（[ソースコード](https://github.com/mdn/pwa-examples/tree/main/install-demos/install-method-catalog)）

### 現在の文書をインストール

現在の文書を PWA としてインストールするには、ウェブマニフェストに [`id`](/ja/docs/Web/Progressive_web_apps/Manifest/Reference/id)フィールドが指定されている場合に、ユーザー操作イベント内で `options` オブジェクトを指定せずに `install()` メソッドを呼び出せます。ブラウザーは、[`<link rel="manifest">`](/ja/docs/Web/HTML/Reference/Attributes/rel/manifest)要素を介してアプリのマニフェストを検索します。

```js
installBtn.addEventListener("click", () => {
  navigator.install();
});
```

### 異なる文書をインストール

サードパーティのアプリカタログは、`install()` 関数の `manifest` プロパティでアプリのマニフェストを指定することで、希望する任意のアプリをワンクリックでインストールできるようにできます。

```js
installBtn1.addEventListener("click", () => {
  navigator.install({
    manifest: "https://example1.com/app/manifest.json",
  });
});

installBtn2.addEventListener("click", () => {
  navigator.install({
    manifest: "https://example2.com/app/manifest.json",
  });
});
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{htmlelement("install")}}
- {{httpheader("Permissions-Policy/web-app-installation", "web-app-installation")}} [権限ポリシー](/ja/docs/Web/HTTP/Guides/Permissions_Policy)
- [権限 API](/ja/docs/Web/API/Permissions_API)
- [PWA からインストールを起動する](/ja/docs/Web/Progressive_web_apps/How_to/Trigger_install_prompt)
- [PWA をインストール可能にする](/ja/docs/Web/Progressive_web_apps/Guides/Making_PWAs_installable)
- [ウェブアプリのインストールとアンインストール](/ja/docs/Web/Progressive_web_apps/Guides/Installing)
