갈수록 기록하는 게 적어지고 있는 것 같다
<br>
제대로 작동하는 shell 을 만들자

[pull request 날리는 법](https://wayhome25.github.io/git/2017/07/08/git-first-pull-request-story/)

## pull request, branch 생성
### branch 생성
- cli 을 사용, git checkout -b newbranch
  - -b 는 브런치를 생성하고 해당 브랜치로 이동시켜준다
- git branch -> 현재 가지고 있는 브랜치를 보여준다

### pull request
- newbranch 에 pull request 할 소스파일을 add, commit, push 해준다
  - 여기서 원래 하던곳에 push 해주는 게 아닌, newbranch 에 push 를 해준다

### pr 후 기존 branch 로 돌아가려면
- Merge 할 게 있다면 git pull real-blog(remote 별명)
- 없다면 newbranch를 한번 pull 해야 기존 브랜치로 옮길 수 있다
- pull 해준 뒤 git checkout (-b는 붙이지 않음) 기존브랜치를 입력하여 기존 브랜치로 돌아가준다