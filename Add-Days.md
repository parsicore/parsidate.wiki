# `add_days` Method 

Adds a specified number of days to this `ParsiDate`, returning a new `ParsiDate`. Handles positive and negative day counts.

## Description

This method calculates the date that occurs a specified number of days after or before the current `ParsiDate` instance. It correctly handles crossing month and year boundaries, including the complexities introduced by Persian leap years.

The operation relies on a robust conversion strategy:
1.  The current `ParsiDate` is first validated.
2.  It is then converted to its equivalent Gregorian date (`chrono::NaiveDate`).
3.  The day addition (or subtraction, if `days` is negative) is performed using the reliable date arithmetic capabilities of the `chrono` library on the `NaiveDate`.
4.  The resulting Gregorian date is converted back into a `ParsiDate`.

This approach ensures accurate calculations across different calendar structures.

## Arguments

*   `days`: The number of days to add (`i64` or similar signed integer type).
    *   A positive value moves the date forward in time.
    *   A negative value moves the date backward in time.

## Returns

*   `Ok(ParsiDate)`: If the starting date is valid and the calculation results in a valid `ParsiDate` within the supported year range (typically 1-9999), returns the new `ParsiDate` instance wrapped in `Ok`.
*   `Err(DateError::...)`: Returns an error if any step of the process fails:
    *   `DateError::InvalidDate`: If the starting `ParsiDate` instance (`self`) fails its internal validity check.
    *   `DateError::GregorianConversionError`: If the initial conversion from `ParsiDate` to `chrono::NaiveDate` fails, or if the final conversion from the resulting `chrono::NaiveDate` back to `ParsiDate` fails. This is unlikely for valid starting dates but could theoretically happen with dates near the epoch boundary or if internal conversion logic fails.
    *   `DateError::ArithmeticOverflow`: If the date arithmetic performed on the `chrono::NaiveDate` results in a date outside the range supported by `chrono`, or if the final `ParsiDate` resulting from the conversion falls outside the library's supported year range (e.g., calculating a date before year 1 or after year 9999).

## Examples (Rust)

```rust
use parsidate::{ParsiDate, DateError}; // Assuming these types exist

let date = ParsiDate::new(1403, 12, 28).unwrap(); // Esfand 28th, 1403 (1403 is a leap year)

// --- Adding Days (Positive Input) ---

// Add 1 day (still in Esfand)
assert_eq!(
    date.add_days(1),
    Ok(ParsiDate::new(1403, 12, 29).unwrap()) // -> 1403-12-29
);

// Add 2 days (lands on the leap day)
assert_eq!(
    date.add_days(2),
    Ok(ParsiDate::new(1403, 12, 30).unwrap()) // -> 1403-12-30
);

// Add 3 days (crosses into the next year, 1404)
assert_eq!(
    date.add_days(3),
    Ok(ParsiDate::new(1404, 1, 1).unwrap()) // -> 1404-01-01
);

// Add 10 days
assert_eq!(
    date.add_days(10),
    Ok(ParsiDate::new(1404, 1, 8).unwrap()) // -> 1404-01-08 (30-28=2 days left in 1403, need 8 more)
);


// --- Subtracting Days (Negative Input) ---

let date_start_next_year = ParsiDate::new(1404, 1, 1).unwrap(); // Farvardin 1st, 1404

// Subtract 1 day (goes back to the leap day of 1403)
assert_eq!(
    date_start_next_year.add_days(-1),
    Ok(ParsiDate::new(1403, 12, 30).unwrap()) // -> 1403-12-30
);

// Subtract 2 days
assert_eq!(
    date_start_next_year.add_days(-2),
    Ok(ParsiDate::new(1403, 12, 29).unwrap()) // -> 1403-12-29
);

// Subtract a full leap year (366 days)
assert_eq!(
    date_start_next_year.add_days(-366),
    Ok(ParsiDate::new(1403, 1, 1).unwrap()) // -> Should be 1403-01-01
);

// Subtract a full common year (365 days) from start of 1403
let date_start_1403 = ParsiDate::new(1403, 1, 1).unwrap();
assert_eq!(
    date_start_1403.add_days(-365),
    Ok(ParsiDate::new(1402, 1, 1).unwrap()) // -> 1402-01-01 (1402 is common)
);


// --- Example Resulting in Error (Out of Range) ---

let earliest_date = ParsiDate::new(1, 1, 1).unwrap(); // First supported date

// Subtracting 1 day goes before the supported year 1
let result = earliest_date.add_days(-1);
assert!(result.is_err());
// Depending on implementation, the error might be ArithmeticOverflow or GregorianConversionError
// assert!(matches!(result, Err(DateError::ArithmeticOverflow) | Err(DateError::GregorianConversionError)));

// Adding days to exceed the max year (assuming 9999) might also error
// let latest_date = ParsiDate::new(9999, 12, 29).unwrap(); // Assuming 9999 is common
// assert!(latest_date.add_days(1).is_err()); // Might result in year 10000