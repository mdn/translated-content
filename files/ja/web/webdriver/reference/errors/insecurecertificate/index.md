---
title: "`insecure certificate` エラーコード"
short-title: insecure certificate
slug: Web/WebDriver/Reference/Errors/InsecureCertificate
l10n:
  sourceCommit: 421a9c26127cf11e33e72184b14656c9d406294d
---

**insecure certificate** エラーは、リモート制御されているブラウザーが何らかの証明書警告に遭遇したときに発生する [WebDriver エラー](/ja/docs/Web/WebDriver/Reference/Errors)です。通常、期限切れまたは無効な [TLS 証明書](/ja/docs/Glossary/TLS)を持つウェブサイトへの[移動](/ja/docs/Web/WebDriver/Reference/Commands/NavigateTo)が原因です。無効な証明書には、自己署名、失効済み、暗号学的に保護されていない証明書などがあります。

ウェブブラウザーは、サーバーとの通信が侵害される可能性があるため、壊れた証明書を持つドメインへのトラフィックを防止してブロックします。テスト環境であっても、証明書チェックを無効化するのではなく、証明書の問題を修正することを強く推奨します。

WebDriver は、セッション期間中の証明書チェックを無効化する [`acceptInsecureCerts` キャパビリティ](/ja/docs/Web/WebDriver/Reference/Capabilities/acceptInsecureCerts)を提供していますが、その使用は強く推奨されず、テスト環境の脆弱性につながると広く考えられていることを強調することが重要です。

## 例

Python クライアントを使用して自己署名 TLS 証明書を持つドメインに移動すると、次のようになります。

```python
from selenium import webdriver
from selenium.common import exceptions

session = webdriver.Firefox()
try:
    session.get("https://self-signed.badssl.com/")
except exceptions.InsecureCertificateException as e:
    print("Hit insecure cert on {}".format(session.current_url))
```

出力:

```plain
Hit an insecure cert on https://self-signed.badssl.com/
```

## 関連情報

- [Navigate To](/ja/docs/Web/WebDriver/Reference/Commands/NavigateTo)コマンド
- [キャパビリティ](/ja/docs/Web/WebDriver/Reference/Capabilities)
- [badssl.com](https://badssl.com/)
