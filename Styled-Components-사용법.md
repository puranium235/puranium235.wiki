### install
```bash
npm install styled-components
```
### Styled components 만들기 - tag
```JavaScript
import { styled } from 'styled-components';

export const HeaderWrapper = styled.header`
  color: #20b2aa;
  font: 25px bold;
  padding: 30px 50px;
`
```
이후 import해서 default style을 가진 태그처럼 사용
### Styled components 만들기 - text
```JavaScript
import { css } from 'styled-components';

export const text = css`
  color: #20b2aa;
  font: 25px bold;
  padding: 30px 50px;
`
```
이후 import해서 text 태그(또는 css prop이 들어가는 다양한 태그)의 css prop으로 넣어주기
