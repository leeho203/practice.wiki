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