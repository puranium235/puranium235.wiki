### feature
```yml
name: "feature"
description: "새로운 기능 또는 개선 요청"
labels: "feature"
body:
  - type: textarea
    attributes:
      label: ✨ Description
      description: 새로운 기능에 대한 설명을 작성해 주세요.
      placeholder: 자세히 적을수록 좋습니다!
    validations:
      required: true
  - type: textarea
    attributes:
      label: ✅ Todos
      description: 해야 할 일 리스트를 적어주세요.
      placeholder: 최대한 세분화 해서 적어주세요!
    validations:
      required: true
  - type: textarea
    attributes:
      label: 🙋🏻 More
      description: 더 하고 싶은 말이 있다면 작성해 주세요.
```
### refactor
### bug