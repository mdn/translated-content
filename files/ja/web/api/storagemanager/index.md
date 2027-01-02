---
title: StorageManager
slug: Web/API/StorageManager
l10n:
  sourceCommit: 4de6f76bbfd76229db78ffb7d52cf6b4cb9f31f8
---

{{securecontext_header}}{{APIRef("Storage")}} {{AvailableInWorkers}}

**`StorageManager`** は[ストレージ API](/ja/docs/Web/API/Storage_API)のインターフェイスで、永続化の権限を管理し、使えるストレージ容量を推定するためのインターフェイスを提供します。{{domxref("navigator.storage")}} または {{domxref("WorkerNavigator.storage")}} を使用して、このインターフェイスへの参照を取得できます。

## インスタンスメソッド

- {{domxref("StorageManager.estimate()")}}
  - : オリジンの使用量とクォータ数を含むオブジェクトで解決する {{jsxref('Promise')}} を返します。
- {{domxref("StorageManager.getDirectory()")}}
  - : [オリジンプライベートファイルシステム](/ja/docs/Web/API/File_System_API/Origin_private_file_system)に保存されているディレクトリーとその中身へのアクセスを可能にする {{domxref("FileSystemDirectoryHandle")}} オブジェクトへの参照を取得します。{{jsxref('Promise')}} を返し、このプロミスは {{domxref("FileSystemDirectoryHandle")}} オブジェクトで履行されます。
- {{domxref("StorageManager.persist()")}}
  - : ユーザーエージェントがサイトのストレージを永続化できる場合に `true` で解決する {{jsxref('Promise')}} を返します。
- {{domxref("StorageManager.persisted()")}}
  - : サイトのストレージに永続化がすでに許可されている場合に `true` で解決する {{jsxref('Promise')}} を返します。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
