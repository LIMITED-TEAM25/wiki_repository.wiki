## 👨‍💻 commit 규칙

### 양식
이모지 작업타입 [#이슈번호] : 제목
- 세부 내용 1 (생략 가능)
- 세부 내용 2 (생략 가능)

// - 이슈 번호: 기능 추가를 위해 Issue 생성 시 자동 부여된 번호 <br>
// - 제목: 50자 이내 주요 내용 <br>
// - 세부내용: 추가적인 자세한 정보 (생략 가능) <br>
<br>

### 작업 타입

작업 타입 | 작업내용
-- | --
✨ feat | 새로운 기능을 추가
🐛 bugfix | 버그 수정
♻️ refactor | 코드 리팩토링
🩹 fix | 코드 수정
🚚 move | 파일 옮김/정리
🔥 del | 기능/파일을 삭제
🍻 test | 테스트 코드를 작성
🐳 docker | docker 수정
✏️ docs | 설정 파일
🎨 readme | readme 수정
🙈 gitfix | gitignore 수정
🔨script | package.json 변경(npm 설치 등)

### 예시
✨ feat [#3] : review Controller 추가
- review 도메인의 API 중 Controller 추가하였습니다.
- ReviewController.java 파일 수정하였습니다.

<br>
✏️ docs-fix [#6] : application.yml 파일 수정
- application.yml 데이터베이스 url 수정