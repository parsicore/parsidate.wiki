# `first_day_of_month` Function

Returns a new `ParsiDate` representing the 1st day of the current date's month and year.

## Implementation Notes
- Uses **unsafe** `ParsiDate::new_unchecked` internally for performance
- Safety guaranteed by:
  - `debug_assert!(self.is_valid())` in debug builds
  - Day 1 is always valid for any Persian month/year combination

## Behavior
- Preserves original year and month
- Sets day to 1
- No runtime validation in release builds (optimized)

## Examples
```rust
use parsidate::ParsiDate;

// Regular month example
let mid_month = ParsiDate::new(1403, 5, 15).unwrap(); // Mordad 15th
assert_eq!(
    mid_month.first_day_of_month(),
    ParsiDate::new(1403, 5, 1).unwrap()
);

// Esfand example (common year)
let esfand_end = ParsiDate::new(1404, 12, 29).unwrap(); // Esfand 29th
assert_eq!(
    esfand_end.first_day_of_month(),
    ParsiDate::new(1404, 12, 1).unwrap()
);
```

## Safety Guarantees

**Preconditions:**

Original date must be valid (checked in debug builds)
Persian calendar always has valid 1st day for any valid month/year

**Performance:**

Avoids redundant validation checks
Uses new_unchecked for zero-cost conversion