## react-query의 확장성 제한으로 낙관적 업데이트 적용 문제
### 🐞 에러 내용
- react-query의 낙관적 업데이트 확장 문제

### 🔍 원인 분석
- 함수와 hook형식으로 개발해 간편한 사용은 가능하지만, 확장성이 낮은 방식으로 개발되어 낙관적 업데이트 및 세부 설정이 불가능하다.

### ✅ 해결 방법
- 기존 코드에서 useMutate를 함수 내에서 선언해, onSuccess와 옵션들을 미리 정의해 확장이 불가능한 구조로 개발된 문제를 `queryFn, mutateFn` 만 정의하고, Key를 따로 분리해 가독성과 유지보수성을 높이고, 확장성을 가져갈수 있도록 리펙토링 진행
```
export const myGroupsKey = createKey('myGroups')

export const useInviteCodeMutation = {
  mutationFn: (payload: InviteCodePayload) => {
    return groupService.joinGroup(payload)
  },
}
```

### 🤔 향후 대응 방안
- 추상화된 key생성 함수를 통해 Key를 생성하고, mutationFn을 통해 정의된 내용을 불러와 확장성 있게 설정이 가능하도록 쿼리를 유지한다.

### 💬 회고
- query설정을 확장성 있게 하는것의 중요성을 실감했고, 특히 Key관리를 위해 추상화를 진행한뒤 생성을 진행하는 개념을 처음 알게되었다.