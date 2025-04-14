# `last_day_of_month` Function

Returns a new `ParsiDate` instance representing the date of the last day of the month for the current date's year and month.

## Description

This method calculates the actual last day of the month (which can be 29, 30, or 31 depending on the month) based on the `self.month` and whether `self.year` is a leap year (specifically for the month of Esfand, month 12).

It then constructs and returns a new `ParsiDate` instance set to that last day, while keeping the year and month the same as the original instance (`self`).

**Assumption:** This method assumes that the `self` instance upon which it is called is already a valid `ParsiDate`. A `debug_assert!(self.is_valid())` is included to help catch violations of this assumption during development.

## Safety & Performance

For performance reasons, this method internally uses `unsafe { ParsiDate::new_unchecked }` to create the resulting `ParsiDate`. This is considered **safe** under the following conditions and reasoning:

1.  **Valid `self` Assumption:** The method relies on the caller ensuring that the `self` instance is valid (as checked by the `debug_assert!`).
2.  **Correct Day Calculation:** The `ParsiDate::days_in_month` (or a similar internal function) is assumed to correctly calculate the valid number for the last day (29, 30, or 31) based on the `self.year` and `self.month` (which are assumed valid).
3.  **Guaranteed Validity:** Constructing a new `ParsiDate` using the *same* year and month as the valid `self`, and the *correctly calculated last day* for that month/year, is guaranteed to result in a valid date.

Therefore, the `unsafe` block is used purely as an optimization to bypass the validation checks that `ParsiDate::new()` would normally perform, as the validity is guaranteed by the logic.

## Returns

*   A new `ParsiDate` instance representing the last day of the month corresponding to the `self` instance's year and month.

## Examples (Rust)

```rust
use parsidate::ParsiDate; // Assuming use of a hypothetical ParsiDate struct

// Example 1: Month with 31 days (Farvardin / Month 1)
let date_farvardin = ParsiDate::new(1403, 1, 15).unwrap();
let last_day_farvardin = date_farvardin.last_day_of_month();
// Expected: 1403-01-31
assert_eq!(last_day_farvardin, ParsiDate::new(1403, 1, 31).unwrap());

// Example 2: Month with 30 days (Mehr / Month 7)
let date_mehr = ParsiDate::new(1403, 7, 10).unwrap();
let last_day_mehr = date_mehr.last_day_of_month();
// Expected: 1403-07-30
assert_eq!(last_day_mehr, ParsiDate::new(1403, 7, 30).unwrap());

// Example 3: Esfand (Month 12) in a leap year (1403 is leap) - 30 days
let date_esfand_leap = ParsiDate::new(1403, 12, 5).unwrap();
let last_day_esfand_leap = date_esfand_leap.last_day_of_month();
// Expected: 1403-12-30
assert_eq!(last_day_esfand_leap, ParsiDate::new(1403, 12, 30).unwrap());

// Example 4: Esfand (Month 12) in a common year (1404 is common) - 29 days
let date_esfand_common = ParsiDate::new(1404, 12, 5).unwrap();
let last_day_esfand_common = date_esfand_common.last_day_of_month();
// Expected: 1404-12-29
assert_eq!(last_day_esfand_common, ParsiDate::new(1404, 12, 29).unwrap());