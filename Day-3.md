### 2-0 : 랜덤 뽑기 (깃에 푸쉬하다가 파일 날라감.. 바로 깃 인강 구매했다) -> 다시 살려냄

배열을 만들어 각각의 인덱스에 문자열을 넣었다.
-> List 로 수정하는 게 좋다는 피드백과 add 사용하는 법 찾기

랜덤 뽑기 시, 중복 제거가 잘 안됨.
-> 

### Java Collection

Collection - 순서나 집합의 저장공간
    - List : 순서가 있는 저장공간
        - ArrayList : 순서가 있고, 중복 데이터를 허용한다.
        - LinkedList
        - Vector  
    - Set : 집합적 저장공간
        - HashSet : 순서가 없고, 중복 데이터를 허용하지 않는다.
        - TreeSet

    - Queue 

    - Map

### sout 과 log 차이

```java
package com.company.RandomChoice;

import java.util.logging.Level;
import java.util.logging.Logger;

public class HelloWorld {

  private final static Logger LOG = Logger.getGlobal();

  public static void main(String[] args) {
    LOG.setLevel(Level.INFO);

    LOG.severe("severe Log");
    LOG.warning("warning Log");
    LOG.info("info Log");

    LOG.info("Hello World!");
  }
}
```
아직 이미지 추가하는 방법을 잘 모르겠다.
Hello World! 에 해당하는 줄을 이야기하자면
11월 03, 2021 2:12:58 오후 com.company.RandomChoice.HelloWorld main
INFO: Hello World!
이렇게 출력된다.

System.out 으로 로그를 찍을 경우 에러 발생 시추적할 수 있는 정보가 없다.
협업하는 개발자들을 위해 로깅 라이브러리를 사용해야 할 필요가 있다.
로그를 따로 설정할 수도 있는데 이건 추후에 공부할 예정이다.
