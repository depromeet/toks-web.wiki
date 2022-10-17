안녕하세요👀 똑스 위키입니다. 

---
## Convention
### Commit Convention
- `[Gitmoji] [태그 이름] [#이슈 번호] : [커밋 내용]`
  - ex: `✨feat #1 : Text 컴포넌트 구현`

- TagList
  - :sparkles: feat: 새로운 기능을 추가할 경우
  - :bug: fix: 버그를 고친 경우
  - :art: style: 코드 포맷 변경, 세미 콜론 누락, 코드 수정이 없는 경우, css 작업
  - :recycle: refactor: 코드 리팩토링
  - :package: chore: 빌드 태스트 업데이트, 패키지 매니저를 설정하는 경우
  - :truck: rename: 파일 혹은 폴더명을 수정하거나 옮기는 작업만인 경우
  - :fire: remove: 파일을 삭제하는 작업만 수행한 경우
  - :memo: docs: 문서를 추가하거나 수정한 경우
  - :white_check_mark: test: 테스트를 추가하거나 수정한 경우


### Issue Convention
- 프론트엔드는 `STORY, TASK` 총 2**가지의 단위**로 ISSUE가 이루어집니다.

![image](https://user-images.githubusercontent.com/89721027/196210903-e741bc8e-3822-4f97-9ba4-3daaa158a402.png)


(EPIC → STORY → TASK) 단위의 프로젝트 관리

#### Issue Title
- [`options`] `내용` (ex  `[Task] Header 구현`   )
    - 진행 할 내용을 간단히 `ISSUE Title`로 작성합니다.
#### Issue Content
- 이슈 내용 형식 **[EPIC/STORY]**
```
## 📄 연결 된 요구 사항 리스트
- [] #TASK 이슈 번호
- [] #TASK 이슈 번호
...
```


- 이슈 내용 형식 **[TASK]** 
```
## 📄 요구 사항

<!-- 포스트 조회시 개행 무시 이슈 발견 --> 
```

### PR Convention
1. 설정 지정
    1. Reviewers : 본인 제외 팀원 전체 지정
    2. Assignees : 본인 지정
    3. Labels 지정
    4. Projects 지정
2. `Task`단위로 `Issue close`시키면서 작업한다. ex) `closed #ISSUE_NUMBER`
3. Task 단위의 개발이 완성되는 경우 Kanban `Review in progress`로 PR 카드를 이동시키고 팀원들의 리뷰를 기다립니다.
#### PR Title
- [이슈넘버] `TASK 내용` (ex  `[이슈번호] Header 구현`  )
- 작성한 `ISSUE 제목`과 일치 시킵니다.

#### PR Content
```
## 💡 왜 PR을 올렸나요?
<!-- 예: 이슈대응, 신규피쳐, 리팩토링 ... -->

## 💁 무엇이 어떻게 바뀌나요?
- 디자인 레퍼런스: 
- 관련 슬랙 링크: 

## 💬 리뷰어분들께 
<!-- # 🆘 긴급 🆘 선 어프루브 후 리뷰를 부탁드립니다 -->

<!-- 
참고
  - 커밋 타입 종류: feat, fix, perf, refactor, test, ci, docs, build, chore
-->
```
## Git Branch
- **`master <- feature/*`**
- `git switch -c <branch 명> develop`
