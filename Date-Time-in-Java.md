## Why Date/Time?
* Data Processing and Storage
* User Interface
* Scheduling
* Financial Applications
## OffsetDateTime
* Methods
1. OffsetDateTime.now()
2. OffsetDateTime.now(ZoneId zone)

* Example code:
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

## Calendar
* Example code:
```java
public static void main(String[] args) {
        
        Calendar calendar = Calendar.getInstance();
       
        int year = calendar.get(Calendar.YEAR);
        int month = calendar.get(Calendar.MONTH) + 1;
        int day = calendar.get(Calendar.DAY_OF_MONTH);
        int hour = calendar.get(Calendar.HOUR_OF_DAY);
        int minute = calendar.get(Calendar.MINUTE);
        int second = calendar.get(Calendar.SECOND);
 
    }
```
* Methods:
* Example code:
```java
public static void main(String[] args) {
        Calendar calendar = Calendar.getInstance();

        calendar.add(Calendar.DAY_OF_MONTH, 5);

        calendar.add(Calendar.HOUR_OF_DAY, -2);

        Calendar otherCalendar = Calendar.getInstance();
        otherCalendar.set(2023, Calendar.AUGUST, 31); 

        int comparison = calendar.compareTo(otherCalendar);

        if (comparison < 0) {
           
        } else if (comparison > 0) {
           
        } else {
           
        }

        SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss");
        String formattedDate = sdf.format(calendar.getTime());
    }
```
## LocalDate and LocalTime
* LocalDate

* Example code:
```java
public static void main(String[] args) {
        LocalDate currentDate = LocalDate.now();

        LocalDate specificDate = LocalDate.of(2023, 9, 12);

        int year = specificDate.getYear();
        int month = specificDate.getMonthValue();
        int day = specificDate.getDayOfMonth();

        LocalDate futureDate = currentDate.plusDays(7);

        LocalDate pastDate = currentDate.minusDays(15);

        LocalDate specificDate = LocalDate.of(2023, 9, 12);
        DateTimeFormatter customFormatter = DateTimeFormatter.ofPattern("dd/MM/yyyy");
        String formattedDate = specificDate.format(customFormatter);

        String dateString = "2023-09-12";
        DateTimeFormatter formatter = DateTimeFormatter.ofPattern("yyyy-MM-dd");
        LocalDate parsedDate = LocalDate.parse(dateString, formatter);
    }
```
> Basic standard formats: ISO_DATE("2023-09-12"), BASIC_ISO_DATE("20230912");
* LocalTime
* Example code:
```java
public static void main(String[] args) {
        LocalTime specificTime = LocalTime.of(14, 30);

        int hour = specificTime.getHour();
        int minute = specificTime.getMinute();

        LocalTime modifiedTime = specificTime.plusHours(2).plusMinutes(15);

        int comparison = specificTime.compareTo(modifiedTime);
        if (comparison < 0) {
            
        } else if (comparison > 0) {
            
        } else {
            
        }

        DateTimeFormatter formatter = DateTimeFormatter.ofPattern("HH:mm");
        String formattedTime = specificTime.format(formatter);

        String timeString = "14:30:45";
        DateTimeFormatter formatter = DateTimeFormatter.ofPattern("HH:mm:ss");
        LocalTime parsedTime = LocalTime.parse(timeString, formatter);

    }
```
Basic standard formats: ISO_LOCAL_TIME("14:30:00"), ISO_TIME(""), ISO_LOCAL_TIME_WITH_MILLIS("14:30:00.000"), ISO_LOCAL_TIME_WITH_SECONDS("14:30:00"), ISO_OFFSET_TIME("14:30:00+03:00"), ISO_TIME_NO_SECONDS("14:30")
## LocalDateTime
* Example code:
```java
public class LocalDateTimeExample {
    public static void main(String[] args) {
        LocalDateTime specificDateTime = LocalDateTime.of(2023, Month.SEPTEMBER, 12, 14, 30);

        LocalDateTime modifiedDateTime = specificDateTime.plusYears(3).plusMonths(2);
        System.out.println("Modified DateTime: " + modifiedDateTime);

        if (specificDateTime.isBefore(modifiedDateTime)) {
            
        } else if (specificDateTime.isAfter(modifiedDateTime)) {
            
        } else {
            
        }

        DateTimeFormatter formatter = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss");
        String formattedDateTime = specificDateTime.format(formatter);

        String dateTimeString = "2023-09-12 14:30:00";
        LocalDateTime parsedDateTime = LocalDateTime.parse(dateTimeString, formatter);
    }
```
> Basic standard formats: ISO_DATE_TIME("2023-09-12T14:30:00"), BASIC_ISO_DATE_TIME("20230912T143000")
## ZonedDateTime
* Example code:
```java

public static void main(String[] args) {
        ZoneId zoneId = ZoneId.of("America/New_York");
        LocalDateTime localDateTime = LocalDateTime.of(2023, Month.SEPTEMBER, 12, 14, 30);
        ZonedDateTime specificZonedDateTime = ZonedDateTime.of(localDateTime, zoneId);

        ZonedDateTime otherZonedDateTime = ZonedDateTime.of(localDateTime.plusHours(3), zoneId);
        if (specificZonedDateTime.isBefore(otherZonedDateTime)) {
            
        } else if (specificZonedDateTime.isAfter(otherZonedDateTime)) {
            
        } else {
            
        }

        DateTimeFormatter formatter = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ssXXX");
        String formattedZonedDateTime = specificZonedDateTime.format(formatter);

        String dateTimeString = "2023-09-12 14:30:00-04:00[America/New_York]";
        ZonedDateTime parsedZonedDateTime = ZonedDateTime.parse(dateTimeString, formatter);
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