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