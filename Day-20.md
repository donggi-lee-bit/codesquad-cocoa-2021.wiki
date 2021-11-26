# 알고리즘 데이이지만 알고리즘을 두 문제 밖에 풀지 않은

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
  - 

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