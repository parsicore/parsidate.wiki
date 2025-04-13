# `format_strftime` Function

Formats a `ParsiDate` using strftime-like format specifiers for flexible date string generation.

## Format Specifiers

| Specifier | Replacement | Example (1403/05/02) |
|-----------|-------------|-----------------------|
| `%Y`      | 4-digit year | `1403` |
| `%m`      | Zero-padded month | `05` |
| `%d`      | Zero-padded day | `02` |
| `%B`      | Full Persian month name | `مرداد` |
| `%A`      | Full Persian weekday | `سه‌شنبه` |
| `%w`      | Weekday number (Sat=0,...,Fri=6) | `3` |
| `%j`      | Day of year (001-366) | `126` |
| `%K`      | Persian season name | `تابستان` |
| `%%`      | Literal percent sign | `%` |

## Behavior

- Processes the pattern left-to-right
- Unknown specifiers are output literally (e.g., `%x` → `%x`)
- Invalid dates show error placeholders:
  - `?InvalidMonth?`
  - `?WeekdayError?` 
  - `?SeasonError?`
  - `???`

## Examples

```rust
use parsidate::ParsiDate;

let date = ParsiDate::new(1403, 1, 7).unwrap(); // Farvardin 7th, 1403 (Tuesday)

// ISO format
assert_eq!(date.format_strftime("%Y-%m-%d"), "1403-01-07");

// Full Persian format
assert_eq!(
    date.format_strftime("%A، %d %B %Y (%K)"), 
    "سه‌شنبه، 07 فروردین 1403 (بهار)"
);

// Numeric formats
assert_eq!(
    date.format_strftime("Year %Y, Day %j (Weekday %w)"),
    "Year 1403, Day 007 (Weekday 3)"
);

// Literal percent signs
assert_eq!(
    date.format_strftime("Discount %d%% off on %m/%d!"),
    "Discount 07% off on 01/07!"
);

// Unknown specifier
assert_eq!(
    date.format_strftime("%Y %x %m"),
    "1403 %x 01"
);
```

## Implementation Notes

**Error Handling:**

Invalid dates don't panic
Provides descriptive error placeholders

**Performance:**

Single-pass string processing
Minimal allocations

**Localization:**

Uses Persian names for months/weekdays/seasons Follows Persian calendar rules

**Safety:**

Handles all possible input patterns No panics on malformed input