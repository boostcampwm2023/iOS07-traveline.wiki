## 브랜치 전략

- main
    
    ㄴ ios-develop
    
    ㄴ be-develop
    
- ios-develop
    - ios-feature/#이슈번호-기능이름
- be-develop
    - be-feature/#이슈번호-기능이름

> [!NOTE]
> **마일스톤 단위**로 완료 시 `main` 브랜치에 `merge` 합니다.

<br>

## 커밋 컨벤션

- feat #이슈번호: 커밋 메세지
- merge #PR번호: PR제목

```
feat: 새로운 기능 추가
fix: 버그 수정
refactor: 리팩토링
design: CSS 등 사용자 UI 디자인 변경
chore: 위에 걸리지 않는 기타 변경 사항
rename: 파일 혹은 폴더명 수정
remove: 파일을 삭제하는 작업만 수행한 경우
test: 테스트
add: 리소스, 라이브러리 등 추가
docs: 문서 관련 작업
```

<br>

## 이슈 및 PR


**이슈 네이밍**

- [feat] 기능 단위

**PR 네이밍**

- [feat] 기능 단위
- [feat, fix] 기능 단위

### 이슈 템플릿

```markdown
## 📌  Issue
<!-- 이슈에 대해 간략하게 설명해주세요 -->

## ✅  To-do
<!-- 진행할 작업에 대해 적어주세요 -->
- [ ] todo!
```

### PR 템플릿

```markdown
## 🌎 PR 요약

🌱 작업한 브랜치
- feature/#

## 📚 작업한 내용

## 📍 참고 사항
<!-- 참고할 사항이 있다면 적어주세요. -->

<!-- ## 📸 스크린샷
|기능|스크린샷|
|:--:|:--:|
|기능이름|스크린샷 첨부| -->

## 관련 이슈
- Resolved: #
```

### label

`이슈, PR 작성 시 각자 파트 태그 필수`

- BE
- iOS