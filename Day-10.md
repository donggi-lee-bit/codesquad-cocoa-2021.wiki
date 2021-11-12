# 예외처리
## StringTokenizer
- 지정한 구분자로 문자열을 나누어주는 클래스
- 나눠진 요소가 Token

### hasMoreElements(), hasMoreTokens()
- 객체에 토큰이 남아있다면 True, 없다면 False를 반환한다.

### nextToken()
- 조건을 만족할 때까지 계속 다음 토큰을 읽는다.

## throws 예외이름
- 예외처리가 필요한 메소드 뒤에 throws '예외이름'을 쓰면, 해당 메소드를 사용하고 있는 쪽에서 예외처리하게한다. 이걸 해주지 않으면 결국 error가 발생한다
- throws는 예외처리를 여기말고 다른데서 하게끔 미룬다(?) 던져준다.

## try catch
```java
public class ExceptionApp {

  public static void main(String[] args) {
    System.out.println(1);
    int[] scores = {10, 20, 30};
    try {
      System.out.println(2);
      System.out.println(scores[3]);
      System.out.println(3);
      System.out.println(2 / 0);
      System.out.println(4);
    } catch (ArithmeticException e) {
      System.out.println("잘못된 계산입니다. ");
    } catch (ArrayIndexOutOfBoundsException e) {
      System.out.println("없는 값을 찾고있네요. ");
    }
    System.out.println(5);

  }
```
- try 가 실행되다 catch에 걸리는 게 생기면 그 뒤 코드들은 실행되지 않는다.

### Exception
- 여러 에러메세지의 조상격인 Exception을 사용하면 여러 에러를 한번에 처리할 수 있다.

### Exception e
- Exception은 데이터 타입이기때문에 변수를 하나 만들어줘서 사용한다.
- e.getMessage()를 사용하면 어느 부분이 에러를 발생시키는지 출력하여 볼 수 있다.
- e.printStackTrace()는 빨간색으로 나오는 에러 메세지를 그대로 출력해준다. 또한 그 뒤 코드도 실행된다.

### Checked Exception, Unchecked Exception
- 선제적으로 예외처리를 해줘야하는 것들이 있다. 그런 걸 Checked Exception이라고 한다.

### try with resource
- Java 7부터 생긴 AutoCloseable이 클래스에 포함되어있으면 try with resource 문법을 사용할 수 있다.
- FileWriter 클래스를 사용하고 close()를 해줘야하는데 try with resource 문법을 사용하면 자바가 내부에서 자동으로 처리해준다.

## Argument & Parameter
### 매개변수(parameter)란 함수의 정의에서 전달받은 인수를 함수 내부로 전달하기 위해 사용하는 변수
### 인수(argument)란 함수가 호출될 때 함수로 값을 전달해주는 값.
[참조 사이트](http://tcpschool.com/javascript/js_function_parameterArgument)