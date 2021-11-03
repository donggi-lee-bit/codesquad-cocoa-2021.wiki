sout 과 log 의 차이점이 궁금했다.

```java
package com.company.RandomChoice;

import java.util.logging.Level;
import java.util.logging.Logger;

public class HelloWorld {

  private final static Logger LOG = Logger.getGlobal();

  public static void main(String[] args) {
    LOG.setLevel(Level.INFO);

    LOG.severe("severe Log");
    LOG.warning("warning Log");
    LOG.info("info Log");

    LOG.info("Hello World!");
  }
}
```