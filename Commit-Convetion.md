# Commit Convention

``` [feat] 페이지명_작업사항 #이슈번호```

```
feat: 새로운 기능 추가
fix: 버그 수정
design: CSS 등 사용자 UI 디자인 변경
docs: 문서 수정
edit : 코드 포맷팅, 누락된 세미콜론 추가 등의 코드 변경은 없고 단순 style 수정
refactor: 리팩토링
test: 테스트 관련 코드 추가 및 삭제 ,빌드 태스트 업데이트, 패키지 매니저를 설정하는 경우(프로덕션 코드 변경 X)
comment: 필요한 주석 추가 및 변경
rename: 파일 혹은 폴더명을 수정하거나 옮기는 작업만 하는 경우
remove: 파일을 삭제하는 작업만 수행한 경우
```

# Merge Convention
```develop branch 업로드를 셀프로 합니다. 
하기전 필수 체크사항입니다.
✅ 최종 develop branch 를 먼저 pull 해서 conflict가 없는지 확인합니다.
✅ 문제가 없는 경우, Pull Request & Merge 를 진행합니다.
✅ 문제가 있는 경우, 해결한 이후 Pull Request & Merge 를 진행하거나 Issue에 등록해 협업 요청을 합니다.
```