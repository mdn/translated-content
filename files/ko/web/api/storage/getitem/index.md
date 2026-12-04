---
title: "Storage: getItem() 메서드"
short-title: getItem()
slug: Web/API/Storage/getItem
l10n:
  sourceCommit: 22080a7cc403f7f45c8e85065b182c9f0d4d383c
---

{{APIRef("Web Storage API")}}

{{domxref("Storage")}} 인터페이스의 **`getItem()`** 메서드는
키 이름을 전달받으면 주어진 `Storage` 객체에서 그 키의 값을 반환하고,
키가 존재하지 않으면 `null`을 반환합니다.

## 구문

```js-nolint
getItem(keyName)
```

### 매개변수

- `keyName`
  - : 값을 가져올 키의 이름을
    담은 문자열입니다.

### 반환 값

키의 값을 담은 문자열입니다. 키가 존재하지 않으면
`null`을 반환합니다.

## 예제

다음 함수는 로컬 저장소에서 세 개의 데이터 항목을 가져온 뒤, 이를 사용해
페이지에 사용자 정의 스타일을 설정합니다.

```js
function setStyles() {
  const currentColor = localStorage.getItem("bgcolor");
  const currentFont = localStorage.getItem("font");
  const currentImage = localStorage.getItem("image");

  document.getElementById("bgcolor").value = currentColor;
  document.getElementById("font").value = currentFont;
  document.getElementById("image").value = currentImage;

  htmlElem.style.backgroundColor = `#${currentColor}`;
  pElem.style.fontFamily = currentFont;
  imgElem.setAttribute("src", currentImage);
}
```

> [!NOTE]
> 실제 사용 예제는 [Web Storage 데모](https://mdn.github.io/dom-examples/web-storage/)를 참고하세요.

## 명세서

{{Specifications}}

## 브라우저 호환성

{{Compat}}

## 같이 보기

- [Storage.setItem()](/ko/docs/Web/API/Storage/setItem)
- [Web Storage API 사용하기](/ko/docs/Web/API/Web_Storage_API/Using_the_Web_Storage_API)
