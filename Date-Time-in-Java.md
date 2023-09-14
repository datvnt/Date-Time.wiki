## Why Date/Time?
* Data Processing and Storage
* User Interface
* Scheduling
* Financial Applications
## OffsetDateTime
1. What is OffsetDateTime?
*  A date-time with an offset from UTC/Greenwich in the ISO-8601 calendar system, such as 2023-12-03T10:15:30+01:00.
* OffsetDateTime is an immutable representation of a date-time with an offset. This class stores all date and time fields, to a precision of nanoseconds, as well as the offset from UTC/Greenwich. For example, the value "2nd October 2023 at 13:45.30.123456789 +02:00" can be stored in an OffsetDateTime.
2. What is ZoneOffset?
* It represents the time zone offset from Coordinated Universal Time (UTC) or Greenwich Mean Time (GMT).
* ZoneOffset is crucial for dealing with time zones
3. Method Summary
* OffsetDateTime.now()
* OffsetDateTime.now(ZoneId zone)
* OffsetDateTime.of(int year, int month, int dayOfMonth, int hour, int minute, int second, int nanoOfSecond, ZoneOffset offset)
* OffsetDateTime.compareTo(OffsetDateTime other)
* OffsetDateTime.plusDays(long days)
* OffsetDateTime.plusHours(long hours)
* OffsetDateTime.plusMinutes(long minutes)
* OffsetDateTime.plusMonths(long months)
3. Example code:
```java
public static void main(String[] args) {
        OffsetDateTime offsetDateTime = OffsetDateTime.now();

        int year = offsetDateTime.getYear();
        int hour = offsetDateTime.getHour();
        ZoneOffset offset = offsetDateTime.getOffset();

        String dateTime = "2023-09-12T14:30:00+03:00";
        DateTimeFormatter formatter = DateTimeFormatter.ofPattern("yyyy-MM-dd'T'HH:mm:ssXXX");
        OffsetDateTime parsedDateTime = OffsetDateTime.parse(inputDateTime, formatter);

        OffsetDateTime offsetDateTime = OffsetDateTime.now();
        DateTimeFormatter formatter = DateTimeFormatter.ofPattern("yyyy-MM-dd'T'HH:mm:ssXXX");
        String formattedDateTime = offsetDateTime.format(formatter);

        OffsetDateTime dateTime1 = OffsetDateTime.now();
        OffsetDateTime dateTime2 = OffsetDateTime.now().plusHours(1);

        boolean isEqual = dateTime1.isEqual(dateTime2);
        boolean isBefore = dateTime1.isBefore(dateTime2);
        boolean isAfter = dateTime1.isAfter(dateTime2);

    }
```

## Date
1. What is Date?
* The Date class is a fundamental part of Java's date and time handling.
* It is part of the java.util package.
* Represents a specific point in time.
2. Method Summary:
* Date.getInstance();
* New DATE
* Date.compareTo(Instant otherInstant)
* Date.equals(Object otherInstant)

3. Example code:
```java
public static void main(String[] args) {
    Date currentDate = new Date();

    SimpleDateFormat sdf = new SimpleDateFormat("dd-MM-yyyy HH:mm:ss");
    String formattedDate = sdf.format(currentDate);

    String dateString = "13-09-2023 14:30:00";
    try {
      Date parsedDate = sdf.parse(dateString);
      System.out.println("Parsed Date: " + parsedDate);
    } catch (Exception e) {
      System.err.println("Error parsing date: " + e.getMessage());
    }

    Date date1 = new Date();
    Date date2 = new Date(currentDate.getTime() + 3600000);
    boolean isEqual = date1.equals(date2);
    int result = date1.compareTo(date2);

    long millisecondsToAdd = 86400000;
    long newTime = currentDate.getTime() + millisecondsToAdd;
    currentDate.setTime(newTime);

    currentDate.setYear(123);
    currentDate.setMonth(0);
    currentDate.setDate(1);
    currentDate.setHours(12);
    currentDate.setMinutes(0);
    currentDate.setSeconds(0);
  }
    
```
4. Recommendation
* For new projects or applications, use the java.time package (LocalDate, LocalTime, Instant, etc.) for modern, thread-safe, and comprehensive date and time handling.

## LocalDate
1. What is LocalDate?
* LocalDate is a part of the java.time package introduced in Java 8.
* Represents a date without a time component.
* Offers modern and comprehensive date handling capabilities.
2. Methods Summary:
* LocalDate.now()
* LocalDate.now(ZoneId zone)
* LocalDate.of(int year, int month, int dayOfMonth)
* LocalDate.minusDays(long daysToSubtract)
* LocalDate.minusMonths(long monthsToSubtract)
3. Example code:
```java
public static void main(String[] args) {
         public static void main(String[] args) {
    LocalDate currentDate = LocalDate.now();

    LocalDate currentDate = LocalDate.of(2023, 21, 13);

    LocalDate futureDate = currentDate.plusDays(7);
    LocalDate pastDate = currentDate.minusDays(30);

    long daysDifference = specificDate.until(currentDate, ChronoUnit.DAYS);

    DateTimeFormatter formatter = DateTimeFormatter.ofPattern("dd-MM-yyyy");
    String formattedDate = currentDate.format(formatter);

    String dateString = "2023-09-13";

    String dateString2 = "2023-09-14";

    LocalDate parsedDate = LocalDate.parse(dateString);
    LocalDate parsedDate2 = LocalDate.parse(dateString2);

  }
    }
```
> Basic standard formats: ISO_DATE("2023-09-12"), BASIC_ISO_DATE("20230912");
## LocalTime
1. what is LocalTime?
* LocalTime is a part of the java.time package introduced in Java 8.
* Represents a time of day without a date component.
* Provides modern and comprehensive time handling capabilities.
2. Methods Summary:
* LocalTime.now()
* LocalTime.now(ZoneId zone)
* LocalTime.of(int hour, int minute)
* LocalTime.plusHours(long hoursToAdd)
* LocalTime.plusMinutes(long minutesToAdd)
3. Example code:
```java
public static void main(String[] args) {
    LocalTime currentTime = LocalTime.now();
    LocalTime specificTime = LocalTime.of(14, 30);

    String timeString = "14:30:00";
    String timeString2 = "16:40:20";
    LocalTime parsedTime = LocalTime.parse(timeString);
    LocalTime parsedTime2 = LocalTime.parse(timeString2);

    LocalTime futureTime = currentTime.plusHours(2).plusMinutes(15);
    LocalTime pastTime = currentTime.minusSeconds(30);

    Duration duration = Duration.between(parsedTime, parsedTime2);
    System.out.println(duration);
    DateTimeFormatter formatter = DateTimeFormatter.ofPattern("HH:mm:ss");
    
    String formattedTime = currentTime.format(formatter);
  }
```

## LocalDateTime
1. What is LocalDateTime?
* LocalDateTime is part of the java.time package introduced in Java 8.
* Represents a date and time without time zone information.
* Offers modern and comprehensive date and time handling capabilities.
2. Methods Summary:
* LocalDateTime.now()
* LocalDateTime.now(ZoneId zone)
* LocalDateTime.of(int year, int month, int dayOfMonth, int hour, int minute)
* LocalDateTime.minusDays(long days)
* LocalDateTime.minusHours(long hours)
3. Example code:
```java
public static void main(String[] args) {
    LocalDateTime currentDateTime = LocalDateTime.now();

    LocalDateTime specificDateTime = LocalDateTime.of(2023, Month.SEPTEMBER, 13, 14, 30);

    LocalDateTime futureDateTime = currentDateTime.plusHours(2).plusMinutes(15);
    LocalDateTime pastDateTime = currentDateTime.minusDays(7);

    DateTimeFormatter formatter = DateTimeFormatter.ofPattern("dd-MM-yyyy HH:mm:ss");
    String formattedDateTime = currentDateTime.format(formatter);

    String dateTimeString = "2023-09-13 14:30:00";
    LocalDateTime parsedDateTime = LocalDateTime.parse(dateTimeString, formatter);

  }
```
## ZonedDateTime
1. What is ZonedDateTime?
* ZonedDateTime is a class introduced in Java 8 as part of the java.time package.
* It represents a date and time with time zone information.
* Enables precise handling of time across different time zones.
2. Methods summary:
* ZonedDateTime.now()
* ZonedDateTime.now(ZoneId zone)
* ZonedDateTime.of(int year, int month, int dayOfMonth, int hour, int minute, int second, int nanoOfSecond, ZoneId zone)
* ZonedDateTime.parse(CharSequence text, DateTimeFormatter formatter)
* ZonedDateTime.minusMinutes(long minutes)
* ZonedDateTime.minusMonths(long months)
3. Example code:
```java
  public static void main(String[] args) {
    ZoneId zoneId = ZoneId.of("America/New_York");
    ZonedDateTime currentDateTime = ZonedDateTime.now(zoneId);

    ZonedDateTime specificDateTime = ZonedDateTime.of(2023, 9, 13, 14, 30, 0, 0, ZoneId.of("Europe/Berlin"));

    ZoneId targetZoneId = ZoneId.of("Asia/Tokyo");
    ZonedDateTime tokyoTime = currentDateTime.withZoneSameInstant(targetZoneId);

    ZonedDateTime futureDateTime = currentDateTime.plusHours(2).plusMinutes(15);
    ZonedDateTime pastDateTime = currentDateTime.minusDays(7);

    DateTimeFormatter formatter = DateTimeFormatter.ofPattern("dd-MM-yyyy HH:mm:ss z");
    String formattedDateTime = currentDateTime.format(formatter);

    String dateTimeString = "2023-09-13T14:30:00+02:00[Europe/Berlin]";
    ZonedDateTime parsedDateTime = ZonedDateTime.parse(dateTimeString, formatter);
  }

```
> basic standard formats: ISO_ZONED_DATE_TIME("2023-09-12T14:30:00+03:00[Europe/Istanbul]")
## How to define system default timezone
> Get default zoneId:
* Example code:
```java
public class DefaultTimeZoneExample {
    public static void main(String[] args) {
        ZoneId defaultZoneId = ZoneId.systemDefault();
    }
}
```
> Set default zoneId:
## ZoneId list
* Example code:
```java

ZoneId.getAvailableZoneIds();

```
