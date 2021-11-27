# 알고리즘 데이

## Leetcode 

### Two Sum
```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

public class TwoSum {
  public static int[] twoSum(int[] nums, int target) {
    for (int i = 0; i < nums.length; i++) {

      for (int j = i + 1; j < nums.length; j++) {
        if (target == nums[i] + nums[j]) {
          return new int[]{i, j};
        }
      }
    }
    return new int[2];
  }


  public static void main(String[] args) {
    List<Integer> numArr = new ArrayList<Integer>();
    numArr.add(2);
    numArr.add(7);
    numArr.add(11);
    numArr.add(15);

    int[] numArr2 = new int[]{2, 7, 11, 15};
    int target = 18;
    System.out.println(Arrays.toString(twoSum(numArr2, target)));

  }
}
```
- Two Sum (target 의 숫자가 되게끔 nums 의 숫자들을 조합하는 문제)
  - 왠지 쉽다했으나 이 문제는 푸는 과정이 중요하다고 한다.
  - 이런 쉬운 문제는 제출 시 속도(?)가 0ms가 나오는 게 이상적인 방법이라고 한다
  - 추후에 다시 코드를 고민해볼 문제

### Reverse Integer
```java
public class ReverseInteger {
  public static long reverse(int x) {

    long res = 0;
    int minus_flag = (x > 0 ? 1 : -1);
    int absX = Math.abs(x);

    while(absX > 0 ){
      long num = absX % 10;
      absX /= 10;
      res = res * 10 + num;
      if(res > Integer.MAX_VALUE){
        return 0;
      }
    }
    res *= minus_flag;
    return res;
  }

  public static void main(String[] args) {
    int num = -1234;
    System.out.println(reverse(num));
  }
}
```
- Reverse Integer
  - Long 타입을 안 쓰면 나는 풀리지 않았는데 알고보니 문제에서 볼드체로 Long을 쓰지 말라고 되어있었다
  - 문제를 좀 더 꼼꼼히 읽어야한다는 걸 느꼈다