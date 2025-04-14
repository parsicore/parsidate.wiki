# `from_ordinal` Function

Creates a `ParsiDate` from a day-of-year ordinal number (1-365/366).

## Conversion Algorithm
1. Validates year range (1-9999).
2. Checks ordinal against year length (365/366 days).
3. Calculates month/day by:
   - Subtracting complete months' days sequentially.
   - Remaining days determine final month/day.

## Arguments
- `year`: Persian year (1-9999).
- `ordinal`: Day of year (1-365 for common years, 1-366 for leap years).

## Error Conditions
❌ `DateError::InvalidOrdinal` when:
- Ordinal = 0
- Ordinal > year length (365/366)

❌ `DateError::InvalidDate` when:
- Year ∉ [1, 9999]

## Examples

### Successful Conversions
```rust
use parsidate::ParsiDate;

// New Year's Day
assert_eq!(
    ParsiDate::from_ordinal(1403, 1),
    Ok(ParsiDate::new(1403, 1, 1).unwrap())
);

// Mid-year example (day 100 = 7 Tir)
assert_eq!(
    ParsiDate::from_ordinal(1403, 100),
    Ok(ParsiDate::new(1403, 4, 7).unwrap())
);

// Leap year end (Esfand 30th)
assert_eq!(
    ParsiDate::from_ordinal(1403, 366),
    Ok(ParsiDate::new(1403, 12, 30).unwrap())
);

// Common year end (Esfand 29th)
assert_eq!(
    ParsiDate::from_ordinal(1404, 365),
    Ok(ParsiDate::new(1404, 12, 29).unwrap())
);
```
## Error Cases
```rust
use parsidate::DateError;

// Ordinal exceeds year length
assert_eq!(
    ParsiDate::from_ordinal(1404, 366),
    Err(DateError::InvalidOrdinal) // 1404 not leap
);

// Zero ordinal
assert_eq!(
    ParsiDate::from_ordinal(1403, 0),
    Err(DateError::InvalidOrdinal)
);

// Invalid year
assert!(matches!(
    ParsiDate::from_ordinal(0, 100),
    Err(DateError::InvalidDate)
));
```

## Technical Notes

### Month Calculation:

First 6 months: 31 days each
Next 5 months: 30 days each
Esfand: 29/30 days

### Performance:

Early validation checks
Efficient day-to-month conversion.

### Edge Cases:

Handles all valid Persian years
Exact day count validation.

### Leap Year Handling:
Automatically checks Persian leap rules
Validates against actual year length.