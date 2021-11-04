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
main 메소드를 실행하면 지역변수인 int x는 숫자 3을 가지고있다. x는 stack에 데이터가 쌓이게 된다.<br>
<br>
그 위로 변수 y에는 값이 6을 갖게 되는데 myDouble 메소드가 객체이기 때문에 Heap 영역에 데이터가 존재하지만 <br>
<br>
stack으로 호출되었다가 return 6을 반환하면서 stack에 쌓였던 myDouble에 해당하는 데이터는 삭제된다. <br>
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
    a[0] = 0;
    boo(a);
    System.out.println("4. main에서 boo에 의한 print는 : " + a[0]); // 0
  }
}
```

<p>
첫번째 sout은 0을 출력하는데, 배열을 선언 할 때 new 로 선언하게 되면 배열의 인덱스가 각각 0으로 초기화되어서 생성된다.<br>
두번째 sout은 foo 메소드에 의해서 인덱스 0의 값이 0에서 100으로 초기화된다.<br>
이 때 앞서 이야기한 것처럼 배열 또한 객체이기 때문에 Heap 영역에 데이터가 저장되지만 main 메소드에서 호출되었을 때 <br>
stack에 데이터가 저장되지만 return 값을 반환하면서 stack에서 foo의 데이터는 사라진다.<br>
<br>
boo 메소드가 호출되었을 때 메소드 내에 있는 print는 a[0]이 100으로 출력되지만<br>
main에서 boo가 호출되었지만 4번째 print가 0을 출력하는 건, <br>
boo 메소드에서 배열 a는 main의 배열 a와는 전혀 다른 변수이다.<br>
main에 있는 배열 a에는 boo 메소드가 아무 영향을 주지 않았기 때문이다.<br>
</p>

***

<p>
String은 값을 바꿀 수 없다(?)<br>
이터뮬 뭐였는데<br>
int x = 3;<br>
x = 4;<br>
는 바뀌지만<br>
String str = "야";<br>
str = "뭐";<br>
이건 다른 주소값을 가진 str 에 뭐라는 값이 들어갔다.<br>
두 개의 str 주소값이 생긴것이고, 앞의 str은 garbage data가 되어서 GC가 처리한다.<br>
</p>

# 객체지향스럽게 코드 짜보기

**어제는 구현이 목적이었다면 오늘은 자바스럽게 만들어보자 결심**
- 처음엔 main 메소드에 다 구겨서 만들었지만 하나의 메소드는 하나의 기능만 하게끔 하기 위해 조금씩 나눠보았다.
- 생년월일을 입력받아 인디언 이름 만드는 과제를 했다.
- 메소드를 만들 때 입력받을때와 출력을 어떻게 할 지를 차근차근 고민했다.
- 하나의 값이 아닌 여러개의 값도 출력해보려고 했다.
- 메소드를 나누고 나눈 것 중 중복되는 기능이면 하나로 합치려 했다.
- 처음 동작했을 때보다 여러 값을 넣다보니 잘못된 게 있어서 수정했다.
- 아직까지 예외처리가 다 된 건 아니나 하나씩 해 나갈것이다.

