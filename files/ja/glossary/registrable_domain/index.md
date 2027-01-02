---
title: Registrable domain （登録可能ドメイン）
slug: Glossary/Registrable_domain
l10n:
  sourceCommit: d7a0ef33dfce20818a160557b5a72d6565cec254
---

**登録可能ドメイン**は、個人や組織がドメインネームレジストラー（登録事業者）を通じて登録できる（または既に登録されている）ドメインです。ウェブ上の単一の{{glossary("site", "サイト")}}における最上位のドメインです。

登録可能ドメインは、`.org`、`.com`、`.ac.uk` のような _effective top-level domain_（eTLD：実効トップレベルドメイン）の直下に作られます。このため、登録可能ドメインは「eTLD+1」と呼ばれることもあります。

たとえば、次はすべて登録可能ドメインです。

```plain
crookedtimber.org
theguardian.com
sussex.ac.uk
```

登録可能ドメインの下にあるドメインはすべて同じ組織に属します。たとえば：

```plain
 film.theguardian.com
music.theguardian.com
```

```plain
      news.sussex.ac.uk
      blog.sussex.ac.uk
admissions.sussex.ac.uk
```

なお、すべての eTLD がトップレベルドメインというわけではありません。多くのレジストラーは、組織がトップレベルより下のレベルでドメインを登録することを認めているためです。上記の例では、`.ac.uk` はトップレベルドメイン `.uk` のサブドメインであり、`sussex.ac.uk` と `aber.ac.uk` は異なる組織が登録できます。

これはレジストラーのポリシーに関わる問題であるため、与えられたドメイン名のサフィックス（`.ac.uk` など）が公開登録可能かどうかをアルゴリズムで判断することはできません。[Public Suffix List](https://publicsuffix.org/) は、組織が直接名前を登録できるすべてのサフィックスの一覧、すなわち eTLD の一覧です。

## 関連情報

- 関連する用語集の用語:
  - {{Glossary("Site")}}
- [URL 仕様書における登録可能ドメインの定義](https://url.spec.whatwg.org/#host-registrable-domain)
- [Public Suffix List](https://publicsuffix.org/)
