---
title: アドオンバー
slug: Mozilla/Firefox/Releases/4/The_add-on_bar
l10n:
  sourceCommit: 1d3d0c10ebf5c8c55f75b9adce74d1e5001866c6
---

Firefox 4では、ブラウザーウィンドウの下部に新しいツールバーを追加するため、ウィンドウの下部にあるステータスバーが削除されました。この新しいツールバーは、ID が "addon-bar" の標準の XUL `<toolbar>` です。アドオンはこのバーにコンテンツを挿入でき、ユーザーはツールバーのカスタマイズ時にボタンをアドオンバーへドラッグすることができます。これがアドオンバーと旧ステータスバーの主な違いです。標準のツールバーなので、任意の XUL 要素をアドオンバーに配置できます。

> [!NOTE]
> 当面の間、ステータスバーを存在するものとして期待するアドオンが動作するよう、ステータスバーのシムが用意されています。

## アドオンバーに要素を追加する

アドオンバーは、ID が "addon-bar" の XUL ツールバーです。次のコードは、最近使用されたウィンドウを探し、XUL の `<label>` 要素を使用して "Hello world!" のテキストを表示する新しいアイテムをアドオンバーに追加します。

```js
// 最近使用されたウィンドウを探す

var mediator = Components.classes[
  "@mozilla.org/appshell/window-mediator;1"
].getService(Components.interfaces.nsIWindowMediator);
var doc = mediator.getMostRecentWindow("navigator:browser").document;

// そのウィンドウのアドオンバーを取得する
var addonBar = doc.getElementById("addon-bar");

// 新しいツールバーアイテムを構築する
var newItem = doc.createElement("toolbaritem");
var itemLabel = doc.createElement("label");

// アイテムをツールバーに追加し、テキストラベルを設定する
newItem.appendChild(itemLabel);
addonBar.appendChild(newItem);
itemLabel.value = "Hello world!";
```

ボタンを一度だけ追加するには、初回実行かどうかを確認する論理値プリファレンスを作成します。[例](https://stackoverflow.com/questions/4978188/how-do-i-detect-a-first-run-in-firefox-a-addon/4978512#4978512)を参照してください。

```js
var firstRun = Services.prefs.getBoolPref("extensions.YOUREXT.firstRun");

var curVersion = "0.0.0";

if (firstRun) {
  Services.prefs.setBoolPref("extensions.YOUREXT.firstRun", false);
  Services.prefs.setCharPref("extensions.YOUREXT.installedVersion", curVersion);
  /* 初回実行時のコード */
} else {
  try {
    var installedVersion = Services.prefs.getCharPref(
      "extensions.YOUREXT.installedVersion",
    );
    if (curVersion > installedVersion) {
      Services.prefs.setCharPref(
        "extensions.YOUREXT.installedVersion",
        curVersion,
      );
      /* アップグレード時のコード */
    }
  } catch (ex) {
    /* 再インストール時のコード */
  }
}
```

## Firefox の各バージョンでオーバーレイを使用する方法

Firefox 3.6以前との互換性を保ちながらアドオンバーのサポートを追加するには、2 つのオーバーレイを使用する必要があります。[chrome.manifest](https://web.archive.org/web/20191029205045/https://developer.mozilla.org/en-US/docs/Mozilla/Chrome_Registration)<sup>(英語)</sup> ファイルでは、[マニフェストフラグ](https://web.archive.org/web/20191029205045/https://developer.mozilla.org/en-US/docs/Mozilla/Chrome_Registration#Manifest_Flags)<sup>(英語)</sup>を使用して、Firefox のバージョンごとに使用するファイルを指定できます。

```plain
overlay chrome://browser/content/browser.xul chrome://myaddon/content/myaddon/overlay-old.xul application={ec8030f7-c20a-464f-9b0e-13a3a9e97384} appversion<4.0
overlay chrome://browser/content/browser.xul chrome://myaddon/content/myaddon/overlay.xul application={ec8030f7-c20a-464f-9b0e-13a3a9e97384} appversion>=4.0
```

注記: appversion は 2 桁以上の長さで指定する必要があります。そうしないと、Gecko 1.8.0.13 および 1.8.1.5 より前のバージョンでは動作しません。

### デフォルトでボタンを追加する

参照: [デフォルトでボタンを追加する](https://web.archive.org/web/20191010115941/https://developer.mozilla.org/en-US/docs/Archive/Add-ons/Code_snippets/Toolbar#Adding_button_by_default)<sup>(英語)</sup>

## 外観上の違い

- ブラウザーがステータス情報にバー領域の大部分を占有しなくなるため、アドオンが使用できる領域全体が利用可能になります。
- アドオンバーは既定では空であり、非表示になっています。ユーザーが明示的に表示する必要があります。
- 再起動不要のアドオンがアドオンバーへ直接インストールされ、バーがすでに表示されていない場合、バーは自動的に表示されます。
- 再起動不要のアドオンをアンインストールしたことによりアドオンバー内のアイテム数がゼロになった場合、バーは自動的に非表示になります。

## 関連情報

- [Firefox 4 アドオンバー開発者向け情報](https://web.archive.org/web/20110129042912/https://mike.kaply.com/2011/01/25/the-firefox-4-add-on-bar-for-developers) (Mike Kaply)
