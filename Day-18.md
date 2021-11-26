# 그림판 구현에 앞서 다시 예제 공부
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

### Canvas
```java
import java.awt.Canvas;
import java.awt.Color;
import java.awt.Frame;

public class CanvasTest {

  public static void main(String[] args) {
    Frame f = new Frame("CanvasTest");
    f.setSize(300, 200);
    f.setLayout(null);

    Canvas c = new Canvas();
    c.setBackground(Color.pink);
    c.setBounds(50, 50, 150, 100);

    f.add(c);
    f.setVisible(true);
  }

}
```
- Canvas
  - Frame 위에 Canvas로 그림을 그리고, 글자를 적을 수 있는 공간을 만든다
  - 주로 그림을 그리거나, 이미지를 위한 공간으로 사용된다
  - 사용자 정의 컴포넌트를 만들 때도 사용된다

### Panel
```java
import java.awt.Button;
import java.awt.Color;
import java.awt.Frame;
import java.awt.Panel;

public class PanelTest {

  public static void main(String[] args) {
    Frame f = new Frame("Panel");
    f.setSize(300, 200);
    f.setLayout(null);

    Panel p = new Panel();
    p.setBackground(Color.lightGray);
    p.setSize(100, 100);
    p.setLocation(50, 50);

    Button ok = new Button("OK");

    p.add(ok);
    f.add(p);
    f.setVisible(true);
  }
}
```
- Panel
  - Panel 백그라운드 색상을 설정할 수 있다
  - 버튼을 패널에 추가하면 버튼은 프레임이 아닌 패널에 위치하게된다
  - Panel은 기본적으로 FlowLayout을 레이아웃 매니저로 사용하기 떄문에 패널에 포함된 버튼의 위치와 크기는 지정해 주지 않아도 된다
  - 버튼이 패널에 포함되어 있을 때, 프레임의 레이아웃 매니저의 영향을 받지 않는다

### ScrollPane

```java
import java.awt.Button;
import java.awt.Color;
import java.awt.Frame;
import java.awt.Panel;
import java.awt.ScrollPane;

public class ScrollPaneTest {

  public static void main(String[] args) {

    Frame f = new Frame("ScrollPaneTest");
    f.setSize(300, 200);

    ScrollPane sp = new ScrollPane();
    Panel p = new Panel();
    p.setBackground(Color.pink);
    p.add(new Button("첫번째"));
    p.add(new Button("두번째"));
    p.add(new Button("세번째"));
    p.add(new Button("네번째"));

    sp.add(p);
    f.add(sp);
    f.setVisible(true);
  }
}
```
- ScrollPane
  - ScrollPane은 다른 컨테이너와는 다르게 하나의 컴포넌트만 포함시킬 수 있다
  - 포함된 컴포넌트의 크기가 ScrollPane 자신보다 클 경우 스크롤바를 이용해서 볼 수 있다.

### Dialog

```java
import java.awt.Button;
import java.awt.Dialog;
import java.awt.FlowLayout;
import java.awt.Frame;
import java.awt.Label;

public class DialogTest {

  public static void main(String[] args) {
    Frame f = new Frame("Parent");
    f.setSize(300, 200);

    Dialog info = new Dialog(f, "Information", true);
    info.setSize(140, 90);
    info.setLocation(50, 50);
    info.setLayout(new FlowLayout());

    Label msg = new Label("This is modal Dialog", Label.CENTER);
    Button ok = new Button("OK");
    info.add(msg);
    info.add(ok);

    f.setVisible(true);
    info.setVisible(true);
  }
}
```
- Dialog
  - 화면에 메시지 창을 보여줄 때 사용된다 (에러 알림, 삭제 하기 전 확인하는 알림)
  - Dialog가 modal(필수응답)인 경우에는 부모로 지정된 Frame은 Dialog가 사라지기 전까 지는 사용할 수 없게 된다. 주로 사용자로부터 중요한 확인을 받아야 할 경우에 사용되며, Dialog의 modal값을 false로 설정한 경우에는 Dialog가 열려있더라도 부모 Frame을 사용할 수 있다.

```java
import java.awt.Button;
import java.awt.Dialog;
import java.awt.FlowLayout;
import java.awt.Frame;
import java.awt.Label;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;

public class DialogTest2 {

  public static void main(String[] args) {
    Frame f = new Frame("Parent");
    f.setSize(300, 200);

    final Dialog info = new Dialog(f, "information", false);
    info.setSize(140, 90);
    info.setLocation(50, 50);
    info.setLayout(new FlowLayout());

    Label msg = new Label("This is modal Dialog", Label.CENTER);
    Button ok = new Button("OK");

    ok.addActionListener(new ActionListener() {
      @Override
      public void actionPerformed(ActionEvent e) {
//        info.setVisible(true); // Dialog를 안보이게 한다
        info.dispose(); // Dialog를 메모리에서 없앤다
      }
    });
    info.add(msg);
    info.add(ok);
    f.setVisible(true);
    info.setVisible(true); // Dialog를 화면에 보이게 한다
  }
}
```
- Dialog 버튼 활성화
  - ok 버튼을 addActionListener 인터페이스를 사용하여 버튼을 활성화한다
  - info.setVisible 이 Dialog를 안 보이게 한다고 하는데 잘 모르겠다
  - info.dispose() Dialog를 ok 버튼을 눌러 없어지면 메모리에서 Dialog를 없앤다

### FileDialog
```java
import java.awt.FileDialog;
import java.awt.Frame;

public class FileDialogTest {

  public static void main(String[] args) {
    Frame f = new Frame("Parent");
    f.setSize(300, 200);

    FileDialog fileOpen = new FileDialog(f, "파일열기", FileDialog.LOAD);

    f.setVisible(true);
    fileOpen.setDirectory("/Users/donggilee/Desktop/codesquad/clonedir/GuiProgram/src/com/donggi");
    fileOpen.setVisible(true);

    // 파일을 선택한 다음, FileDialog의 열기버튼을 누르면,
    // getFile()과 getDirectory()를 이용해서 파일이름과 위치한 디렉토리를 얻을 수 있다.
    System.out.println(fileOpen.getDirectory() + fileOpen.getFile());
  }
}
```
- FileDialog
  - 파일을 열거나 저장할 때 사용하는 Dialog이다
  - getDirectory()와 getFile()을 사용하여 파일 이름과 위치한 디렉토리를 볼 수 있다.
  - 취소 시 null을 반환한다

### Menu
```java

```