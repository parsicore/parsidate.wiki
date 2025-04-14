# `is_persian_leap_year` Function

Determines if a given Persian (Hejri-Shamsi) year is a leap year based on a common algorithmic approximation.

## Description

The Persian calendar’s leap year rule is precisely determined by astronomical observation (the timing of the vernal equinox). However, a highly accurate algorithmic approximation based on a **33-year cycle** is widely used for computational purposes. This function implements that approximation.

According to this algorithm, a year `y` is considered a leap year if the remainder of `y` divided by 33 is one of the following values:

**1, 5, 9, 13, 17, 22, 26, or 30**

## Notes

*   Years less than 1 (e.g., year 0 or negative years) are considered **non-leap** by this function.
*   **Important:** While this 33-year cycle algorithm is extremely accurate for historical and near-future dates, it remains an **approximation** of the true astronomical rule. For applications requiring the utmost precision tied to the exact vernal equinox timing, astronomical calculations should be used.

## Arguments

*   `year` (`i32` or similar integer type): The Persian year to check.

## Returns

*   `true`: If the year is determined to be a leap year according to the 33-year cycle algorithm.
*   `false`: Otherwise (if the year is common or less than 1).

## Examples (Rust)

```rust
// Assuming use of a hypothetical library like parsidate
// use parsidate::ParsiDate;

// 1399 is a leap year (1399 % 33 = 30)
assert!(ParsiDate::is_persian_leap_year(1399));

// 1400 is a common year (1400 % 33 = 14, which is not in the leap remainder list)
assert!(!ParsiDate::is_persian_leap_year(1400));

// 1403 is a leap year (1403 % 33 = 17)
assert!(ParsiDate::is_persian_leap_year(1403));

// 1404 is a common year (1404 % 33 = 18)
assert!(!ParsiDate::is_persian_leap_year(1404));

// 1408 is a leap year (1408 % 33 = 22)
assert!(ParsiDate::is_persian_leap_year(1408));

// Year 0 is considered non-leap
assert!(!ParsiDate::is_persian_leap_year(0));

// Negative years are considered non-leap
assert!(!ParsiDate::is_persian_leap_year(-5));