# Git·GitHub 기초 및 협업

## Day 01. Git·GitHub 기초 및 버전 관리 (2026-12-21)

### 오늘 배운 내용

#### 터미널 기본 명령어

| 명령어 | 뜻 |
| --- | --- |
| `pwd` | 현재 폴더 위치 보기 (print working directory) |
| `ls` | 현재 폴더에 있는 내용 보기 |
| `ls -a` | 숨김 파일(`.`으로 시작)까지 보기 |
| `ls -al` | 숨김 파일까지 자세한 리스트 형식으로 보기 |
| `cd 폴더명` / `cd ..` / `cd ~` | 폴더 이동 / 상위 폴더로 / 홈 폴더로 |
| `mkdir 폴더명` | 새 폴더 만들기 |
| `clear` | 화면 정리 |
| `code .` | 현재 폴더를 VS Code로 열기 |

- 명령이 멈췄을 때는 `Ctrl + C`, 화면에 `:`나 `(END)`가 보이면 `q`
- 폴더 이름에는 한글과 띄어쓰기를 쓰지 않고, 영문 소문자와 `-`로 짓기

#### Git 초기 설정 (컴퓨터마다 한 번)

```bash
git config --global user.name "이름"
git config --global user.email "GitHub 가입 이메일"
git config --global init.defaultBranch main
git config --global pull.rebase false
git config --global --list        # 설정 확인
```

- `user.email`이 GitHub 가입 이메일과 다르면 내 커밋으로 인정되지 않아 잔디가 채워지지 않음

#### 기본 작업 흐름

```bash
git init                          # 지금 폴더를 저장소로 만들기
git status                        # 지금 상태 확인
git add 파일명                    # 또는 git add . (모든 변경)
git commit -m "유형: 변경 내용"
git log --oneline                 # 커밋 기록 한 줄로 보기
git diff                          # 마지막 커밋 이후 바뀐 내용 보기
```

`git status` 메시지
- `On branch main`: 지금 main 브랜치에 있다
- `No commits yet`: 아직 커밋이 하나도 없다
- `nothing to commit`: 기록할 변경 사항이 없다

#### 되돌리기

| 하고 싶은 일 | 명령어 |
| --- | --- |
| 파일 수정 취소 (커밋 전) | `git restore 파일명` / `git restore .` |
| add 취소 | `git restore --staged 파일명` / `git restore --staged .` |
| 마지막 커밋 메시지 수정 (push 전) | `git commit --amend -m "새 메시지"` |
| 마지막 커밋 취소, 변경 사항 유지 | `git reset --soft HEAD~1` |
| 마지막 커밋 취소, 스테이징도 취소 | `git reset HEAD~1` |
| 마지막 커밋과 변경 사항까지 삭제 ⚠️ | `git reset --hard HEAD~1` |
| 특정 커밋 취소 (취소 커밋을 새로 만듦) | `git revert 커밋번호` |

#### GitHub 원격 저장소

```bash
git remote add origin 저장소주소  # origin이라는 별명으로 GitHub 주소 등록
git remote -v                     # 연결된 원격 저장소 확인
git push origin main              # 내 main 브랜치의 커밋을 GitHub에 올리기
git clone 저장소주소              # GitHub 저장소를 기록·origin 연결까지 통째로 복사
git fetch origin main             # 최신 커밋 정보만 가져오기 (파일에 반영 X)
git pull origin main              # 최신 커밋을 가져와서 파일에도 반영
```

![clone 후 push 흐름](images/09_clone_flow.png)

### 핵심 개념

- **버전 관리**: 파일이 바뀌어 온 과정을 시점별로 기록하고, 언제든 그 시점으로 돌아갈 수 있게 하는 것. `보고서_최종_진짜최종.docx` 문제를 해결해 줌

![버전 관리 전후 비교](images/01_version_control.png)

- **Git vs GitHub**
  - Git: 내 컴퓨터에 설치하는 버전 관리 프로그램 (카메라 📷), 인터넷 없이 동작
  - GitHub: Git 기록을 인터넷에 올려 공유·협업하는 웹사이트 (클라우드 앨범 ☁️)

![Git과 GitHub 비교](images/02_git_vs_github.png)

- **저장소(Repository)**: Git이 변경 이력을 기록하는 폴더. `git init`을 하면 숨김 폴더 `.git`이 생기고, 여기에 모든 기록이 보관됨

![git init으로 저장소 만들기](images/03_repository.png)

- **Git의 3개 영역**
  - 작업 폴더(Working Directory): 파일을 수정하는 책상
  - 스테이징 영역(Staging Area): 이번에 기록할 변경을 골라 두는 곳 (`git add`)
  - 저장소(Repository): 커밋으로 저장된 기록 보관소 (`git commit`)

![Git의 3개 영역](images/04_three_areas.png)

- **파일 상태**: Untracked(U) → `git add` → Staged → `git commit` → Unmodified → 수정 → Modified(M) → 다시 `git add`

![파일 상태 변화](images/05_file_status.png)

- **커밋(commit)**: 그 순간 저장소 전체의 스냅샷. 파일 내용, 작성자, 시간, 메시지, 이전 커밋, 고유 번호(해시, 보통 앞 7자리 사용)가 담김
- **좋은 커밋 습관**
  - "한 문장으로 설명할 수 있는 변경" 하나마다 커밋
  - 메시지는 `유형: 변경 내용` 형식, 50자 안쪽, 6개월 뒤의 나도 이해할 수 있게
  - 유형: `feat`(기능), `fix`(오류 수정), `docs`(문서), `style`(서식), `refactor`(구조 개선), `test`(테스트), `chore`(설정 등)

![커밋 단위](images/06_commit_unit.png)

- **.gitignore**: Git이 무시할 파일 목록. 저장소 맨 위에 만들고 한 줄에 하나씩 적음
  - `test.md`(그 파일), `*.csv`(확장자 전체), `data/`(폴더 전체)
  - 올리면 안 되는 것: 비밀값(API 키, `.env`), 민감한 데이터(환자·기업 데이터), 대용량 파일(데이터셋·모델), 자동 생성 파일(`.DS_Store`)
  - 이미 커밋한 파일은 `.gitignore`에 적어도 계속 추적됨 → `git rm --cached 파일명`으로 추적만 해제 (과거 커밋에는 남아 있음)
- **원칙**: 코드와 문서는 GitHub에, 데이터·의료영상·모델 파일은 `data/`, `models/`에 두고 `.gitignore`로 제외. README에 데이터 받는 방법을 적어 둠

![데이터 관리 원칙](images/07_data_rule.png)

- **push/pull의 단위는 커밋**: 커밋하지 않은 변경은 GitHub에 올라가지 않음

![push와 pull](images/08_push_pull.png)

- **pull 습관**: 작업 시작 전 pull, push 전에도 pull (pull → 작업 → pull → push)

![pull 습관](images/10_pull_habit.png)

### 실습 내용

#### 1. Git 설치

- `git --version`으로 설치 여부 확인
- macOS는 Homebrew로 설치: `brew install git` (Windows는 git-scm.com에서 설치 파일 받기)
- `git config --global`로 이름·이메일·기본 브랜치(`main`) 설정

#### 2. 터미널로 수업용 폴더 만들기

```bash
cd ~
mkdir sesac
cd sesac
mkdir git-practice
cd git-practice
pwd          # .../sesac/git-practice 로 끝나면 성공
code .       # 이 폴더를 VS Code로 열기
```

#### 3. 첫 커밋 만들기

- `git-practice` 폴더에서 `git init`으로 저장소 만들기 (`ls -al`로 `.git` 폴더 확인)
- `about-me.md`에 이름과 관심 분야를 적고 저장
- 단계마다 `git status`가 어떻게 바뀌는지 관찰

```bash
git status                          # Untracked files: about-me.md
git add about-me.md
git status                          # Changes to be committed
git commit -m "자기소개 파일 추가"
git status                          # nothing to commit, working tree clean → 성공
```

#### 4. 올리면 안 되는 파일 숨기기 (.gitignore)

- `private-memo.txt`, `local.env`, `data/my-data.csv`를 만들기
- `.gitignore`에 아래 내용을 적고 저장

```
private-memo.txt
data/
*.env
```

- `git status`에 `.gitignore`만 보이면 성공 (VS Code 탐색기에서는 무시된 파일이 회색으로 표시)
- `git add .gitignore` → `git commit -m "docs: .gitignore 내용 추가"`

#### 5. GitHub 원격 저장소와 포트폴리오 시작하기

- **원격 저장소에 올리기(push)**
  - GitHub에서 New repository로 `git-practice` 저장소 만들기 (README/.gitignore/license는 체크하지 않음)
  - `git remote add origin 저장소주소` → `git remote -v`로 확인
  - `git push origin main` (처음에는 브라우저 로그인 또는 PAT 필요)
  - GitHub 웹에서 `about-me.md`, `.gitignore`는 보이고 `private-memo.txt`, `data/`는 안 보이는지 확인
- **포트폴리오 저장소 가져오기(clone)**
  - 포트폴리오 템플릿에서 Use this template → 내 저장소 만들기
  - `~/sesac`에서 `git clone 저장소주소` (저장소 안에서 clone하지 않기)
  - README의 Growth Log Before를 채우고 add → commit → push
- **GitHub와 내 컴퓨터 맞추기(pull)**
  - GitHub 웹에서 README를 직접 수정하고 커밋
  - `git pull origin main`으로 내 컴퓨터에 반영

### 새롭게 알게 된 점

- Git은 리누스 토르발스가 2005년에 리눅스 개발을 위해 2주 만에 만든 프로그램
- `git add .`은 현재 폴더 아래의 모든 변경을 스테이징함
- `.gitignore`는 아직 Git이 모르는 파일에만 효과가 있음
- 터미널에서 GitHub 비밀번호로는 push할 수 없고, 브라우저 로그인이나 PAT(Personal Access Token)를 써야 함
- `git clone`한 저장소는 `git init`, `git remote add` 없이 바로 push 가능

### 어려웠던 점

- `fatal: 'origin' does not appear to be a git repository`: 원격 저장소를 연결하지 않아서 생긴 오류 → `git remote add origin 주소`로 해결
- `! [rejected] main -> main (fetch first)`: GitHub에 내 컴퓨터에 없는 커밋이 있어서 push가 거절됨 → 먼저 pull 해야 함
- 저장소 폴더 안에 clone한 저장소가 또 있으면(저장소 안의 저장소) 안쪽 폴더가 제대로 올라가지 않음 → clone은 저장소 밖에서 하기

### 추가로 공부할 내용

- 브랜치(branch) 만들기와 병합(merge)
- 충돌(conflict) 해결 방법
- Pull Request, 코드 리뷰, Issues를 이용한 팀 협업
