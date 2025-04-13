# `format` Method Documentation

Formats a `ParsiDate` into a string using predefined styles or custom patterns.

## Formatting Options

### Predefined Styles
| Style   | Format Example       | Description                          |
|---------|-----------------------|--------------------------------------|
| `short` | `"1403/05/02"`        | Default format (YYYY/MM/DD)          |
| `long`  | `"2 مرداد 1403"`      | Persian long format (D MonthName YYYY) |
| `iso`   | `"1403-05-02"`        | ISO 8601 format (YYYY-MM-DD)         |

### Custom Patterns
Supports all `format_strftime` specifiers including:
- `%Y`: 4-digit year (1403)
- `%m`: Zero-padded month (05)
- `%d`: Zero-padded day (02)
- `%B`: Full month name ("مرداد")
- `%j`: Day of year (1-366)
- `%K`: Season name ("تابستان")

## Examples
```rust
use parsidate::ParsiDate;

let date = ParsiDate::new(1403, 5, 2).unwrap(); // Mordad 2nd, 1403

// Predefined styles
assert_eq!(date.format("short"), "1403/05/02");
assert_eq!(date.format("long"), "2 مرداد 1403"); 
assert_eq!(date.format("iso"), "1403-05-02");

// Default Display trait (same as "short")
assert_eq!(date.to_string(), "1403/05/02"); 

// Custom patterns
assert_eq!(date.format("%d %B %Y"), "02 مرداد 1403");
assert_eq!(date.format("%Y-%j (%K)"), "1403-126 (تابستان)");
```

## Error Handling

Returns placeholder strings (e.g., "?InvalidMonth?") for invalid dates
Maintains formatting even with invalid internal state

## Performance Notes

Predefined styles are optimized with direct string formatting
Custom patterns delegate to format_strftime with full specifier support