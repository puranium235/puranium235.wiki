### install
```bash
npm install styled-components
```
### Styled components 만들기 - tag
```JavaScript
import { styled } from 'styled-components';

// styled.${태그명}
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
### styled.div.withConfig
- displayName
- componentId
- theme
- attrs
- forwardProps
- shouldForwardProp
- targetComponent
- rootShouldForwardProp
### 기존 컴포넌트에 스타일 추가하기
// NavLink가 기존 컴포넌트
```JavaScript
import { styled } from 'styled-components';
import { NavLink } from 'react-router-dom';

export const MenuLink = styled(NavLink)`
  display: flex;
  align-items: center;
  justify-content: center;
  flex-direction: column;

  width: 62px;
  height: 62px;
  padding: 4px;

  border-radius: 50%;
```
