---
title: Origin-Agent-Cluster ヘッダー
short-title: Origin-Agent-Cluster
slug: Web/HTTP/Reference/Headers/Origin-Agent-Cluster
l10n:
  sourceCommit: 43bd841296433b2c1adb8fa9d819212f86b37358
---

HTTP の **`Origin-Agent-Cluster`** {{Glossary("response header", "レスポンスヘッダー")}}は、関連付けられた {{domxref("Document")}} を、オリジン単位の[エージェントクラスター](/ja/docs/Web/JavaScript/Reference/Execution_model#agent_clusters_and_memory_sharing)に入れるか、サイト単位のエージェントクラスターに入れるかを要求するために使われます。
有効にすると、その文書の評価に使われるオペレーティングシステムのリソース（例えばオペレーティングシステムのプロセス）は、同じ{{glossary("origin", "オリジン")}}の他の文書との間でのみ共有され、同一サイトでクロスオリジンの文書とは共有されません。

これにより、リソースを多く使う文書が、他のオリジンの文書のパフォーマンスを低下させる可能性が低くなります。

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">ヘッダー種別</th>
      <td>{{Glossary("Response header", "レスポンスヘッダー")}}</td>
    </tr>
  </tbody>
</table>

## 構文

```http
Origin-Agent-Cluster: <boolean>
```

### ディレクティブ

- `<boolean>`
  - : 要求するエージェントクラスターの範囲を示す、構造化された真偽値です。
    - `?1`
      - : 関連付けられた {{domxref("Document")}} を、オリジン単位のエージェントクラスターに入れるよう要求します。
    - `?0`
      - : サイト単位のエージェントクラスターを要求します。これにより、{{domxref("Document.domain")}} の設定による、クロスオリジンかつ同一サイトの通信が有効になります。

    ブラウザーは、既定値を `?0` から `?1` へ切り替えている途中です。

## 説明

現在のウェブブラウザーはマルチプロセスアーキテクチャを採用しており、異なるオリジンのページは、異なるオペレーティングシステムのプロセスで実行できます。これはパフォーマンスの面で重要です。リソースを多く使うページが、ユーザーが開いている他のページに与える影響が小さくなるためです。

しかし一般に、ブラウザーは{{glossary("site", "同一サイト")}}で{{glossary("origin", "クロスオリジン")}}のページを、異なるプロセスで実行することはできません。同一サイトでクロスオリジンの通信に依存する DOM API があるためです。例えば既定では、次の2つのオリジンのページは、同じオペレーティングシステムのリソースを共有します。

```plain
https://apples.example.org
https://oranges.example.org
```

`Origin-Agent-Cluster` ヘッダーを `?1` に設定すると、ページは、他のどのオリジンとも共有されない、このオリジン専用のリソースを割り当てるようブラウザーに要求できます。

ブラウザーはこの要求に応じる義務はありません。応じた場合、{{domxref("Window.originAgentCluster")}} プロパティは `true` を返し、そのウィンドウでは、同一サイトでクロスオリジンの通信に依存する次のことが、どれもできなくなります。

- {{domxref("Document.domain")}} を設定する。
- {{domxref("Window.postMessage()", "postMessage()")}} を使って、[`WebAssembly.Module`](/ja/docs/WebAssembly/Reference/JavaScript_interface/Module) オブジェクトを、同一サイトでクロスオリジンの他のページへ送信する。
- {{jsxref("SharedArrayBuffer")}} オブジェクトや [`WebAssembly.Memory`](/ja/docs/WebAssembly/Reference/JavaScript_interface/Memory) オブジェクトを、同一サイトでクロスオリジンの他のページへ送信する。

オリジン単位のエージェントクラスターを、セキュリティ機能とみなすべきではありません。ブラウザーはさまざまな理由で要求を無視したり、メモリー保護を提供しない方法（例えば、別々のプロセスではなく別々のスレッドを使う方法）で実装したりする場合があります。この機能はむしろ、このオリジンに専用のリソースを割り当てるとユーザー体験が向上する、というヒントです。

例えば、あるオリジンのページに、同一サイトでクロスオリジンの iframe が埋め込まれていて、その中でリソースを多く使うゲームが実行されているとします。iframe 内の文書に `Origin-Agent-Cluster` を設定すると、ゲームがメインページに影響するのを防げます。

ブラウザーは、あるオリジンのすべてのページが、オリジン単位であるか、そうでないかのどちらかになるようにします。つまり、次のようになります。

- あるオリジンの最初のページがヘッダーを `?0` に設定してサイト単位になった場合、そのオリジンの他のページは、たとえヘッダーを設定しても、オリジン単位にはなりません。
- あるオリジンの最初のページがヘッダーを `?1` に設定してオリジン単位になった場合、そのオリジンのすべてのページは、要求するかどうかにかかわらず、オリジン単位になります。

このような予測しにくい状況を避けるため、このヘッダーは、あるオリジンのすべてのページに設定するか、どれにも設定しないか、どちらかにすべきです。

## 例

### オリジン単位を要求する

既定値が `?0`（従来の動作）のブラウザーのバージョンでは、次の設定だけが意味を持ちます。

```http
Origin-Agent-Cluster: ?1
```

### サイト単位を要求する

既定値が `?1`（新しい動作）のブラウザーのバージョンでは、次の設定だけが意味を持ちます。

```http
Origin-Agent-Cluster: ?0
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("Window.originAgentCluster")}}
- _JavaScript の実行モデル_ の[エージェントクラスターとメモリー共有](/ja/docs/Web/JavaScript/Reference/Execution_model#agent_clusters_and_memory_sharing)
- [Origin-Agent-Cluster ヘッダーによるパフォーマンスの分離の要求](https://web.dev/articles/origin-agent-cluster)（web.dev）
