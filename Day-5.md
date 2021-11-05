오늘은 금요일
- 공부할 키워드
  - Java Lts
  - stream
  - enum
  - gist 사용법

### Java LTS (Long-term support)
- LTS는 일반적인 경우보다 장기간에 걸쳐 지원하도록 특별히 고안된 소프트웨어의 버전 또는 에디션.<br>
- JDK 8, 11이 LTS 지원 버전

### Stream
- Stream과 Collection의 차이는 데이터 계산을 하는 시점
  - Stream은 요청이 왔을 때만 요소를 계산을 하는 고정된 자료구조
  - Collection은 현재 자료구조가 포함하는 모든 데이터를 메모리에 저장하는 자료구조

```java
public class Example {

  public static void main(String[] args) {
    List<Integer> list = new ArrayList<>();
    list.add(1);
    list.add(1);
    list.add(2);
    list.add(2);
    list.add(3);
    list.add(4);
    list.add(5);
    // true를 반환하는 모든 요소를 포함하는 스트림을 반환
    List<Integer> results = list.stream()
        .filter(i -> i > 0)
        .collect(Collectors.toList());
    // 중복제거
    List<Integer> filtered = list.stream()
        .distinct()
        .collect(Collectors.toList());
    // 중복제거
    Set<Integer> filtered2 = list.stream()
        .collect(Collectors.toSet());

    // 매핑 Integer Stream 을 String Stream 으로 변환한다는데 아직 잘 모르겠는데.
    List<String> strList = list.stream()
        .map(i -> Integer.toString(i))
        .collect(Collectors.toList());
    // 인수로 전달받은 프리디케이트가 하나라도 true면, true 반환
    boolean a = list.stream()
        .anyMatch(i -> i > 4);

    boolean b = list.stream()
        .anyMatch(i -> i > 5);
    //true를 반환하는 요소가 존재하지 않는 경우, true
    boolean c = list.stream()
        .noneMatch(i -> i > 4);

    boolean d = list.stream()
        .noneMatch(i -> i > 5);
    //findFirst, stream의 첫번째 요소를 찾아 반환.
    int num = list.stream()
        .findFirst()
        .get();
    /* stream의 데이터를 변환하지 않고, 더하거나 빼는 등의 연산을 수행하여 하나의 값으로 만든다.
    Optional<Integer> sum = list.reduce(0, (re, du) -> {
          System.out.println("re : " + a + "\n b : " + du + "\n");
        });

     */

    System.out.println("results : " + results);
    System.out.println("filtered : " + filtered);
    System.out.println("filtered2 : " + filtered2);
    System.out.println("strList : " + strList);
    System.out.println("anyMatch a : " + a);
    System.out.println("anyMatch b : " + b);
    System.out.println("noneMatch c : " + c);
    System.out.println("noneMatch d : " + d);
    System.out.println("findFirst num : " + num);
    //System.out.println("reducing sum : " + sum);
  }

}
```
[Stream 참조한 곳](https://galid1.tistory.com/674)

### Enum
- Enumeration, 열거형이라고 불리며, 서로 연관된 상수들의 집합을 말한다.
- 자바에서 final static String, int 같은 기본자료형의 값을 Enum으로 대체하여 사용할 수 있다.
- 더 해야함

---
- 공부해야할 keyword
  - stream reduce 
  - enum