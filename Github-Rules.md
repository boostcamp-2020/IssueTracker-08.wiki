> 최종수정: 2020-10-29
## BRANCH 단위
- 기술서의 task 별로 나눠서 생성
    - 세부 task는 해당 branch에서 나눠 상세하게 작업
- master 브랜치는 건들지 않기
- 5일차 배포는 dev 브랜치에

## COMMIT Rules
1. Commit Message Type
```
type : (#이슈번호) subject
body (option)
```

| Header | Contents |
| -------- | -------- |
| Feat  | 새로운 기능 추가     | 
| Fix   | 버그 수정     |
| Docs  | 문서 수정     |
| Style | 코드 포맷팅, 코드변경이 없는 경우 |
| Refactor | 코드 리펙토링     |
| Test     | 테스트 코드, 리펙토링 테스트 코드 추가   |
| Chore    | 빌드 업무 수정, 패키지 매니저 수정     |

2. commit 단위
- 기술서의 description 별로 commit을 날리는 것으로 한다

## PR Rules
- merge 전 PR에 댓글 반드시 달아주기
    - 상대 부서일 경우 칭찬 등의 댓글
    - 같은 부서일 경우 간단한 코드 리뷰도 해주기     
- merge 후 반드시 최소한 같은 부서에게는 알려주기
   - pull 받고 충돌날 경우, local에서 해결보도록 하기