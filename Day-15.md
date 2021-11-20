오늘은 금요일 ^_^ ㅠ
# Interface

- List는 Interface로 변하지 않는 것이라고 알고 있으면 좋다. LinkedList, Vector, ArrayList 등 이러한 구현체를 Interface인 List를 이용해 여러개 만들 수 있다.
- 구현체는 변하지 않는다고 한 Interface를 의존하고 있다
  - 이렇게 하는 이유는
  - 변경에 유연할 수 있고,
  - 구현체가 바뀌더라도 변하지 않는 Interface에 의존하고 있기 때문에 큰 영향을 받지 않을 수 있다

## Interface의 장점
- 유연하다
  - Client 즉 사용자는 Interface를 알고 구현체 또한 Interface 를 알고있다
  - 변화가 생겼을 때 Interface 사용함으로서 연쇄적인 작용을 덜 받을 수 있다

## Interface의 단점
- 클래스가 많아질 수 있다















## List<Integer> 값을 합치는 방법
- Integer로 구성된 list는 아래와 같이 stream 기법을 사용하면 된다.
```java
리스트.stream().mapToInt(Integer::intValue).sum();
```

