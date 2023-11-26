## 파일 구조
FE
├─ public - favicon, index.html
└─ src
   ├─ apis
   ├─ assets - 폰트, 이미지 파일
   ├─ components - 요소별로 파일 나눠서 만들기
   │  └─common - 공통 요소
   ├─ constants
   ├─ hooks - 커스텀 훅
   ├─ pages
   ├─ styles - globalStyle, styleConstants
   └─ utils
- 컴포넌트는 `src/components` 하위에 해당 컴포넌트명으로 된 폴더를 만든다.
- 폴더 안에는 컴포넌트, 스타일, 스토리북 파일을 모두 가지고 있어야 한다.
ex) `src/components/Button`
```
Button.jsx
Button.styled.jsx
Button.stories.js
```