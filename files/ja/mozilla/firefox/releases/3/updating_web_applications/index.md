---
title: Firefox 3 向けウェブアプリケーションの更新
slug: Mozilla/Firefox/Releases/3/Updating_web_applications
l10n:
  sourceCommit: ca26363fcc6fc861103d40ac0205e5c5b79eb2fa
---

次期 Firefox 3 には、ウェブサイトやウェブアプリケーションに影響する可能性のある変更がいくつかあるほか、活用できる新機能も追加されます。この記事は、Firefox 3 を最大限に活用できるようコンテンツを更新する際の出発点になります。

## DOM の変更

外部文書のノードを現在の文書に挿入する前に、[`document.importNode()`](/ja/docs/Web/API/Document/importNode) を使って複製するか、[`document.adoptNode()`](/ja/docs/Web/API/Document/adoptNode) を使って取り込んでください。[`Node.ownerDocument`](/ja/docs/Web/API/Node/ownerDocument) に関する問題について詳しくは、[W3C DOM FAQ](https://www.w3.org/DOM/faq.html#ownerdoc)<sup>(英語)</sup>を参照してください。

Firefox は現在このルールを強制していません（Firefox 3 の開発中には一時期強制していましたが、このルールを強制すると多くのサイトで問題が起きるためです）。将来の互換性を高めるため、ウェブ開発者にはコードを修正してこのルールに従うことを推奨します。

## HTML の変更

### 文字セット継承に対する変更

Firefox 3 では、フレームや `<iframe>` 要素が親の文字セットを継承できてしまうセキュリティ上のバグが修正されました。これにより、場合によっては問題が起こる可能性があります。フレームが親の文字セットを継承できるのは、フレームと親がともに同じサーバーから読み込まれた場合に限られます。他のサーバーから読み込まれたフレームが親と同じ文字セットを継承することを前提としている場合は、フレームの HTML を更新して文字セットを明示してください。

### SCRIPT 要素に対する変更

HTML 4 文書の `text/html` 内では、`<script>` 要素の間に内容がない場合でも、終了タグ `</script>` が必要になりました。以前のバージョンの Firefox では、次のように記述できました。

```html
<script … />
```

実際に HTML である場合、マークアップは HTML 仕様に従い、次のように終了タグで閉じる必要があります。

```html
<script …></script>
```

これにより、互換性とセキュリティの両方が向上します。

## CSS の変更

### `em`、`ex` 単位に基づく `font-size` の変更

以前は、`em` 単位または `ex` 単位で指定した `font-size` の値が、ユーザーの最小フォントサイズ設定の影響を受けていました。例えば、最小フォントサイズ設定によってフォントが大きく表示されると、そのフォントサイズを基準とする `em` 単位や `ex` 単位もそれに応じて大きくなっていました。これは、パーセントで指定したフォントサイズの動作と一貫しませんでした。

`em` 単位または `ex` 単位で指定した `font-size` の値は、ユーザーの最小フォントサイズの影響を受けない「意図されたフォントサイズ」に基づくようになりました。つまり、フォントサイズは常にデザイナーの意図に従って計算され、その後で最小フォントサイズに合わせて調整されます。

[Firefox バグ 434718](https://bugzil.la/434718) を参照してください。特に、デモ用の [添付ファイル 322943](https://bug434718.bmoattachments.org/attachment.cgi?id=322943) はバグテンプレートの対象ではありません。このリンクは Bugzilla のバグではなく添付ファイルを指しているため、添付ファイル番号をバグ番号として使うと誤りになります。違いを見るには、最小フォントサイズを 6 以上に設定してください。Firefox 2 では、`em` 単位の `font-size` が最小フォントサイズの影響を受けて「跳ね返る」ため、2 つのボックスのカスケードの動作が異なります。

## セキュリティに関する変更

### クロームへのアクセス

Firefox のこれまでのバージョンでは、ウェブページは `chrome://` プロトコルを使ってクロームからスクリプトや画像を読み込むことが可能でした。特に、このような仕様によって、アドオンがインストールされているかどうかをサイトが判別することが可能でした。これは、ブラウザーにセキュリティ機能を追加するアドオンを回避して、ユーザーのセキュリティを侵害するのに利用される恐れがありました。

Firefox 3 では、ウェブコンテンツは `chrome://browser/` および `chrome://toolkit/` 以下の項目にのみアクセスできます。これらのファイルはウェブコンテンツからアクセスできるよう意図されたものです。それ以外の chrome コンテンツには、ウェブからアクセスできなくなりました。

ただし、拡張機能のコンテンツをウェブからアクセス可能にする方法があります。例えば、`chrome.manifest` ファイルに次のような特別なフラグを指定します。

```plain
content my-package location/ contentaccessible=yes
```

このフラグが必要になることはまれですが、必要な場合に利用できます。このように拡張機能で `contentaccessible` フラグを使うと潜在的なセキュリティリスクとなるため、Firefox がユーザーに警告することがあります。

> [!NOTE]
> Firefox 2 では `contentaccessible` フラグが認識されず、フラグを含む行全体が無視されます。そのため、Firefox 2 と Firefox 3 の両方に対応するアドオンを作る場合は、次のように記述してください。
>
> ```bash
> content my-package location/
> content my-package location/ contentaccessible=yes
>
> ```

### ファイルアップロードフィールド

Firefox のこれまでのバージョンでは、ユーザーがファイルをアップロードするために送信する際、そのファイルのフルパスがウェブアプリケーションに公開されてしまう場合がありました。このプライバシーの懸念は、Firefox 3 で、ファイル名のみをウェブアプリケーションに公開するよう仕様を変更することで解決されました。

### フレーム内でのリモート JAR の使用

他のドメインから読み込んだ JAR ファイル内のコードは、フレーム内で使用できなくなりました。これにより、[潜在的な攻撃経路](https://www.mozilla.org/en-US/security/advisories/mfsa2008-23/)<sup>(英語)</sup>を軽減できます。

### file: URI の同一オリジンポリシーの変更

file: URI の同一オリジンポリシーが Firefox 3 で変更されました。これはコンテンツに影響する可能性があります。詳しくは [file: URI の同一オリジンポリシー](/ja/docs/Web/Security/Defenses/Same-origin_policy#file_origins)を参照してください。

## JavaScript の変更

Firefox 3 は [JavaScript 1.8](https://web.archive.org/web/20210224081539/https://developer.mozilla.org/en-US/docs/Archive/Web/JavaScript/New_in_JavaScript/1.8)<sup>(英語)</sup> に対応しています。ウェブサイトやウェブアプリケーションの更新が必要になる可能性がある重要な変更点として、廃止された標準外の `Script` オブジェクトに対応しなくなりました。これは `<script>` 要素ではなく、標準化されたことのない JavaScript オブジェクトです。おそらく使用したことはないでしょうから、通常は対応する必要はありません。

## 関連情報

- [Firefox 3 開発者向けリリースノート](/ja/docs/Mozilla/Firefox/Releases/3)
- [JavaScript 1.8 の新機能](https://web.archive.org/web/20210224081539/https://developer.mozilla.org/en-US/docs/Archive/Web/JavaScript/New_in_JavaScript/1.8)<sup>(英語)</sup>
- [Firefox 3 向け拡張機能の更新](/ja/docs/Mozilla/Firefox/Releases/3/Updating_extensions)
