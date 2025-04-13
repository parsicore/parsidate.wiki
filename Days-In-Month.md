# `days_in_month` Function

Returns the number of days in a specified Persian month, accounting for leap years in Esfand.

## Month Length Rules
| Month Range | Months (Persian) | Days |
|-------------|------------------|------|
| 1-6         | Farvardin-Shahrivar | 31 |
| 7-11        | Mehr-Bahman       | 30 |
| 12          | Esfand           | **30** (leap year) or **29** |

## Arguments
- `year`: Persian year (determines Esfand length)
- `month`: Month number (1-12)

## Returns
- `29`, `30`, or `31`: Valid month length
- `0`: Invalid month number (outside 1-12)

## Examples
```rust
use parsidate::ParsiDate;

// Months 1-6 always have 31 days
assert_eq!(ParsiDate::days_in_month(1403, 1), 31);  // Farvardin
assert_eq!(ParsiDate::days_in_month(1403, 6), 31);  // Shahrivar

// Months 7-11 always have 30 days
assert_eq!(ParsiDate::days_in_month(1403, 7), 30);  // Mehr
assert_eq!(ParsiDate::days_in_month(1403, 11), 30); // Bahman

// Esfand (month 12) varies
assert_eq!(ParsiDate::days_in_month(1403, 12), 30); // Leap year (1403)
assert_eq!(ParsiDate::days_in_month(1404, 12), 29); // Common year
assert_eq!(ParsiDate::days_in_month(1399, 12), 30); // Leap year (1399)

// Invalid months return 0
assert_eq!(ParsiDate::days_in_month(1403, 0), 0);
assert_eq!(ParsiDate::days_in_month(1403, 13), 0);