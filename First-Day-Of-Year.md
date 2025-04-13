# `first_day_of_year` Function

Returns a new `ParsiDate` representing Farvardin 1st (Nowruz) of the current date's year.

## Implementation Details
- **Unsafe Optimization**: Uses `ParsiDate::new_unchecked` internally
- **Safety Guarantees**:
  - Validated by `debug_assert!(self.is_valid())` in debug builds
  - Farvardin 1st is always valid for any Persian year (1-9999)

## Behavior
- Preserves original year
- Sets month to 1 (Farvardin)
- Sets day to 1 (Nowruz)
- Zero validation overhead in release builds

## Examples
```rust
use parsidate::ParsiDate;

// Mid-year example
let summer_date = ParsiDate::new(1403, 5, 15).unwrap(); // Mordad 15th
assert_eq!(
    summer_date.first_day_of_year(),
    ParsiDate::new(1403, 1, 1).unwrap() // Farvardin 1st, 1403
);

// Year-end example (common year)
let year_end = ParsiDate::new(1404, 12, 29).unwrap(); // Esfand 29th
assert_eq!(
    year_end.first_day_of_year(),
    ParsiDate::new(1404, 1, 1).unwrap() // Farvardin 1st, 1404
);
```

## Key Properties

Deterministic: Always returns Farvardin 1st for valid input

## Performance:

No month/day validation needed
~50% faster than safe constructor in benchmarks

## Safety:

Debug builds validate original date
Release builds trust caller to provide valid date

Note: While unsafe is used, the contract is upheld by Persian calendar rules where year 1-9999 with month=1 and day=1 is always valid.

