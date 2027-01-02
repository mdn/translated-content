---
title: 작음 연산자 (<)
slug: Web/JavaScript/Reference/Operators/Less_than
l10n:
  sourceCommit: 20093e6d064fe1a7efd57e70b99b4af9bb5fa970
---

{{jsSidebar("Operators")}}

**작음 (`<`)** 연산자는 왼쪽 피연산자가 오른쪽 피연산자보다 작으면 `true`를, 그렇지 않으면 `false`를 반환합니다.

{{InteractiveExample("JavaScript Demo: Less than (<) operator")}}

```js interactive-example
console.log(5 < 3);
// Expected output: false

console.log(3 < 3);
// Expected output: false

// BigInt와 숫자 비교
console.log(3n < 5);
// Expected output: true

console.log("aa" < "ab");
// Expected output: true
```

## 구문

```js-nolint
x < y
```

### 매개변수

- `x`
  - : [우선순위](/ko/docs/Web/JavaScript/Reference/Operators/Operator_precedence#table)가 9(관계 연산자) 이상인 표현식입니다. 값은 문자열, BigInt, 숫자 중 하나로 강제 변환됩니다.
- `y`
  - : [우선순위](/ko/docs/Web/JavaScript/Reference/Operators/Operator_precedence#table)가 10(비트 시프트) 이상인 표현식입니다. 값은 문자열, BigInt, 숫자 중 하나로 강제 변환됩니다.

### 반환 값

`x`가 `y`보다 작으면 `true`, 그렇지 않으면 `false`입니다.

## 설명

두 피연산자는 여러 단계의 강제 변환을 거쳐 비교되며, 그 과정을 요약하면 다음과 같습니다.

- 먼저 객체는 [`[Symbol.toPrimitive]()`](/ko/docs/Web/JavaScript/Reference/Global_Objects/Symbol/toPrimitive)(힌트는 `"number"`), [`valueOf()`](/ko/docs/Web/JavaScript/Reference/Global_Objects/Object/valueOf), [`toString()`](/ko/docs/Web/JavaScript/Reference/Global_Objects/Object/toString) 메서드를 이 순서대로 호출해 [원시 값으로 변환](/ko/docs/Web/JavaScript/Guide/Data_structures#원시_타입_강제_변환)됩니다. 왼쪽 피연산자가 항상 오른쪽 피연산자보다 먼저 강제 변환됩니다. `[Symbol.toPrimitive]()`가 `"number"` 힌트로 호출되기는 하지만(즉, 객체가 숫자가 되는 쪽을 약간 선호하지만), 문자열은 여전히 특별하게 처리되므로 반환 값이 [숫자로 변환](/ko/docs/Web/JavaScript/Reference/Global_Objects/Number#number_coercion)되지는 않습니다.
- 두 값이 모두 문자열이면, 각 문자열이 포함한 UTF-16 코드 유닛(유니코드 코드 포인트가 아님)의 값을 기준으로 문자열로서 비교합니다.
- 한 값이 BigInt이고 다른 값이 문자열이면, 문자열을 BigInt로 파싱합니다. 파싱에 실패하면 비교 결과는 `false`입니다.
- 그렇지 않으면 JavaScript는 숫자가 아닌 타입을 숫자로 강제 변환하려고 시도합니다.
  - 불리언 값 `true`와 `false`는 각각 1과 0으로 변환됩니다.
  - `null`은 0으로 변환됩니다.
  - `undefined`는 `NaN`으로 변환됩니다.
  - 문자열은 [숫자로 강제 변환](/ko/docs/Web/JavaScript/Reference/Global_Objects/Number#number_coercion)됩니다. 숫자로 파싱할 수 없는 문자열은 `NaN`이 됩니다.
- 두 값 중 하나라도 [`NaN`](/ko/docs/Web/JavaScript/Reference/Global_Objects/NaN)이면 연산자는 `false`를 반환합니다.
- 그렇지 않으면 두 값을 숫자 값으로 비교합니다. BigInt와 숫자 값은 서로 비교할 수 있습니다.

[`>`](/ko/docs/Web/JavaScript/Reference/Operators/Greater_than), [`>=`](/ko/docs/Web/JavaScript/Reference/Operators/Greater_than_or_equal), [`<=`](/ko/docs/Web/JavaScript/Reference/Operators/Less_than_or_equal)를 비롯한 다른 연산자도 `<`와 같은 알고리즘을 사용합니다. 네 연산자가 모두 `false`를 반환하는 경우는 두 가지입니다.

- 피연산자 하나는 BigInt로 변환되고, 다른 하나는 BigInt 값으로 변환할 수 없는 문자열로 변환되는 경우([`BigInt()`](/ko/docs/Web/JavaScript/Reference/Global_Objects/BigInt/BigInt)에 전달하면 [구문 에러](/ko/docs/Web/JavaScript/Reference/Errors/Invalid_BigInt_syntax)가 발생하는 경우).
- 피연산자 하나가 `NaN`으로 변환되는 경우(예를 들어 숫자로 변환할 수 없는 문자열이나 `undefined`).

그 밖의 모든 경우에 네 연산자는 다음과 같은 관계를 가집니다.

```js
x < y === !(x >= y);
x <= y === !(x > y);
x > y === y < x;
x >= y === y <= x;
```

> [!NOTE]
> `<`와 `>` 사이에서 관찰할 수 있는 차이 중 하나는 강제 변환의 순서이며, 특히 원시 값으로의 강제 변환에 부수 효과가 있는 경우에 드러납니다. 모든 비교 연산자는 왼쪽 피연산자를 오른쪽 피연산자보다 먼저 강제 변환합니다.

## 예제

### 문자열과 문자열 비교

```js
"a" < "b"; // true
"a" < "a"; // false
"a" < "3"; // false

"𥙑" < "Ｚ"; // true
```

### 문자열과 숫자 비교

```js
"5" < 3; // false
"3" < 3; // false
"3" < 5; // true

"hello" < 5; // false
5 < "hello"; // false

"5" < 3n; // false
"3" < 5n; // true
```

### 숫자와 숫자 비교

```js
5 < 3; // false
3 < 3; // false
3 < 5; // true
```

### 숫자와 BigInt 비교

```js
5n < 3; // false
3 < 5n; // true
```

### 불리언, null, undefined, NaN 비교

```js
true < false; // false
false < true; // true

0 < true; // true
true < 1; // false

null < 0; // false
null < 1; // true

undefined < 3; // false
3 < undefined; // false

3 < NaN; // false
NaN < 3; // false
```

### 부수 효과가 있는 비교

비교 연산은 항상 피연산자를 원시 값으로 강제 변환합니다. 따라서 같은 객체라도 하나의 비교 표현식 안에서 서로 다른 값을 가질 수 있습니다. 예를 들어 두 값이 서로에 대해 동시에 크고 작을 수도 있습니다.

```js
class Mystery {
  static #coercionCount = -1;
  valueOf() {
    Mystery.#coercionCount++;
    // 왼쪽 피연산자가 먼저 강제 변환되므로 여기서는 0을 반환합니다.
    // 그다음 오른쪽 피연산자에 대해서는 1을 반환합니다.
    return Mystery.#coercionCount % 2;
  }
}

const l = new Mystery();
const r = new Mystery();
console.log(l < r && r < l);
// true
```

> [!WARNING]
> 이는 혼란의 원인이 될 수 있습니다. 객체가 원시 값으로의 변환 로직을 직접 제공한다면, 그 로직이 *멱등적*이도록, 즉 여러 번 강제 변환해도 같은 값을 반환하도록 만드세요.

## 명세서

{{Specifications}}

## 브라우저 호환성

{{Compat}}

## 같이 보기

- [큼 (`>`)](/ko/docs/Web/JavaScript/Reference/Operators/Greater_than)
- [크거나 같음 (`>=`)](/ko/docs/Web/JavaScript/Reference/Operators/Greater_than_or_equal)
- [작거나 같음 (`<=`)](/ko/docs/Web/JavaScript/Reference/Operators/Less_than_or_equal)
