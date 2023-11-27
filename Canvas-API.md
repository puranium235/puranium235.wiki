## Basic
### Start
```html
<!--index.html-->
<canvas id="my-canvas">대체 콘텐츠</canvas>
```
```JavaScript
// script.js
const canvas = document.querySelector('canvas');

// canvas의 2d 렌더링 컨텍스트에 접근
const ctx = canvas.getContext("2d");

// 이때 기본 크기는 300 * 150 이다.
// css에서 크기를 바꿔주어도 모든 요소가 300 * 150 크기에 맞춘 비율로 생성되므로 크기 설정을 따로 해준다.
const setCanvasSize = () => {
  canvas.width = document.documentElement.scrollWidth * 0.8;
  canvas.height = document.documentElement.scrollHeight * 0.8;
};
```
