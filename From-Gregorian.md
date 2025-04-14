# `from_gregorian`

Converts a Gregorian calendar date to its equivalent Persian (Solar Hijri) calendar date.

## Conversion Algorithm
1. Calculates days since Persian epoch (March 21, 622 CE)
2. Maps to Persian calendar structure:
   - Determines Persian year by counting complete 365/366-day cycles
   - Calculates month/day using Persian calendar rules

## Arguments
- `gregorian_date`: `chrono::NaiveDate` to convert

## Error Conditions
❌ Returns `DateError::GregorianConversionError` when:
- Date precedes Persian epoch (before 622-03-21)
- Resulting Persian year ∉ [1, 9999] 
- Internal calculation overflow occurs

## Examples

### Successful Conversions
```rust
use chrono::NaiveDate;
use parsidate::ParsiDate;

// Regular conversion
let summer_date = NaiveDate::from_ymd_opt(2024, 7, 23).unwrap();
assert_eq!(
    ParsiDate::from_gregorian(summer_date),
    Ok(ParsiDate::new(1403, 5, 2).unwrap()) // Mordad 2nd, 1403
);

// Gregorian year boundary (before Nowruz)
let pre_nowruz = NaiveDate::from_ymd_opt(2023, 3, 20).unwrap();
assert_eq!(
    ParsiDate::from_gregorian(pre_nowruz),
    Ok(ParsiDate::new(1401, 12, 29).unwrap()) // Esfand 29th, 1401
);

// Nowruz conversion
let nowruz = NaiveDate::from_ymd_opt(2023, 3, 21).unwrap();
assert_eq!(
    ParsiDate::from_gregorian(nowruz),
    Ok(ParsiDate::new(1402, 1, 1).unwrap()) // Farvardin 1st, 1402
);

// Epoch date
let epoch = NaiveDate::from_ymd_opt(622, 3, 21).unwrap();
assert_eq!(
    ParsiDate::from_gregorian(epoch),
    Ok(ParsiDate::new(1, 1, 1).unwrap())
);
```
## Error Cases:
```rust
// Pre-epoch date
let ancient = NaiveDate::from_ymd_opt(622, 3, 20).unwrap();
assert!(matches!(
    ParsiDate::from_gregorian(ancient),
    Err(DateError::GregorianConversionError)
));

// Far future date (hypothetical)
let future = NaiveDate::MAX;
match ParsiDate::from_gregorian(future) {
    Ok(_) => println!("Within valid range"),
    Err(e) => assert!(matches!(e, DateError::GregorianConversionError))
}
```

## Technical Notes

### Epoch Handling:

Uses astronomical calculations for precise conversion
Accounts for leap year differences between calendars

### Boundary Cases:

Special handling for Gregorian dates around Nowruz
Validates Persian year range before returning

### Performance:

Optimized day-count calculations
Minimal allocations during conversion

### Limitations:

Maximum supported Persian year: 9999
Requires chrono's date to be valid Gregorian
