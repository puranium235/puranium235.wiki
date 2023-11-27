## Basic
### Start
```html
<!--index.html-->
<canvas id="my-canvas">대체 콘텐츠</canvas>
```
```JavaScript
// script.js
const canvas = document.querySelector('canvas');
const ctx = canvas.getContext("2d");

// css에서 크기를 바꿔주어도 canvas의 width, height 속성과 별개이다. (보이는 크기만 바뀌고 내부 비율은 그대로)
// 브라우저 크기에 맞추는 방법
const setCanvasSize = () => {
  canvas.width = document.documentElement.scrollWidth * 0.8;
  canvas.height = document.documentElement.scrollHeight * 0.8;
};
// 이후 canvas의 mouse event에서 e.offsetX, e.offsetY 가져와서 사용
```
