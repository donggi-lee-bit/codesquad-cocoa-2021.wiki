## Java의 자료구조
(호눅스가 설명한 걸 내가 이해한 걸 기준으로 이야기 할 것이다) <br>
자료구조로 코드 영역, Static, Stack, Heap 영역이 있다.
- 지역변수는 Stack에 저장된다.
- 모든 객체는 Heap에 저장된다. <br>

이 두 가지를 알고 있으면 아래 Call by Value에 대해 이해하기가 어렵지 않다.

## Call by Value, Call by Reference

먼저 Java에서 결국 Call by Reference는 없고, Call by Value만 있다고 보면 된다.<br>
```java
public class Example {

    public static int myDouble(int n) {
        n = n * 2;
        System.out.println(n); // 6
        return n;
    }

    public static void main(String[] args) {
        int x = 3;
        int y = myDouble(x);
        System.out.println(x); // 3
    }
}
```
<p>
x를 출력하면 3이 나올 것이고, y를 출력하면 6이 나온다.<br>
<br>
main 메소드를 실행하면 지역변수인 int x는 stack에 데이터가 쌓이게 된다.<br>
<br>
그 위로 변수 y가 쌓이는데 myDouble 메소드는 객체이기 때문에 Heap 영역에 데이터가 존재하지만 <br>
<br>
stack으로 호출되었다가 return이 되면서 stack에 쌓였던 myDouble에 해당하는 데이터는 삭제된다. <br>
</p>

# 배열에서의 Call by Value
그렇다면 배열에서의 값은 어떻게 될까
```java
public class Example {

  public static int foo(int[] arr) {
    return arr[0] = 100;
  }

  public static void boo(int[] a) {
    a = new int[3];
    a[0] = 100;
    System.out.println("3. boo에서 print는 : " + a[0]); // 100
  }

  public static void main(String[] args) {
    int[] a = new int[5];
    a[0] = 0;
    System.out.println("1. main에서 지역 변수에 의한 print는 : " + a[0]); // 0
    foo(a);
    System.out.println("2. main에서 foo에 의한 print는 : " + a[0]); // 100
    boo(a);
    System.out.println("4. main에서 boo에 의한 print는 : " + a[0]); // 100
  }
}
```

<p>
첫번째 sout은 0, 두번째 sout은 100으로 출력된다.<br>
foo 메소드는 앞서 이야기한 것처럼 객체이기 때문에 Heap 영역에 
</p>

