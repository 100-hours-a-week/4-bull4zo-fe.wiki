## 투표 카드에서 내용이 긴 경우 y축 스크롤이 생기면서, 위 아래 미세 잘림 문제(5/19)
### 🐞 에러 내용
- 투표 카드의 내용이 긴 경우, y축으로 스크롤이 생겨서 모든 내용이 보여야함에도 불구하고, 위의 내용이 일부 잘려서 보이는 문제

### 🔍 원인 분석
- 투표의 카드의 `content`영역이 p태그로 되어있는데, 부모가 flex고 p태그는 요소의 크기만큼 높이를 차지하면서, 작은 내용일때는 가운데로 정렬이 잘 되었지만, 커지면서 부모의 영역을 일부 초과하는 문제가 발생했다.

### ✅ 해결 방법
- 카드의 내용 영역을 relative 설정의 영역을 flex-1로 남은 영역 모두를 차지하고, 그 안에 absolute로 고정을 진행한다.
- 이후 min-h-full을 통해 최소 높이를 절대영역으로 따라가게 설정하고, 그 내부에 p태그를 두어서 영역을 명확히 설정한다
```
<CardContent className="flex-1 relative px-0 overflow-hidden">
   <div className="absolute inset-0 overflow-y-auto px-2">
     <div className="min-h-full flex items-center justify-center">
       <p className="text-2xl whitespace-pre-line break-all text-center py-2">
         {props.content}
       </p>
     </div>
   </div>
</CardContent>
```

### 🤔 향후 대응 방안

- 카드 영역을 다시 초과해서 넘어갈 경우, 영역의 높이를 rem을 통해 더 세분화 가능하다.

### 💬 회고

- 테스트 코드를 작성했다면 미리 검증이 가능했던 오류란게 아쉽다.
