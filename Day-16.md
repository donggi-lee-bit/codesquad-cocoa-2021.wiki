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