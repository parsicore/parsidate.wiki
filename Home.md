# Welcome To Parsidate Wiki
![Parsidate Image](https://github-production-user-asset-6210df.s3.amazonaws.com/16174381/433132682-5965ec63-fd01-4e92-a84d-2762ca7cd8a5.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20250413%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20250413T123754Z&X-Amz-Expires=300&X-Amz-Signature=7f68f5b834f09b4abb219ca900509ba878c752870e974bee590d5d736aea8ccb&X-Amz-SignedHeaders=host)


This crate provides comprehensive functionality for working with the Persian (Jalali or Shamsi) calendar system.

 It allows for:

 *   **Conversion:** Seamlessly convert dates and date-times between the Gregorian and Persian calendars.
 *   **Validation:** Check if a given year, month, day and date-times combination forms a valid Persian date.
 *   **Formatting:** Display Persian dates and times in various predefined formats ("short", "long", "iso") and using custom `strftime`-like patterns.
 *   **Parsing:** Parse strings into `ParsiDate` or `ParsiDateTime` objects based on specified formats.
 *   **Date Arithmetic:** Add or subtract days, months, and years from a date.
 *   **Leap Year Calculation:** Determine if a Persian or Gregorian year is a leap year (using a common 33-year cycle approximation for Persian).
 *   **Weekday Calculation:** Find the Persian name for the day of the week.
 *   **Ordinal Day Calculation:** Get the day number within the year (1-366).
 *   **Helper Functions:** Easily get the first/last day of the month/year or manipulate date/time components.
 *   **Current Date:** Get the current system date as a `ParsiDate`.
 *   **Serde Support:** Optional serialization/deserialization using the `serde` feature.

 It relies on the `chrono` crate for underlying Gregorian date representations, current time, and some calculations.