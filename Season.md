# Method `season` (on ParsiDateTime)

Returns the Persian season (بهار, تابستان, پاییز, زمستان) corresponding to the date part of this `ParsiDateTime` instance.

## Description

This method determines which of the four Persian seasons the date component (`year`, `month`, `day`) of the `ParsiDateTime` instance falls into.

It achieves this by **delegating the calculation to the `season` method of the underlying `ParsiDate` component**. For the specific rules defining which months belong to which season, please refer to the documentation of `ParsiDate::season`.

*   **Spring (بهار):** Months 1, 2, 3 (Farvardin, Ordibehesht, Khordad)
*   **Summer (تابستان):** Months 4, 5, 6 (Tir, Mordad, Shahrivar)
*   **Autumn (پاییز):** Months 7, 8, 9 (Mehr, Aban, Azar)
*   **Winter (زمستان):** Months 10, 11, 12 (Dey, Bahman, Esfand)

**Assumption:** This method typically assumes the `ParsiDateTime` instance holds a valid date. If the instance could potentially hold an invalid date (e.g., due to `unsafe` creation), the error condition applies.

## Returns

*   `Ok(Season)`: If the date component is valid, returns the corresponding `Season` enum variant (e.g., `Season::Bahar`, `Season::Tabestan`, `Season::Paeez`, `Season::Zemestan`) wrapped in `Ok`.
*   `Err(DateError::InvalidDate)`: If the date component of the `ParsiDateTime` instance is invalid (e.g., month 0 or 13). This error is propagated from the underlying `ParsiDate::season` call.

## Examples (Rust)

```rust
use parsidate::{ParsiDateTime, Season, DateError}; // Assuming these types exist

// Example 1: A date in Mordad (Month 5) falls in Summer (Tabestan)
let dt_summer = ParsiDateTime::new(1403, 5, 10, 12, 30, 0).unwrap();
assert_eq!(dt_summer.season(), Ok(Season::Tabestan));

// Example 2: A date in Dey (Month 10) falls in Winter (Zemestan)
let dt_winter = ParsiDateTime::new(1403, 10, 1, 0, 0, 0).unwrap();
assert_eq!(dt_winter.season(), Ok(Season::Zemestan));

// Example 3: A date in Farvardin (Month 1) falls in Spring (Bahar)
let dt_spring = ParsiDateTime::new(1404, 1, 1, 23, 59, 59).unwrap();
assert_eq!(dt_spring.season(), Ok(Season::Bahar));

// Example 4: A date in Azar (Month 9) falls in Autumn (Paeez)
let dt_autumn = ParsiDateTime::new(1404, 9, 30, 6, 0, 0).unwrap();
assert_eq!(dt_autumn.season(), Ok(Season::Paeez));

// Example 5: Handling a potentially invalid date (if created unsafely)
// let invalid_dt = unsafe { ParsiDateTime::new_unchecked(1403, 0, 1, 10, 0, 0) }; // Invalid month 0
// assert_eq!(invalid_dt.season(), Err(DateError::InvalidDate));