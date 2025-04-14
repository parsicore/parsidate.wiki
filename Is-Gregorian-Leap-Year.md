# `is_gregorian_leap_year` Function 

Determines whether a Gregorian calendar year is a leap year.

## Leap Year Rules
1. **Divisible by 4**: Yes → Potential leap year  
   No → Common year
2. **Divisible by 100**: Yes → Not leap year *unless*...  
3. **Divisible by 400**: Yes → Leap year exception

## Arguments
- `year`: Gregorian year (any integer)

## Returns
- `true` if leap year
- `false` if common year

## Examples
```rust
use parsidate::ParsiDate;

// 400-year exception (leap)
assert!(ParsiDate::is_gregorian_leap_year(2000));

// Standard leap year (divisible by 4)
assert!(ParsiDate::is_gregorian_leap_year(2024));

// Century year exception (not leap)
assert!(!ParsiDate::is_gregorian_leap_year(1900));

// Non-leap year
assert!(!ParsiDate::is_gregorian_leap_year(2021));
```

## Algorithm Implementation
```rust
pub fn is_gregorian_leap_year(year: i32) -> bool {
    year % 4 == 0 && (year % 100 != 0 || year % 400 == 0)
}
```
## Key Properties

### Deterministic:
Same result for any given year

### Historical Accuracy:
Matches Gregorian calendar rules since 1582

### Performance:

Uses simple modulus operations
No branching needed for most years
