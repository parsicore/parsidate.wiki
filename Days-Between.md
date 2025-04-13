# `days_between` Method

Calculates the absolute difference in days between two `ParsiDate` instances.

## Behavior
- Returns the **absolute** day count between dates (always positive)
- Internally converts dates to Gregorian `NaiveDate` using `chrono`
- Returns `0` if dates are identical

## Arguments
- `other`: Reference to the comparison `ParsiDate`

## Error Cases
- ❌ `DateError::InvalidDate`: Either date is invalid
- ❌ `DateError::GregorianConversionError`: Gregorian conversion failed

## Returns
- `Ok(i64)`: Absolute day difference (≥0)
- `Ok(0)` for identical dates

## Examples
```rust
use parsidate::ParsiDate;

let d1 = ParsiDate::new(1403, 1, 1).unwrap(); // Nowruz 1403
let d2 = ParsiDate::new(1403, 1, 11).unwrap();
let d3 = ParsiDate::new(1404, 1, 1).unwrap(); // Next Nowruz (366 days in 1403)

// 10-day difference
assert_eq!(d1.days_between(&d2), Ok(10)); 

// Full year (leap year = 366 days)
assert_eq!(d1.days_between(&d3), Ok(366));

// Same date
assert_eq!(d1.days_between(&d1), Ok(0)); 