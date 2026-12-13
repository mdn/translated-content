---
title: General header (一般ヘッダー)
slug: Glossary/General_header
l10n:
  sourceCommit: 2547f622337d6cbf8c3794776b17ed377d6aad57
---

**一般ヘッダー**は、リクエストメッセージとレスポンスメッセージの両方で使用できるものの、内容そのものには適用されない {{glossary('HTTP_header', 'HTTP ヘッダー')}}を指す、古い用語です（内容に適用されるヘッダーは{{glossary("entity header", "エンティティヘッダー")}}と呼ばれていました）。使用される文脈に応じて、一般ヘッダーは{{glossary("Response header", "レスポンスヘッダー")}}または{{glossary("request header", "リクエストヘッダー")}}のどちらかかになります（例: {{HTTPheader("Cache-Control")}}）。

> [!NOTE]
> 現在の HTTP/1.1 仕様書では、ヘッダーを「一般ヘッダー」としては明確に分類していません。現在は、文脈に応じて単に{{glossary("Response header", "レスポンスヘッダー")}}または{{glossary("request header", "リクエストヘッダー")}}と呼ばれます。
