## 1. Git과 로컬저장소

***
- `git init` : 로컬 저장소 생성
- `git add 파일이름` : 특정 파일 add
- `git add .`  : 전체 파일 add

***
- `git commit -a` : 변경된 파일 전체 커밋
- `git commit -m "커밋메세지"` : 커밋메세지를 남기면서 커밋
- `git commit -am "커밋메세지"` : 변경된 파일 전체를 커밋하면서 커밋메세지를 남김

***
- `git status` : 커밋 상태 확인

***
- `git branch` : 현재 로컬 브랜치 종류 확인
- `git branch 브랜치이름` : 새로운 브랜치 생성
- `git checkout 브랜치이름` : 브랜치 변경
- `git checkout -b 브랜치이름` : 새로운 브랜치 생성하고 해당 브랜치로 변경

***
- `git merge 브랜치이름` : 체크아웃된 브랜치에 브랜치이름에 해당하는 브랜치를 머지시킴. 즉, base가 체크아웃된 브랜치이고, compare가 브랜치이름에 해당하는 브랜치임