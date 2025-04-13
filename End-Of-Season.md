# `end_of_season` Function

Returns the last day of the current Persian season for a given date.

## Season End Points
| Season (Persian) | Ending Month | Last Day Rule |
|------------------|--------------|---------------|
| Bahar (Spring)   | 3 (Khordad)  | 31            |
| Tabestan (Summer)| 6 (Shahrivar)| 31            |
| Paeez (Autumn)   | 9 (Azar)     | 30            |
| Zemestan (Winter)| 12 (Esfand)  | **30** (leap year) or **29** |

## Behavior
- Preserves the original year
- Determines season based on current month
- Handles leap years for Esfand (month 12)

## Errors
- ❌ `DateError::InvalidDate`: If the original date is invalid

## Examples
```rust
use parsidate::ParsiDate;

// Autumn (Paeez) example
let autumn_date = ParsiDate::new(1403, 8, 20).unwrap(); // Aban 20th
let autumn_end = autumn_date.end_of_season().unwrap();
assert_eq!(autumn_end, ParsiDate::new(1403, 9, 30).unwrap()); // Azar 30th

// Winter (Zemestan) in leap year
let winter_leap = ParsiDate::new(1403, 11, 5).unwrap(); // Bahman 5th, 1403 (leap)
assert_eq!(
    winter_leap.end_of_season().unwrap(),
    ParsiDate::new(1403, 12, 30).unwrap() // Esfand 30th
);

// Winter in common year
let winter_common = ParsiDate::new(1404, 10, 1).unwrap(); // Dey 1st, 1404
assert_eq!(
    winter_common.end_of_season().unwrap(),
    ParsiDate::new(1404, 12, 29).unwrap() // Esfand 29th
);