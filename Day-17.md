화요일 공부를 수요일에 한다. 오늘은 오전에도 기절 저녁에도 기절한 날

# Java Awt 이벤트

```java
import java.awt.Button;
import java.awt.Frame;

public class Hello {

  public static void main(String[] args) {
    Frame f = new Frame("Login");
    f.setSize(300, 200);
    f.setLayout(null);

    Button b = new Button("donggi");

    b.addActionListener((e) -> {
      System.out.println("Wow!!");
    });

    b.setSize(100, 30);
    b.setLocation(100, 50);

    f.add(b);
    f.setVisible(true);
  }
}
```
- Button 클래스로 만든 구현체 b에 람다식을 이용해서 이벤트를 주었다
  - ```b.addActionListener((e) -> { System.out.println("Wow!"); });```
  - 위와 같은 낯선 람다식의 코드가 사용되었다.
  - e 는 addActionListener 메소드에 대한 인자값..? **나중에 알면 고쳐야지**

## Override
- 부모 클래스에 있는 메소드를 자식 클래스에서 재정의한다. 
- 부모 클래스의 메소드를 자식 클래스에서 동일한 이름으로 재정의하면, 부모 클래스 메소드를 찾지 않고 자식 클래스의 메소드를 호출한다

```java
public class Human {

  public Human() {
    System.out.println("4. Human class 입니다 ");
  }

  public void method1() {
    System.out.println("5. Human class의 method1입니다");
  }

  public void method2() {
    System.out.println("6. Human class의 method2입니다");
  }
}
```
- 부모 클래스로 만든 Human class이다.
  - 앞에 붙인 번호는 sout으로 출력하면서 어떤 메소드부터 출력되는지 알고 싶어 붙였다.

```java
public class Student extends Human {

  public Student() {
    System.out.println("1. 자식 클래스로 사용 될 Student 클래스입니다");
  }
  @Override
  public void method1() {
    System.out.println("2. 오버라이드 했습니다. 자식 클래스의 method1 입니다.");
  }

  public void method3() {
    System.out.println("3. 자식 클래스의 method3입니다");
  }
}
```
- 자식 클래스로 만든 Student 클래스다.
  - Human 클래스를 상속 받고 있다.
  - method1 메소드를 오버라이드했다.
  - method1 메소드를 호출하게되면, 부모 클래스의 method1 을 찾지 않고 자식 클래스의 method1 을 찾는다.
  - method1 을 실행시키면 자식 클래스에 적힌 sout 내용이 출력된다.

## Adapter

<img width="728" alt="스크린샷 2021-11-24 오전 4 29 12" src="https://user-images.githubusercontent.com/73376468/143090976-070e9b7a-f86b-487f-8859-5ed094b05c5a.png">
