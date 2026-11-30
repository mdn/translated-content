---
title: 外部スペルチェッカーの使用
slug: Mozilla/Firefox/Releases/3/Using_an_external_spell_checker
l10n:
  sourceCommit: ce12c10364f35c64184dec44be85537b7e10d91f
---

Firefox 3 (Thunderbird 3、SeaMonkey 2 も同様) から、拡張機能を使って外部スペルチェッカーをインストールできるようになりました。

この記事は、組み込みの Hunspell スペルチェッカーに辞書を追加する拡張機能を対象としていません。

スペルチェッカー拡張機能の[例](https://sourceforge.net/projects/voikko/)は、[Voikko プロジェクト](https://voikko.puimula.org/)の一部として公開されています。

## スペルチェッカー対応の実装

スペルチェッカーを実装するには、次の手順が必要です。

1. `mozISpellCheckingEngine` から派生したクラスを実装します。このクラスでは、必要な機能を実装するか、外部スペルチェッカーにアクセスします。
2. スペルチェッカーが対応する辞書の一覧を返す `mozISpellCheckingEngine.getDictionaryList()` メソッドを、`mozISpellCheckingEngine` インターフェイスに実装します。
3. 拡張機能には登録コールバックも用意する必要があります。登録コールバックでは、`nsICategoryManager` を使って、スペルチェック機能を実装するクラスのコントラクト ID と同じ名前の項目を、`spell-check-engine` カテゴリーに登録します。
4. 拡張機能には登録解除コールバックも用意し、カテゴリーの項目を削除するようにします。

カテゴリー項目の値は任意に設定できます。例えば、拡張機能がスペルチェックに使用する共有ライブラリーへのパスを記録し、拡張機能の他のコンポーネントから簡単に見つけられるようにできます。

## スペルチェック辞書の優先順位

スペルチェック拡張機能が提供する辞書は、組み込み辞書より優先されます。同じ言語の辞書を複数の拡張機能が提供する場合、最初に見つかった辞書が使用されます。
