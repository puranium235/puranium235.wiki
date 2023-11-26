### 문제
```
YAML syntax error: (): did not find expected key while parsing a block mapping at line 20 column 7.
```
```yml
name: Feature Request
description: 기능 요청 또는 개선
title: "[feature]: "
labels: ["feature"]
body:
  - type: markdown
    attributes: 
      value: |
        최대한 쉽고 자세하게 입력해주세요!
  - type: textarea
    id: tasks
    attributes:
      label: Tasks
      description: 해야할 일들을 적어주세요
      placeholder: [ ] 사용자 기능 추가
    validations:
      required: true
  - type: textarea
    id: feature
    attributes:
      label: Description
      description: 어떤 기능이 왜 필요한지 설명해주세요!
      placeholder: 기능에 대한 설명
    validations:
      required: true
  - type: textarea
    id: more
    attributes:
      label: More
      description: 더 하고싶은 말이 있다면 작성해주세요
  - type: checkboxes
    id: confirm
    attributes:
      label: Assignees and Labels
      description: Assignee와 Labels를 추가해주세요
      options:
        - label: 모두 완료했습니다
          required: true
```
로 작성했는데 계속 expected key가 없다고 오류가 생겼다.

### 해결
attributes의 description과 placeholder를 따옴표로 감쌌더니 해결되었다.
(근데 다른데에서는 안감싸도 되던데 왜 오류가 나는지 모르겠다)
