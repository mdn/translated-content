---
title: Firefox 3.6 用プラグインの更新
slug: Mozilla/Firefox/Releases/3.6/Updating_plug-ins
l10n:
  sourceCommit: 1d3d0c10ebf5c8c55f75b9adce74d1e5001866c6
---

Gecko 1.9.2 では、特にプラグイン開発者に影響する変更がいくつかありました。この記事では、それらの変更の一覧を示します。

## インターフェイスの変更

`nsIPluginInstance` メソッドの `destroy()` は、元から何も行っていなかったため削除されました。

## Mac OS X 固有の変更

### CFM プラグインへの対応終了

Gecko 1.9.2 以降、旧式の CFM (Code Fragment Manager) バイナリーはプラグインでは対応しなくなりました。CFM プラグインは 2008 年 8 月から非推奨になっています。

### main() はエントリーポイントとして対応終了

2008 年 8 月、プラグイン開発者には `main()` がエントリーポイントとして対応しなくなることが通知されました。この変更は Gecko 1.9.2 に反映されています。プラグインは代わりに `NPN_GetEntryPoints()` を使用するよう更新する必要があります。

## 関連情報

- [Firefox 3.6 開発者向け情報](/ja/docs/Mozilla/Firefox/Releases/3.6)
