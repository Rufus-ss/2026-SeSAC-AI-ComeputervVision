# Git·GitHub 기초 및 협업

## Day 01. 주제

### 오늘 배운 내용
#### 버전 관리와 Git&GitHub
**버전관리**란 최최최종... 새로운 여러개의 파일을 만들 필요없이 하나의 파일로 관리할 수 있는 것
- 장점: 원하는 시점으로 되돌리기 가능, 바꾼 줄 확인 가능. 
**Git**: 버전관리를 해주는 프로그램. 
- 비유: "핸드폰에 설치된 카메라" 
**GitHub**: 클라우드 앨범(웹사이트), Git에 저장하기 인터넷에 올려두고 공유 맟 함께 작업 가능

항상 Git먼저 하고 GitHub를 실행 

#### 개발환경 설정
- **VS Code**: 텍스트 편집기(메모장)
코드 작성, 파일관리, 터미널 실행, 클로드 가능  
- **Markdown**: 파일 확장자, txt의 상위호환, .md 

#### 내 컴퓨터에서 Git 사용하기
**저장소**: Git 변경 이력을 기록하고 있는 폴더 
cd ..: 상위폴더로 이동
cd (가고 싶은 파일명 네임)
위로 화살표: 방금 친 명령 다시 쓰기
3개의 영역: git add git commit git push 
- git status
- git add test.md

#### 되돌리기와 .gitignore
- .gitignore

test.md
*.csv *: 모든
data/

.gitignore를 먼저 설정해줘야 해 -

### 핵심 개념
Git vs GitHub 
Git 3개의 영역: 작업폴더, 스테이징 영역, 저장소 
**작업 폴더**가 있으면 기록해줘 역할[기록할 준비 완료란 뜻] => 스테이징 영역(git add) 다시 올려서 저장해줘 => 저장소 (git commit)
여기서 만약 수정을 했으면 다시 git add 


### 실습 내용
1. git config --global user.name "Hong Gildong"
2. git config --global user.email "hong@example.com"
3. git config --global init.defaultBranch main
4. git config --global pull.rebase false
5. git config --global --list

add → commit →  push 

_____________________

git push origin main 

cd .. → 상위폴더로 이동 

git clone (<u>깃허브에 주소복붙</u>[git-practice에 Code 버튼 눌러서 Clone 복붙]) 

cd 하위 설정했던 폴더명 쓰기 → 왜냐면 git으로 넘어가야 git add가 가능해서  

git add . → 이때까지 했던 커밋들(전체) 다 저장해줘. git add [README.md 해도 됨]
 

### 새롭게 알게 된 점
처음부터 끝까지: 새로운 md 파일 만들고 글 저장 

### 어려웠던 점
Git과 GitHub를 넘나들며 파일을 저장하고 수정하고 되돌리고 하는 모든 과정 

### 추가로 공부할 내용
3단원, 4단원, 5단원에서 배운 것들을 다시 추가 실습을 진행해보는 게 좋을 것 같다. 