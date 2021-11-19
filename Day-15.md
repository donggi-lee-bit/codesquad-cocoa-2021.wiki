오늘은 금요일 ^_^ ㅠ

## List<Integer> 값을 합치는 방법
- Integer로 구성된 list는 아래와 같이 stream 기법을 사용하면 된다.
```java
리스트.stream().mapToInt(Integer::intValue).sum();
```