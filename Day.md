# `day` Method

Returns the day component of the Persian date (1-31).

## Notes
- The actual maximum day value depends on:
  - The specific month
  - Whether the year is a leap year (for Esfand)

## Examples
```rust
use parsidate::ParsiDate;

// Regular day
let date = ParsiDate::new(1403, 5, 2).unwrap();
assert_eq!(date.day(), 2);

// Last day of Farvardin (always 31)
let date_end_month = ParsiDate::new(1403, 1, 31).unwrap();
assert_eq!(date_end_month.day(), 31);

// Leap day in Esfand (30th)
let date_leap_day = ParsiDate::new(1403, 12, 30).unwrap();
assert_eq!(date_leap_day.day(), 30);