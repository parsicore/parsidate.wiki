# `add_days`

# Adds a specified number of days to this `ParsiDate`, returning a new `ParsiDate`.

This operation correctly handles crossing month and year boundaries, including leap years.
It works by converting the `ParsiDate` to its Gregorian equivalent (`NaiveDate`),
performing the day addition using `chrono`'s reliable arithmetic, and then converting
the resulting Gregorian date back to `ParsiDate`.
The input `days` can be positive to move forward in time or negative to move backward.

    
# Arguments

* `days`: The number of days to add. A positive value moves the date forward,a negative value moves it backward.

# Errors

Returns `Err` if:

*   `DateError::InvalidDate`: The starting `ParsiDate` (`self`) is invalid.

*   `DateError::GregorianConversionError`: The initial conversion to Gregorian or the final
conversion back to Persian fails (e.g., due to epoch issues, though unlikely for valid dates).
*   `DateError::ArithmeticOverflow`: The date arithmetic results in a Gregorian date outside
the range supported by `chrono::NaiveDate`, or the final Persian date falls outside the
supported year range [1, 9999].

    
# Examples

```rust

use parsidate::ParsiDate;
let date = ParsiDate::new(1403, 12, 28).unwrap(); // 1403 is a leap year

    
// Add a few days within the same month/year

assert_eq!(date.add_days(1), Ok(ParsiDate::new(1403, 12, 29).unwrap()));
assert_eq!(date.add_days(2), Ok(ParsiDate::new(1403, 12, 30).unwrap())); // Hit leap day

// Add days to cross into the next year

assert_eq!(date.add_days(3), Ok(ParsiDate::new(1404, 1, 1).unwrap())); // 1403/12/30 + 1 day
assert_eq!(date.add_days(10), Ok(ParsiDate::new(1404, 1, 8).unwrap()));

// Subtract days (using negative input)

let date_start_year = ParsiDate::new(1404, 1, 1).unwrap();
assert_eq!(date_start_year.add_days(-1), Ok(ParsiDate::new(1403, 12, 30).unwrap())); // Back to leap day
assert_eq!(date_start_year.add_days(-2), Ok(ParsiDate::new(1403, 12, 29).unwrap()));

// Subtract a larger number of days

assert_eq!(date_start_year.add_days(-366), Ok(ParsiDate::new(1403, 1, 1).unwrap())); // Subtract full leap year

// Example resulting in error (e.g., going before year 1)

let early_date = ParsiDate::new(1, 1, 1).unwrap();
assert!(early_date.add_days(-1).is_err()); // Cannot go before 1/1/1

```