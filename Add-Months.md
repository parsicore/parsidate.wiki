# `add_months` Method 

Adds a specified number of months to this `ParsiDate`, returning a new `ParsiDate`. Handles positive/negative inputs and day clamping.

## Description

This method calculates the date that occurs a specified number of months after or before the current `ParsiDate` instance. It adjusts the month and, if necessary, the year component accordingly.

The input `months_to_add` can be positive to move forward in time or negative to move backward.

A crucial behavior of this method is **day clamping**: If the day of the month in the original date (`self.day()`) is greater than the number of days allowed in the calculated target month (after adding/subtracting `months_to_add`), the day in the resulting `ParsiDate` will be adjusted downwards ("clamped") to the last valid day of that target month.

## How it Works

1.  **Validation:** Checks if the starting `ParsiDate` (`self`) is valid.
2.  **Month/Year Calculation:** Calculates the target month and year by adding `months_to_add` to the current month, handling year rollovers correctly (both forward and backward).
3.  **Day Determination (with Clamping):**
    *   Determines the maximum number of days in the target month of the target year (e.g., 31, 30, or 29/30 for Esfand).
    *   Compares the original day (`self.day()`) with this maximum.
    *   If `self.day()` is greater than the maximum days allowed, the resulting day is set to the maximum days (clamped).
    *   Otherwise, the resulting day is set to `self.day()`.
4.  **Construction:** Creates the new `ParsiDate` with the calculated target year, target month, and (potentially clamped) day.

## Arguments

*   `months_to_add`: The number of months to add (`i32` or similar signed integer type).
    *   A positive value moves the date forward.
    *   A negative value moves the date backward.

## Returns

*   `Ok(ParsiDate)`: If the starting date is valid and the calculation results in a valid `ParsiDate` within the supported year range (typically 1-9999), returns the new `ParsiDate` instance (with potentially clamped day) wrapped in `Ok`.
*   `Err(DateError::...)`: Returns an error if any step fails:
    *   `DateError::InvalidDate`: If the starting `ParsiDate` instance (`self`) fails its internal validity check.
    *   `DateError::ArithmeticOverflow`: If the month/year calculation results in a year outside the supported range [1, 9999], or if an internal integer overflow occurs during the calculation (less likely with standard types).

## Examples (Rust)

```rust
use parsidate::{ParsiDate, DateError}; // Assuming these types exist

let date = ParsiDate::new(1403, 1, 31).unwrap(); // Farvardin 31st, 1403 (1403 is leap)

// --- Adding Months ---

// Add 1 month: -> Ordibehesht (Month 2, 31 days). Day 31 is valid, no clamp.
assert_eq!(
    date.add_months(1),
    Ok(ParsiDate::new(1403, 2, 31).unwrap())
);

// Add 6 months: -> Mehr (Month 7, 30 days). Original day 31 > 30, so clamped to 30.
assert_eq!(
    date.add_months(6),
    Ok(ParsiDate::new(1403, 7, 30).unwrap()) // Day clamped to 30
);

// Add 11 months: -> Esfand (Month 12). Year 1403 is leap (Esfand has 30 days).
// Original day 31 > 30, so clamped to 30.
assert_eq!(
    date.add_months(11),
    Ok(ParsiDate::new(1403, 12, 30).unwrap()) // Day clamped to 30
);

// Add 12 months (1 full year): -> Farvardin 31st of next year (1404)
assert_eq!(
    date.add_months(12),
    Ok(ParsiDate::new(1404, 1, 31).unwrap())
);

// Add 13 months: -> Ordibehesht 31st of next year (1404)
assert_eq!(
    date.add_months(13),
    Ok(ParsiDate::new(1404, 2, 31).unwrap())
);

// Add months to Esfand in common year (1404 has 29 days) -> Check clamp
let date_next = ParsiDate::new(1404, 1, 31).unwrap(); // Farvardin 31st, 1404 (common)
assert_eq!(
    date_next.add_months(11), // Target: 1404-12 (Esfand)
    Ok(ParsiDate::new(1404, 12, 29).unwrap()) // Clamped to 29
);

// --- Subtracting Months (Negative Input) ---

let date_mid = ParsiDate::new(1403, 7, 15).unwrap(); // Mehr 15th, 1403

// Subtract 7 months: -> Esfand 15th of previous year (1402).
// Assume 1402 is common. Day 15 is valid, no clamp.
assert_eq!(
    date_mid.add_months(-7),
    Ok(ParsiDate::new(1402, 12, 15).unwrap())
);

let date_esfand_30 = ParsiDate::new(1403, 12, 30).unwrap(); // Esfand 30th, 1403 (leap)
// Subtract 1 month: -> Bahman (Month 11, 30 days). Day 30 is valid, no clamp.
assert_eq!(
    date_esfand_30.add_months(-1),
    Ok(ParsiDate::new(1403, 11, 30).unwrap())
);

// Subtract 12 months: -> Esfand 30th of previous year (1402) ? No, 1402 is common.
// Target month is 1402-12 (Esfand, 29 days). Original day 30 > 29 -> clamp.
assert_eq!(
    date_esfand_30.add_months(-12),
    Ok(ParsiDate::new(1402, 12, 29).unwrap()) // Clamped to 29
);


// --- Example Resulting in Error (Out of Range) ---

let earliest_date = ParsiDate::new(1, 1, 1).unwrap(); // First supported date

// Subtracting 1 month goes before the supported year 1
let result = earliest_date.add_months(-1);
assert!(result.is_err());
// Error should be ArithmeticOverflow or similar
// assert_eq!(result, Err(DateError::ArithmeticOverflow));

// Adding months to exceed the max year (assuming 9999) might also error
// let latest_date = ParsiDate::new(9999, 1, 1).unwrap();
// assert!(latest_date.add_months(12).is_err()); // Might result in year 10000