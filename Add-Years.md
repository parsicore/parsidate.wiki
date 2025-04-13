# `add_years` Method Documentation

Adds a specified number of years to a `ParsiDate`, returning a new `ParsiDate`.

## Behavior
- Adjusts the year component while preserving month/day, **except** for Persian leap day (Esfand 30th):
  - If original date is Esfand 30th (leap year) and target year is **not** a leap year, day is clamped to 29 (last day of Esfand in common years).
- Accepts positive (forward) or negative (backward) values.

## Arguments
- `years_to_add`: Number of years to add (i32).

## Error Handling
Returns `Err` under the same conditions as [`add_months`].

## Examples
```rust
use parsidate::ParsiDate;

let leap_day = ParsiDate::new(1403, 12, 30).unwrap(); // Esfand 30th in leap year 1403

// Adding 1 year (1404 is common year) → day clamped to 29
assert_eq!(
    leap_day.add_years(1), 
    Ok(ParsiDate::new(1404, 12, 29).unwrap())
);

// Subtracting 4 years (1399 is leap year) → day remains 30
assert_eq!(
    leap_day.add_years(-4), 
    Ok(ParsiDate::new(1399, 12, 30).unwrap())
);