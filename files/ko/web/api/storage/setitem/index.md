---
title: "Storage: setItem() 메서드"
short-title: setItem()
slug: Web/API/Storage/setItem
l10n:
  sourceCommit: 7cac5cc51350b7688903656bb36d79152f82d01f
---

{{APIRef("Web Storage API")}}

{{domxref("Storage")}} 인터페이스의 **`setItem()`** 메서드는
키 이름과 값을 전달받으면 주어진 `Storage` 객체에 해당 키를 추가하거나,
키가 이미 존재하면 그 키의 값을 갱신합니다.

## 구문

```js-nolint
setItem(keyName, keyValue)
```

### 매개변수

- `keyName`
  - : 생성하거나 갱신할 키의 이름을 담은 문자열입니다.
- `keyValue`
  - : 생성하거나 갱신할 키에 지정할 값을
    담은 문자열입니다.

### 반환 값

없음 ({{jsxref("undefined")}}).

### 예외

- {{domxref("QuotaExceededError")}}
  - : 저장소의 디스크 할당량을 모두 사용했거나, 사용자가 추가 공간 할당을 거부한 경우 발생합니다.

## 예제

다음 함수는 로컬 저장소에 세 개의 데이터 항목을 생성합니다.

```js
function populateStorage() {
  localStorage.setItem("bgcolor", "red");
  localStorage.setItem("font", "Helvetica");
  localStorage.setItem("image", "myCat.png");
}
```

> [!NOTE]
> 실제 사용 예제는 [Web Storage 데모](https://mdn.github.io/dom-examples/web-storage/)를 참고하세요.

`Storage`는 문자열을 저장하고 가져오는 것만 지원합니다. 다른 데이터 타입을 저장하려면 문자열로 변환해야 합니다. 일반 객체와 배열은 {{jsxref("JSON.stringify()")}}를 사용할 수 있습니다.

```js
const person = { name: "Alex" };
localStorage.setItem("user", person);
console.log(localStorage.getItem("user")); // "[object Object]"; 쓸모가 없습니다!
localStorage.setItem("user", JSON.stringify(person));
console.log(JSON.parse(localStorage.getItem("user"))); // { name: "Alex" }
```

하지만 임의의 데이터 타입을 저장하는 범용적인 방법은 없습니다. 또한, 가져온 객체는 원본 객체의 [깊은 복사본](/ko/docs/Glossary/Deep_copy)이므로 이를 변경해도 원본 객체에는 영향을 주지 않습니다.

## 명세서

{{Specifications}}

## 브라우저 호환성

{{Compat}}

## 같이 보기

- [Storage.getItem()](/ko/docs/Web/API/Storage/getItem)
- [Storage.removeItem()](/ko/docs/Web/API/Storage/removeItem)
- [Web Storage API 사용하기](/ko/docs/Web/API/Web_Storage_API/Using_the_Web_Storage_API)
