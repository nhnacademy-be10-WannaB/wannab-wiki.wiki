<h2>Branch conventions</h2>
<pre><code class="language-tsx">{type}/{issue-number}/{short-description}

ex)
(띄어쓰기 X, - 을 사용합니다.)
feature/issue-123/login-api
bugfix/issue-198/fix-navbar
hotfix/issue-1201/critical-error
refactor/issue-1305/optimize-query
test/issue-1401/unit-test-taskservice
chore/issue-1600/update-dependencies
</code></pre>
<h3>주요 브랜치 타입 분류</h3>

타입 | 의미 | 예시
-- | -- | --
feature/ | 새로운 기능 개발 | feature/issue-123/login-api
bugfix/ | 일반적인 버그 수정 | bugfix/issue-198/fix-navbar
hotfix/ | 배포 이후 긴급 수정 | hotfix/issue-1201/critical-error
refactor/ | 리팩토링 (기능 변화 없음) | refactor/issue-1305/optimize-query
test/ | 테스트 코드 작성/수정 | test/issue-1401/unit-test-taskservice
docs/ | 문서 작업 | docs/issue-1501/readme-update
chore/ | 설정, 빌드, 패키지 등 | chore/issue-1600/update-dependencies

<h3>네이밍 팁</h3>

항목 | 권장
-- | --
구분자 | / 사용 (type/description)
소문자 사용 | 대소문자 혼용 지양
공백 대신 - | login-api, fix-header
길이는 짧게 | 너무 길면 가독성↓
팀 내 일관성 유지 | 규칙 정하고 문서화 필수

# 가이드라인

### **0. 시작**

**원격 저장소에서 내용을 로컬 저장소로 가져온다**

- 로컬 저장소가 없을 시 : 저장소의 레포지토리 안 HTTPS URL 이용
<img width="772" height="454" alt="image" src="https://github.com/user-attachments/assets/dc700a11-5a36-4d86-9867-a98572e44efb" />
- 로컬 저장소가 이미 있을 시 : `git pull origin master`

**`develop` 브랜치 생성 후 pull**

```bash
$ git checkout -b develop
$ git pull origin develop
```
### ull origin develop1. 브랜치 생성

**로컬 저장소에서 작업할 브랜치를 생성 후 해당 브랜치로 이동한다.**

```bash
# 로컬 저장소 branch 호출 (초기에는 master, develop 필요)
$ git branch

# 브랜치 생성 명령어
$ git branch 브랜치이름
$ git checkout 브랜치 이름
# 위의 명령어를 한번에 치고 싶으면 :git checkout -b feature/issue-123/login-api
# 브랜치 네이밍 규칙은 상단 내용 참고 ex) f{type}/{issue-number}-{short-description}
```

### 2. 작업 진행

- 코드 작성

### 3. 수행 작업 커밋

```bash
# status는 단순히 git 내용 확인
$ git status 

$ git add .

# 커밋 메시지 작성
# (Closes #이슈번호)를 포함하면 PR 머지 시 이슈 자동 종료됩니다.
$ git commit -m "feat: login 페이지 구현  (Closes #123)"

# 작업 branch 예시 : feature/issue-123/login-api
# 원격 저장소 branch 생성 후
$ git push origin {작업 branch}
```

### 4. 수행 작업을 미완성 상태로 커밋

- 기능이 너무 커서 한 번에 개발하기 어렵거나, 개발 컴퓨터를 변경할 경우

```bash
# WIP(Work In Progress)를 commit message에 추가
git commit -m "feat: WIP - Implement login validation (missing password hashing)"
```

### 5. develop 브랜치에 merge 작업

- Github에서는 `pull request` 표현 사용

### 6. 로컬 저장소 내용 최신화

```bash
# 반드시 develop를 가져와야 합니다. 문제 생겨요!!
$ git checkout develop
$ git status

$ git pull origin develop
```

### 7. 사용한 깃 브랜치 삭제

- 로컬 환경에서 안쓰는 브랜치는 삭제합시다. (`master, develop`) 제외
<ul>
<li>명령어</li>
</ul>
<pre><code class="language-bash"># 로컬 깃 브랜치 확인
$ git branch

$ git branch -d feature/issue-123/login-api
</code></pre>
<h3>8. 1~7 진행 상황 반복</h3>
<ul>
<li>과정중에서 발생하는 문제점은 반드시!! 공유해야합니다.</li>
<li>우리 모두 초보기 때문에 문제 상황을 항상 대비해야합니다.</li>
<li>프로젝트 초기 단계에서는 변경된 코드 상황 및 진행 상황 따로 저장해나가면서 하는 것도 추천드려요.</li>
</ul>
<h1>충돌 시</h1>
<h3>가벼운 충돌 발생 시</h3>
<ul>
<li>Github에서 Pull Request 를 통해 머지 합치기를 진행합니다.</li>
<li>이때 가능한 다른 사람들과 함께 진행하고, Reviewer를 남겨주세요!</li>
</ul>
<h3>충돌이 크게 난 경우</h3>
<ul>
<li>GitHub PR 없이 직접 브랜치 병합이 필요할 경우, 아래 가이드를 <strong>한 줄씩 차근차근 따라 주세요.</strong></li>
</ul>
<pre><code class="language-bash"># 1. 현재 develop 기준으로 시작
git checkout develop
git fetch origin

# 2. 충돌이 발생한 PR 브랜치 체크아웃
git checkout -b your-feature-branch origin/your-feature-branch

# 3. 최신 develop 브랜치 내용 병합
git pull origin develop

# 4. IDE에서 충돌된 파일 수정
VSCode, IntelliJ 등에서 충돌된 파일 수정

&lt;&lt;&lt;&lt;&lt;&lt;&lt;, =======, &gt;&gt;&gt;&gt;&gt;&gt;&gt; 구간 정리

# 5. 해결 후 상태 확인
git status      # 수정된 파일 목록 확인
git add .       # 충돌 해결한 파일 스테이징
git commit -m &quot;resolve merge conflict with develop&quot;
git push origin your-feature-branch
</code></pre>
<ul>
<li>GitHub에 다시 들어가면 PR의 충돌 상태가 해결된 걸로 바뀝니다.</li>
<li>이후 평소대로 PR 리뷰 및 머지 진행합니다.</li>
</ul>
<hr>
<h1>커밋 컨벤션</h1>
<h2>기본 구조</h2>
<blockquote>
<p>제목 (Type: Subject)</p>
</blockquote>
<h1>제목 작성 요령</h1>

커밋 유형 | 의미
-- | --
feat | 새로운 기능 추가
design | CSS 등 사용자 UI 디자인 변경
docs | 문서 수정
style | 코드 formatting, 세미콜론 누락, 코드 자체의 변경이 없는 경우
!BREAKING CHANGE | 커다란 API 변경의 경우
comment | 필요한 주석 추가 및 변경
rename | 파일 또는 폴더 명을 수정하거나 옮기는 작업만인 경우
refactor | 코드 리팩토링
remove | 파일을 삭제하는 작업만 수행한 경우
test | 테스트 코드, 리팩토링 테스트 코드 추가
chore | 패키지 매니저 수정, 그 외 기타 수정 ex) .gitignore
!HOTFIX | 급하게 치명적인 버그를 고쳐야 하는 경우
fix | 버그 수정


<ul>
<li>제목은 50글자 이내로 작성한다.</li>
<li>소문자로 작성한다.</li>
<li>마침표 및 특수기호는 사용하지 않는다.</li>
<li>영문으로 작성하는 경우 동사(원형)을 가장 앞에 명령어로 작성한다.</li>
<li>과거시제는 사용하지 않는다.</li>
<li>간결하고 요점적으로 즉, 개조식 구문으로 작성한다.</li>
<li>ex)</li>
</ul>
<h1>Pull Requst 작성 요령</h1>
<!-- notionvc: c7bd19e1-2924-4af9-9bc3-0aef3ce08cba -->
<img width="772" height="276" alt="image" src="https://github.com/user-attachments/assets/bddccf08-4973-4018-b176-2de761c22a03" />
제목 : <이슈번호/이슈이름 : 한일> 을 복사후에 제목에 붙여놓고 이슈번호와 제목과 한일을 작성

어떤기능을 구현했는지 간단하게 설명

작업 상세내용 에 어떤 작업을 사용했는지 적은후
리뷰어를 지정후에 Pull Request 날리기

<aside>
⚙

리뷰어는 자기 자리기준 양옆의 사람을 지정합니다.

</aside>

---

# 참고사항

## 깃 브랜치 만드는 명령어

`git checkout -b {브랜치 명}` 

{브랜치 명}을 만들고 해당 브랜치로 이동한다.

브랜치가 만들어지고 잘 이동하는 것을 확인할 수 있다.
## 명령어

`git add .` 

`git commit -m "컨벤션에 맞는 커밋 메시지"` 

`git push origin {브랜치 명}`

# 로컬, 원격 저장소의 브랜치는 자동으로 동기화되지 않습니다.

## 원격 저장소에 있는 브랜치에서 자료를 내려받고 싶은 경우
- master 브랜치에서 다른 브랜치로 이동해야한다.
- `git checkout -b {브랜치 명}` 으로 브랜치를 만들고 이동할 수 있다.
- 브랜치 명을 잘 확인하세요.

이동 후 `git pull origin {브랜치 명}` 으로 해당 브랜치의 자료를 내려받을 수 있다.