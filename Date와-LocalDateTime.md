```java

package com.nhndnt.myproject;

import java.text.SimpleDateFormat;
import java.util.Date;

import org.joda.time.LocalDateTime;
import org.junit.Test;

public class DateTimeTest {

	@Test
	public void jodaTimeTest() {
		Date today = new Date();
		Date sevenDaysAfterToday = new Date(today.getTime() + 1000 * 60 * 60 * 24 * 6);
		SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd");
		System.out.println(sdf.format(today));
		System.out.println(sdf.format(sevenDaysAfterToday));

		LocalDateTime ldt = new LocalDateTime();
		System.out.println(ldt.toLocalDate());
		System.out.println(new LocalDateTime(System.currentTimeMillis() + 1000 * 60 * 60 * 24 * 6).toLocalDate());

	}
}

```

## java `Date`타입을 mysql `DateTime`타입으로 변경하기

1. mysql에서 `STR_TO_DATE()`, `DATE_FORMAT()` 함수쓰기

2. mybatis에서 resultMap property의 `jdbc_type` 조정

3. java에서 `jodaTime` 쓰기
