4주차 월요일입니다

# 한글시계에 스레드 추가
- 현재 시간을 한 번만 출력하고 프로그램이 종료되었던 한글 시계를 4초에 한 번씩 출력이 되게끔 했다.

## Thread 클래스를 상속
```java
public class MyThread extends Thread {

  public void run() {

    while (true) {
      MyClock.clock();
      try {
        Thread.sleep(4000);
      } catch (InterruptedException e) {

      }
    }
  }
}
```
- Thread 클래스를 상속 받을 클래스를 하나 만들었다
  - run() 메소드를 만든다
  - while문 내부에 try catch를 사용해서 한글 시계를 실행시킨다
  - 시계는 4초에 한 번씩 실행되고 나머지 시간동안 실행 대기 상태가 된다.

```java
private void clock(String s) {

    MyThread th = new MyThread();
    if (s.equals("clock")) {
      th.start();
    }
  }
```
- 스레드를 실행 시키는 메소드다
  - 클래스를 인스턴스로 가져온다
  - "clock" 이라는 String이 들어오면 스레드를 start() 메소드를 이용해서 실행시킨다
