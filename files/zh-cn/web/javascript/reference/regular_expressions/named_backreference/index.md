---
title: 具名反向引用：\k<name>
slug: Web/JavaScript/Reference/Regular_expressions/Named_backreference
l10n:
  sourceCommit: 288e644117c29285df2acf37a2ac97f57546a146
---

**具名反向引用**指代先前某个[具名捕获组](/zh-CN/docs/Web/JavaScript/Reference/Regular_expressions/Named_capturing_group)的子匹配，其匹配的文本与该捕获组相同。对于[未具名捕获组](/zh-CN/docs/Web/JavaScript/Reference/Regular_expressions/Capturing_group)，需要使用普通的[反向引用](/zh-CN/docs/Web/JavaScript/Reference/Regular_expressions/Backreference)语法。

## 语法

```regex
\k<name>
```

### 参数

- `name`
  - : 捕获组的名称。它必须是有效的[标识符](/zh-CN/docs/Web/JavaScript/Reference/Lexical_grammar#标识符)，并且引用一个已存在的具名捕获组。

## 描述

具名反向引用与普通反向引用非常相似：它们都指代某个捕获组匹配的文本，并匹配相同的文本。区别在于，具名反向引用通过名称而不是编号来引用捕获组。这使得正则表达式更具可读性，也更容易重构和维护。

在[非 Unicode 感知模式](/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/RegExp/unicode#unicode_感知模式)下，只有当正则表达式中至少包含一个具名捕获组时，序列 `\k` 才表示具名反向引用的开始。否则，它就是一个[一致转义序列](/zh-CN/docs/Web/JavaScript/Reference/Regular_expressions/Character_escape)（identity escape），等同于字面字符 `k`。这是一种[为兼容 Web 而保留的已弃用语法](/zh-CN/docs/Web/JavaScript/Reference/Deprecated_and_obsolete_features#regexp)，不应依赖此特性。

```js
/\k/.test("k"); // true
```

## 示例

### 配对引号

以下函数用于匹配字符串中的 `title='xxx'` 和 `title="xxx"` 模式。为了确保前后引号彼此匹配，我们使用反向引用来指代第一个引号。访问第二个捕获组（`[2]`）会返回两个匹配引号之间的字符串：

```js
function parseTitle(metastring) {
  return metastring.match(/title=(?<quote>["'])(.*?)\k<quote>/)[2];
}

parseTitle('title="foo"'); // 'foo'
parseTitle("title='foo' lang='en'"); // 'foo'
parseTitle('title="Named capturing groups\' advantages"'); // "Named capturing groups' advantages"
```

## 规范

{{Specifications}}

## 浏览器兼容性

{{Compat}}

## 参见

- [组和反向引用](/zh-CN/docs/Web/JavaScript/Guide/Regular_expressions/Groups_and_backreferences)指南
- [正则表达式](/zh-CN/docs/Web/JavaScript/Reference/Regular_expressions)
- [捕获组：`(...)`](/zh-CN/docs/Web/JavaScript/Reference/Regular_expressions/Capturing_group)
- [具名捕获组：`(?<name>...)`](/zh-CN/docs/Web/JavaScript/Reference/Regular_expressions/Named_capturing_group)
- [反向引用：`\1`、`\2`](/zh-CN/docs/Web/JavaScript/Reference/Regular_expressions/Backreference)
