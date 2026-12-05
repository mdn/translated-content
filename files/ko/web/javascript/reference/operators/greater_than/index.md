---
title: 큼 연산자 (>)
slug: Web/JavaScript/Reference/Operators/Greater_than
l10n:
  sourceCommit: 20093e6d064fe1a7efd57e70b99b4af9bb5fa970
---

{{jsSidebar("Operators")}}

**큼 (`>`)** 연산자는 왼쪽 피연산자가 오른쪽 피연산자보다 크면 `true`를, 그렇지 않으면 `false`를 반환합니다.

{{InteractiveExample("JavaScript Demo: Greater than (>) operator")}}

```js interactive-example
console.log(5 > 3);
// Expected output: true

console.log(3 > 3);
// Expected output: false

// BigInt와 숫자 비교
console.log(3n > 5);
// Expected output: false

console.log("ab" > "aa");
// Expected output: true
```

## 구문

```js-nolint
x > y
```

### 매개변수

- `x`
  - : [우선순위](/ko/docs/Web/JavaScript/Reference/Operators/Operator_precedence#table)가 9(관계 연산자) 이상인 표현식입니다. 값은 문자열, BigInt, 숫자 중 하나로 강제 변환됩니다.
- `y`
  - : [우선순위](/ko/docs/Web/JavaScript/Reference/Operators/Operator_precedence#table)가 10(비트 시프트) 이상인 표현식입니다. 값은 문자열, BigInt, 숫자 중 하나로 강제 변환됩니다.

### 반환 값

`x`가 `y`보다 크면 `true`, 그렇지 않으면 `false`입니다.

## 설명

두 피연산자는 [작음](/ko/docs/Web/JavaScript/Reference/Operators/Less_than) 연산자와 같은 알고리즘으로 비교되며, 두 피연산자의 위치만 서로 바뀝니다. `x > y`는 일반적으로 `y < x`와 같지만, `x > y`는 `x`를 `y`보다 먼저 원시 값으로 강제 변환하고 `y < x`는 `y`를 `x`보다 먼저 원시 값으로 강제 변환한다는 차이가 있습니다. 강제 변환에는 부수 효과가 있을 수 있으므로 피연산자의 순서가 중요할 수 있습니다.

## 예제

### 문자열과 문자열 비교

```js
"a" > "b"; // false
"a" > "a"; // false
"a" > "3"; // true
```

### 문자열과 숫자 비교

```js
"5" > 3; // true
"3" > 3; // false
"3" > 5; // false

"hello" > 5; // false
5 > "hello"; // false

"5" > 3n; // true
"3" > 5n; // false
```

### 숫자와 숫자 비교

```js
5 > 3; // true
3 > 3; // false
3 > 5; // false
```

### 숫자와 BigInt 비교

```js
5n > 3; // true
3 > 5n; // false
```

### 불리언, null, undefined, NaN 비교

```js
true > false; // true
false > true; // false

true > 0; // true
true > 1; // false

null > 0; // false
1 > null; // true

undefined > 3; // false
3 > undefined; // false

3 > NaN; // false
NaN > 3; // false
```

## 명세서

{{Specifications}}

## 브라우저 호환성

{{Compat}}

## 같이 보기

- [크거나 같음 (`>=`)](/ko/docs/Web/JavaScript/Reference/Operators/Greater_than_or_equal)
- [작음 (`<`)](/ko/docs/Web/JavaScript/Reference/Operators/Less_than)
- [작거나 같음 (`<=`)](/ko/docs/Web/JavaScript/Reference/Operators/Less_than_or_equal)
