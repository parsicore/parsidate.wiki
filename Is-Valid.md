# `is_valid` Function

Checks if the current `ParsiDate` instance represents a valid date according to the Persian calendar rules and the library's supported range.

## Description

Performs a **comprehensive check** based on the rules of the Persian (Hejri-Shamsi) calendar and the supported range of this library:

*   **Year:** Must be within the inclusive range `[1, 9999]`.
*   **Month:** Must be within the inclusive range `[1, 12]`.
*   **Day:** Must be within the inclusive range `[1, N]`, where `N` is the correct number of days in the specified month (`self.month`) of the specified year (`self.year`). This calculation correctly accounts for leap years (i.e., whether Esfand has 29 or 30 days).

## Usage

This method is primarily used internally by safe constructors like `ParsiDate::new()` to ensure date validity upon creation. It is also crucial for verifying `ParsiDate` instances that might have been created using potentially unsafe methods like `ParsiDate::new_unchecked()`.

## Returns

*   `true`: If the combination of year, month, and day stored in the `ParsiDate` instance represents a valid date.
*   `false`: Otherwise (e.g., invalid month, day out of range for the given month/year, year out of supported range).

## Examples (Rust)

```rust
use parsidate::ParsiDate; // Assuming use of a hypothetical ParsiDate struct

// --- Valid Dates ---

// A standard valid date
assert!(ParsiDate::new(1403, 1, 1).unwrap().is_valid());

// The 30th of Esfand in a leap year (1403 is leap: 1403 % 33 = 17)
assert!(ParsiDate::new(1403, 12, 30).unwrap().is_valid());

// The 29th of Esfand in a common year (1404 is common: 1404 % 33 = 18)
assert!(ParsiDate::new(1404, 12, 29).unwrap().is_valid());

// Maximum supported year (9999 is common: 9999 % 33 = 3)
assert!(ParsiDate::new(9999, 12, 29).unwrap().is_valid());


// --- Invalid Dates (Potentially created using unsafe methods) ---

// Esfand 30th in a common year (1404) - Invalid day
let invalid_day = unsafe { ParsiDate::new_unchecked(1404, 12, 30) };
assert!(!invalid_day.is_valid());

// Month 13 - Invalid month
let invalid_month = unsafe { ParsiDate::new_unchecked(1403, 13, 1) };
assert!(!invalid_month.is_valid());

// Day 0 - Invalid day
let invalid_day_zero = unsafe { ParsiDate::new_unchecked(1403, 1, 0) };
assert!(!invalid_day_zero.is_valid());

// Year 0 - Invalid year (below supported range)
let invalid_year_zero = unsafe { ParsiDate::new_unchecked(0, 1, 1) };
assert!(!invalid_year_zero.is_valid());

// Year 10000 - Invalid year (above supported range)
let invalid_year_high = unsafe { ParsiDate::new_unchecked(10000, 1, 1) };
assert!(!invalid_year_high.is_valid());