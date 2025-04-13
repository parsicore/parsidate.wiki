# `add_months`

# Adds a specified number of months to this `ParsiDate`, returning a new `ParsiDate`.

This operation adjusts the month and, if necessary, the year. A crucial aspect is

**day clamping**: If the original day of the month is greater than the number of days
in the target month (after adding `months_to_add`), the day in the resulting `ParsiDate`
will be set to the last valid day of that target month.
The input `months_to_add` can be positive or negative.

# Arguments

* `months_to_add`: The number of months to add. Positive moves forward, negative moves backward.

# Errors

Returns `Err` if:
*   `DateError::InvalidDate`: The starting `ParsiDate` (`self`) is invalid.
*   `DateError::ArithmeticOverflow`: The calculation results in a year outside the
supported range [1, 9999], or an internal integer overflow occurs during month/year calculation.

# Examples

```rust

use parsidate::ParsiDate;

let date = ParsiDate::new(1403, 1, 31).unwrap(); // Farvardin 31st

// Add 6 months: -> Mehr 30th (month 7 has 30 days, day clamped from 31)
assert_eq!(date.add_months(6), Ok(ParsiDate::new(1403, 7, 30).unwrap()));

// Add 12 months: -> Farvardin 31st of next year
assert_eq!(date.add_months(12), Ok(ParsiDate::new(1404, 1, 31).unwrap()));

// Subtract months (using negative input)
let date_mid = ParsiDate::new(1403, 7, 15).unwrap(); // Mehr 15th
assert_eq!(date_mid.add_months(-7), Ok(ParsiDate::new(1402, 12, 15).unwrap())); // -> Esfand 15th prev year (1402 common)

```