Java example by @parsibox via [#6](https://github.com/dc0d/Roozh/issues/6),

```java
import roozh.main.roozh;
  roozh jCal = new roozh();
        jCal.persianToGregorian(1395, 7, 23);
        System.out.println("miladi: " + jCal.getYear()+" / "+ jCal.getMonth()+" / "+ jCal.getDay());
```