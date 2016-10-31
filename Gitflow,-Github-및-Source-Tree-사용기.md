# Gitflow와 Github 사용기

## 1. Git Flow의 흐름
Git Flow는 Work Flow 형태를 정립하기 위한 브랜칭 전략입니다. 중심이 되는 브랜치는 `master`와 `develop`이며 이 두 개의 브랜치는 무조건 존재하여야 합니다. `master`는 최종 릴리즈한 안정화 버젼을 위한 브랜치이고, `develop`은 다음 릴리즈를 위해 개발 중인 최신 버젼의 브랜치 입니다.
또한, `feature`는 특정 기능 개발을 위한 브랜치이며, `release`는 릴리즈 점검을 위한 브랜치, `hotfix`는 긴급 버그 픽스를 위한 브랜치입니다.

![](http://nvie.com/img/git-model@2x.png)

## 2. Master Branch와 Develop Branch
- 지속적으로 존재하는 두 개의 중심 브랜치
- master는 최종 배포 완료 상태의 소스코드를 반영하는 브랜치입니다. 
- develop은 다음 릴리즈를 위한 최신 개발 변경사항을 반영하는 브랜치입니다.
- develop이 안정화되고 릴리즈 될 준비가 되었다면 develop의 내용이 master에 머지됩니다.

![](http://nvie.com/img/main-branches@2x.png)


## 3. Feature Branch
![](http://nvie.com/img/fb@2x.png)
- 브랜치 나오는 곳 : `develop`
- 브랜치가 들어가는 곳 : `develop`
- 이름 지정 : `feature-*`
- 새로운 기능을 추가하는 브랜치입니다. 머지를 할때, `feature`의 이력관리를 위해 `git merge --no-ff [branch]`를 이용하여 브랜치에서 머지가 되었음을 기록으로 남겨두기를 권장합니다.

![](http://nvie.com/img/merge-without-ff@2x.png)

- 기능 개발이 완료되면 `develop` 브랜치에 merge하고 `feature` 브랜치는 삭제됩니다.

## 4. Release Branch
- 브랜치 나오는 곳 : `develop`
- 브랜치가 들어가는 곳 : `develop`, `master`
- 이름 지정 : `release-*`
- 새로운 릴리즈를 위한 브랜치입니다. 지금까지 개발한 기능들을 묶어 `develop` 브랜치에서 `release` 브랜치를 따내고, `develop` 브랜치에서는 다음번 릴리즈에서 사용할 기능을 추가합니다. `release` 브랜치에는 긴급 버그 픽스에 대한 부분만 커밋하게되고, 최종적으로 릴리즈가 준비되었다고 생각하면 `master`로 머지를 진행합니다. 이때도 `--no-ff` 옵션을 이용하여 머지하였음을 남깁니다.

## 5. Hotfix Branch
- 브랜치 나오는 곳 : `master`
- 브랜치가 들어가는 곳 : `develop`, `master`
- 이름 지정 : `hotfix-*`
- 배포가 완료된 버젼인 `master`에서 발생한 버그를 긴급하게 수정하기 위해서 이용하는 브랜치입니다. 버그 픽스가 끝나면 `develop`, `master` 브랜치에 동시에 merge시키고 `hotfix` 브랜치는 삭제합니다. 

![](http://nvie.com/img/hotfix-branches@2x.png)


## 6. Github 사용기
Github의 경우 Source Tree, Git Flow과 결부하여 `Pull Request`기능을 주로 이용하였습니다.

## 7. Pull Request
- `Pull Request`란 `feature`, `release`, `hotfix` 브랜치를 이용한 소스코드의 변경사항을 Github 원격저장소의 관리자에게 허락받아 `master`, `develop`와 같은 다른 브랜치에 merge를 요청하는 기능입니다.
- `Create pull request` 버튼을 클릭합니다

![](http://blog.axisj.com/wp-content/uploads/2015/07/scr37-1017x1024.png)

- 상단의 compare는 merge할 대상이며, base는 compare에 의해 merge를 당할 대상입니다. 즉, compare를 base에 합친다는 의미입니다. Title과 Comment 부분에 pull request에 대한 내용을 적습니다.

![](http://blog.axisj.com/wp-content/uploads/2015/07/scr38-1017x1024.png)

- pull request를 하게 되면 원격저장소의 관리자는 `Merge pull request` 버튼을 클릭하여 해당 pull request에 대한 merge 여부를 결정할 수 있습니다. 원격저장소의 관리자가 여러 명일 경우 전체 관리자의 '좋아요' 버튼을 받아서 merge를 결정할 수도 있습니다.

![](https://blog.newrelic.com/wp-content/uploads/addedacommit-1024x768.png)

- 마지막으로, conflict 없이 merge 가 완료되면 `Delete this branch` 버튼을 클릭함으로써 compare에 해당하는 branch를 삭제할 수 있습니다.

![](https://blog.newrelic.com/wp-content/uploads/pullrequestmerged-1024x65.png)

# Source Tree와 Git Flow

## 1. Source Tree에서 Git Flow 적용방법

- 초기화면

![](https://camo.githubusercontent.com/64df38ea710d1c9f1a3a7198fc705f03324691ca/687474703a2f2f696d6775722e636f6d2f315849664347492e6a7067)

- 저장소 생성 창

![](https://camo.githubusercontent.com/9c297d9cd45dd078fba8708e1c0db75281819a8c/687474703a2f2f696d6775722e636f6d2f4d7335484d794b2e6a7067)

- 저장소 생성 후

![](https://camo.githubusercontent.com/9c297d9cd45dd078fba8708e1c0db75281819a8c/687474703a2f2f696d6775722e636f6d2f4d7335484d794b2e6a7067)

- Git Flow를 사용하려면 우측 상단의 "깃 플로우" 버튼을 클릭합니다.

![](https://camo.githubusercontent.com/375db8e5a0f96ee22fbe7f2e44558c02b18c8045/687474703a2f2f696d6775722e636f6d2f4563475069704e2e6a7067)

- 이미 Git Flow 작업중이던 파일은 `master`까지 받아와야 Git Flow 적용이 가능합니다.

![](https://camo.githubusercontent.com/6b928b594343a2409039a947a8a1c615beff8b3c/687474703a2f2f696d6775722e636f6d2f43714f55304a442e6a7067)

- `origin/master` 브랜치로 체크아웃해서 해당 브랜치를 받아옵니다.

![](https://camo.githubusercontent.com/52d2fdc7887e0355391f9503c40220c81d78bbf5/687474703a2f2f696d6775722e636f6d2f3539713345366d2e6a7067)

- 처음으로 Git Flow를 적용했다면 default branch를 `develop`으로 변경해야 합니다.

![](https://camo.githubusercontent.com/35b445abea42a8104dad54cbe89e32b799c40fd6/687474703a2f2f696d6775722e636f6d2f6c5058366b33382e6a7067)

- "확인" 버튼을 누르면 Git Flow가 셋팅됩니다.

![](https://camo.githubusercontent.com/e8fcfa6c20179921fa44597a392d2aac7ab4076c/687474703a2f2f696d6775722e636f6d2f447741725971432e6a7067)

## 2. 새로운 기능 추가

- 우측 상단의 "깃 플로우" 버튼 클릭 후 "새 기능 시작" 버튼을 클릭

![](https://camo.githubusercontent.com/947c49516664790fef2ee16cb57602af4dab81ea/687474703a2f2f696d6775722e636f6d2f766a6a6c3378782e6a7067)

- 새로운 `feature` 브랜치를 생성할 수 있습니다.

![](https://camo.githubusercontent.com/739b10892bf0eb7a6482946dde1446fdb2871d0e/687474703a2f2f696d6775722e636f6d2f573948695463322e6a7067)

- 파일 상태 탭에서 변경 파일을 스테이지로 올릴 수 있습니다. 스테이지에 올린 파일에 대해서 commit을 수행하여 작업내용을 저장할 수 있습니다.

![](https://camo.githubusercontent.com/1c6c5c63b6d1f38e36a9fda558f99afd1735e6e1/687474703a2f2f696d6775722e636f6d2f344f4b366449482e6a7067)

- commit한 후의 모습입니다.

![](https://camo.githubusercontent.com/edf7753048a67674faa43f15bdd46770d8c92a78/687474703a2f2f696d6775722e636f6d2f534f37446173582e6a7067)

- `feature` 브랜치에 대해 상단의 "push" 버튼을 클릭하여 원격저장소에 push할 수 있습니다.

![](https://camo.githubusercontent.com/3a7115c01d35b03a3ede0af6d6a4c6de32efed6b/687474703a2f2f696d6775722e636f6d2f4f6279387254412e6a7067)

- Github Repository의 Pull requests탭에서 "New pull request" 버튼을 클릭합니다.

![](https://camo.githubusercontent.com/9a1cf96a078fa82c232a8273ba290c5850f73d1c/687474703a2f2f696d6775722e636f6d2f6637716a4469562e6a7067)

- base는 merge시 기준이 될 브랜치이며 compare는 merge 후 사라지게 될 브랜치 입니다. base에 `develop`으로 설정해주고 compare에 `feature`로 설정해줍니다. 하단에 base와 compare를 비교해 차이점을 확인할 수 있습니다.

![](https://camo.githubusercontent.com/12c0cbe1db2974fe89b2eaacc9f87c5d8601ef72/687474703a2f2f696d6775722e636f6d2f766d42624d43502e6a7067)

- 제목과 코멘트 부분을 적절히 채우고 "Create pull request" 버튼을 누릅니다.

![](https://camo.githubusercontent.com/04f64f80ccf221cf471fd2488ae05c27f0f3fc2c/687474703a2f2f696d6775722e636f6d2f73314a62304b622e6a7067)

- Conflict이 발생하지 않았다면 "This branch has no conflicts with the base branch"라는 메세지를 볼 수 있습니다.

![](https://camo.githubusercontent.com/e4e24317eb9ec4034c397729c2dccf92803ff895/687474703a2f2f696d6775722e636f6d2f31737a5958554b2e6a7067)

- 원격저장소의 관리자는 코멘트를 달아서 merge에 대한 의사를 표시할 수 있습니다.

![](https://camo.githubusercontent.com/1d49539eebf32d1230d2bd02ec760c72f381bd10/687474703a2f2f696d6775722e636f6d2f66684d334d4e782e6a7067)

- 관리자는 협의하여 merge하는 시점을 정할 수 있고, "Merge pull request" 버튼을 누름으로써 원격저장소에 merge를 수행할 수 있습니다. merge 후에는 "Delete branch"라는 버튼이 생겨 compare인 `feature` 브랜치를 삭제할 수 있습니다.

![](https://camo.githubusercontent.com/6e6a80ba65ba1016f5f9e4b68f434fadce100d3c/687474703a2f2f696d6775722e636f6d2f6c65304b6b41342e6a7067)

- Source Tree에 반영된 모습입니다. merge 후에 해당 브랜치를 삭제하도록 합니다.

![](https://camo.githubusercontent.com/262cce87243732867b9089124af13c5851d34427/687474703a2f2f696d6775722e636f6d2f5a6e48457652522e6a7067)

## 3. 새 릴리즈 추가

- 우측 상단의 "깃 플로우" 버튼 클릭 후 "새 릴리즈 시작" 버튼을 클릭

![](https://camo.githubusercontent.com/947c49516664790fef2ee16cb57602af4dab81ea/687474703a2f2f696d6775722e636f6d2f766a6a6c3378782e6a7067)

- 릴리즈 명으로 브랜치가 하나 생겨납니다.

![](https://camo.githubusercontent.com/6bf22676b60952be6ed5f20300123f3829926916/687474703a2f2f696d6775722e636f6d2f676162784744412e6a7067)

- 릴리즈 할 준비가 완료되었으면 우측 상단의 "깃 플로우"를 클릭한 후 "릴리즈 마무리" 버튼을 클릭합니다.

![](https://camo.githubusercontent.com/292f683fb25fca9d4288532667eb0b9c1ff927ce/687474703a2f2f696d6775722e636f6d2f7977324b4576312e6a7067)

- "릴리즈 마무리"를 클릭하게 되면 Source Tree에서 자동으로 `develop`과 `master`에 태그를 달아 merge를 하고 `release` 브랜치 삭제까지 완료해줍니다.

![](https://camo.githubusercontent.com/d519b1aff2e87b8ea54b76ecd0a356e0ed0d865e/687474703a2f2f696d6775722e636f6d2f64624e613074612e6a7067)

![](https://camo.githubusercontent.com/c3013c5cb144da0ca4611c3c13aa9d7fe3750669/687474703a2f2f696d6775722e636f6d2f6b786c44414c492e6a7067)

- 그 후, `develop`과 `master`, `tag`를 모두 push합니다.

![](https://camo.githubusercontent.com/08f77291754ffae6fac85cf73cb342f3aba124da/687474703a2f2f696d6775722e636f6d2f6a386b6f5a43692e6a7067)

## 4. 새 핫픽스 추가

- 우측 상단의 "깃 플로우" 버튼 클릭 후 "새 핫픽스 시작" 버튼을 클릭

![](https://camo.githubusercontent.com/947c49516664790fef2ee16cb57602af4dab81ea/687474703a2f2f696d6775722e636f6d2f766a6a6c3378782e6a7067)

- 핫픽스 명으로 브랜치가 생성됩니다.

![](https://camo.githubusercontent.com/6ac7ee27f8b2fc167be279f55da3f5e87fda9881/687474703a2f2f696d6775722e636f6d2f3333694d7a6f4e2e6a7067)

- 릴리즈 할 준비가 완료되었으면 우측 상단의 "깃 플로우"를 클릭한 후 "핫픽스 마무리" 버튼을 클릭합니다.

![](https://camo.githubusercontent.com/44284103037744b224a97c937cfa7a6e89c32d72/687474703a2f2f696d6775722e636f6d2f595368756146582e6a7067)

- "핫픽스 마무리" 버튼을 클릭하면 Source Tree에서 자동으로 `develop`과 `master`에 `hotfix`를 동시에 merge 해줍니다.

![](https://camo.githubusercontent.com/44284103037744b224a97c937cfa7a6e89c32d72/687474703a2f2f696d6775722e636f6d2f595368756146582e6a7067)

- 그 후, `develop`과 `master`를 모두 push합니다.

# 참고사이트
- https://blog.newrelic.com/2012/12/19/experimenting-with-github-pull-requests/
- http://learnbranch.urigit.com/
- http://nvie.com/posts/a-successful-git-branching-model/
- http://wiki.nhnent.com/pages/viewpage.action?pageId=241224229