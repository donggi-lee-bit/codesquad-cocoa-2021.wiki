## Java 의 자료구조
(호눅스가 설명한 걸 내가 이해한 걸 기준으로 이야기 할 것이다)
자료구조로 코드 영역, Static, Stack, Heap 영역이 있다.
- 지역변수는 Stack 에 저장된다.
- 모든 객체는 Heap 에 저장된다. <br>

이 두 가지를 알고 있으면 아래 Call by Value 에 대해 이해하기가 어렵지 않다.

## Call by Value, Call by Reference

먼저 Java 에서 결국 Call by Reference 는 없고, Call by Value 만 있다고 보면 된다.<br>
```java
public class Example {

    public static int myDouble(int n) {
        return n * 2;
    }

    public static void main(String[] args) {
        int x = 3;
        int y = myDouble(x);
        System.out.println(x);
        System.out.println(y);
    }
}
```
<p>
x 를 출력하면 3이 나올 것이고, y 를 출력하면 6이 나온다.<br>
<br>
main 메소드를 실행하면 지역변수인 int x 는 stack 에 데이터가 쌓이게 된다.<br>
<br>
그 위로 변수 y 가 쌓이는데 myDouble 메소드는 객체이기 때문에 Heap 영역에 데이터가 존재하지만 <br>
<br>
stack 으로 호출되었다가 return이 되면서 stack 에 쌓였던 myDouble 에 해당하는 데이터는 삭제된다. <br>
</p>

# 배열에서의 Call by Value
그렇다면 배열에서의 값은 어떻게 될까
```java
public class Example {

  public static int foo(int[] arr) {
    return arr[0] = 100;
  }

  public static void main(String[] args) {
    int[] arr = new int[5];
    System.out.println(arr[0]);
    foo(arr);
    System.out.println(arr[0]);
  }
}
```

