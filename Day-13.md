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

## Map
- map 에 저장되는 데이터는 Key-Value 형식이다
  - key 는 중복이 안된다
  - key 없는 value 는 없다
  - value 없는 key 는 없음
  - value 중복 가능

### HashMap
```java
HashMap<String, String> map = new HashMap<String, String>();
map.put("people", "사람"); // put 메소드 이용하여 map에 String type 의 Key, Value 입력
map.put("baseball", "야구");
```

```java
System.out.println(map.get("people")); // get 메소드를 이용하여 people의 value 출력
```

```java
System.out.println(map.containsKey("people")); // containsKey 메소드는 맵에 해당 키가 있는지 조사하여 결과값을 리턴한다
```

```java
System.out.println(map.remove("people")); // Key 값에 해당되는 아이템(key, value) 삭제한 후 value 값을 리턴한다.
```

```java
System.out.println(map.size()); // size 메소드는 Map의 갯수를 리턴
```

- LinkedHashMap : 입력한 순서대로 데이터 출력
- TreeMap : 입력한 Key의 소트 순으로 데이터 출력