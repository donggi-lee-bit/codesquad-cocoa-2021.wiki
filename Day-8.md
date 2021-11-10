**오늘은 시간 분배를 기준으로 하루를 보낼 예정**

# 객체지향 프로그래밍
- System.out.print의 System 또한 class였다.
- instance는 어떤 상태를 가지고 있는 클래스의 복제본을 변수에 담은 것이다. 데이터 타입은 클래스의 이름이된다.

## class
- 메소드로 분리하여 사용했던 것은 하나의 class에 담아주면 class를 호출하여 class 내부 메소드를 불러와서 사용할 수 있게된다.

## 생성자 (constructor), this
- 생성자는 static, return 타입을 지정하지 않는다.
- 초기에 주입할 필요가 있는 값을 전달한다.
- 초기 작업을 수행할 때 쓴다.
<br>
this는
- class가 instance화 되었을 때 instance를 가리키는 특수한 이름이다.

## Interface
- interface는 method의 이름, 파라미터, 리턴 값은 형식은 적지만 실제 내용은 적지 않는다.
- ex) class Concreate implements contract 형식으로 쓰고, Concreate 클래스 내부에서 contract에 대한 메소드를 정의해주어야한다.
- Interface를 서로 다른 클래스에서 정의하게 되면 리턴 값을 다르게 정의해주는등 다양하게 사용할 수 있다.