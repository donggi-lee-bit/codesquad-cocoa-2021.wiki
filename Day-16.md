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

## 스레드 종료
- 스레드를 종료시키는 방법은 두 가지가 있다
  - boolean 플래그
  - interrupt()

```java
public class KillThread {
    public static void main(String[] args) {

        ExampleThread thread1 = new ExampleThread("Thread One");
        ExampleThread thread2 = new ExampleThread("Thread Two");

        try {
            Thread.sleep(6);
            thread1.thread.interrupt();
            thread2.thread.interrupt();
            Thread.sleep(8);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }


        System.out.println("**Exiting the main Thread**");

    }
}


class ExampleThread implements Runnable {
    private String name;
    Thread thread;

    ExampleThread(String name) {
        this.name = name;

        thread = new Thread(this, name);
        System.out.println("Created Thread: " + thread);

        thread.start();
    }

    @Override
    public void run() {

        while (!thread.isInterrupted()) {
            System.out.println(name + " is running");
        }

        System.out.println(name + " has been Stopped.");

    }
}
```
[소스코드 출처](https://www.delftstack.com/ko/howto/java/kill-thread-java/#:~:text=Java%EC%97%90%EC%84%9C%20interrupt()%20%EB%A5%BC%20%EC%82%AC%EC%9A%A9%ED%95%98%EC%97%AC%20%EC%8A%A4%EB%A0%88%EB%93%9C%20%EC%A2%85%EB%A3%8C%20%EB%98%90%EB%8A%94%20%EC%A4%91%EC%A7%80,-%EC%97%AC%EA%B8%B0%EC%84%9C%EB%8A%94%20%EC%9D%B4%EC%A0%84%20%EC%98%88%EC%A0%9C&text=%EB%91%90%20%EC%8A%A4%EB%A0%88%EB%93%9C%EB%A5%BC%20%EB%AA%A8%EB%91%90%20%EC%A4%91%EC%A7%80,%ED%95%98%EC%97%AC%20%EC%8A%A4%EB%A0%88%EB%93%9C%EB%A5%BC%20%EC%A2%85%EB%A3%8C%ED%95%A9%EB%8B%88%EB%8B%A4.)
- 위 코드는 interrupt()를 사용하는 소스코드이고 구글링해서 가져왔다
  - interrupt() 메소드는 스레드가 일시 정지 되어있을 때 InterruptedException 예외를 발생시키는 역할을 한다
  - 해당 메소드를 사용하기 위해서는 종료하고 싶은 메소드가 일시 정지 되어있어야 정지가 가능하다
  - 스레드가 실행 대기 또는 실행 중일 때 interrupt() 메소드가 실행되면 InterruptedException 예외가 발생하지 않고, 스레드가 나중에 일시 정지가 되면 InterruptedException 예외가 발생한다

### 한글 시계 스레드 정지
- 구현한 한글 시계의 정지 구현이 안 된다
  - "q"를 입력하면 스레드를 정지하고 싶었다
  - "q"를 입력해도 정지가 되지 않고 계속 스레드가 작동된다.