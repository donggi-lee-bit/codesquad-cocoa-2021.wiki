# 수요일 화요일 Adapter 에 대해서 좀 더 보고 Day 17에 정리하고 시작하자

## 자바의 정석 Awt

### TextArea

```java
import java.awt.FlowLayout;
import java.awt.Frame;
import java.awt.TextArea;

public class TextAreaTest {

  public static void main(String[] args) {
    Frame f = new Frame("Comments");
    f.setSize(400, 220);
    f.setLayout(new FlowLayout());

    TextArea comments = new TextArea("하고 싶은 말을 적으세요.", 10, 50);

    f.add(comments);
    comments.selectAll(); // TextArea의 text 전체가 선택 되도록 한다.
    f.setVisible(true);
  }
}
```
- TextArea는 여러 줄의 text를 입력하고 보여줄 수 있는 편집가능한 컴포넌트
- 스크롤바를 이용하면 더 많은 양의 text 담을 수 있다

### Scrollbar
```java
import java.awt.Frame;
import java.awt.Scrollbar;

public class ScrollbarTest {

  public static void main(String[] args) {
    Frame f = new Frame("Scrollbar");
    f.setSize(300, 200);
    f.setLayout(null);

    Scrollbar hor = new Scrollbar(Scrollbar.HORIZONTAL, 0, 50, 0, 100);
    hor.setSize(100, 15);
    hor.setLocation(60, 30);
    Scrollbar ver = new Scrollbar(Scrollbar.VERTICAL, 50, 20, 0, 100);
    ver.setSize(15, 100);
    ver.setLocation(30, 30);

    f.add(hor);
    f.add(ver);
    f.setVisible(true);
  }
}
```
- Scrollbar
  - Scrollbar는 위의 TextArea와 같이 사용하면 더 많은 text를 담을 수 있게 해준다.
  - 볼륨설정, 속도조절, 색상 선택에도 사용 가능하다