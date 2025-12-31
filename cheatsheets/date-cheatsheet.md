# Date Methods Cheat Sheet

[<- Back to Guide](../guide.md)

Quick reference for TypeScript/JavaScript Date object.

---

## What Problem Date Objects Solve

Dates handle time-based data. You need them when:
- Displaying timestamps (created at, last modified)
- Calculating durations (age, time between events)
- Scheduling (deadlines, reminders)
- Formatting for different locales

The Date object handles timezone complexity and calendar math that would be error-prone to implement yourself.

---

## Creating Dates

```typescript
// Current date and time
new Date();                             // Current date/time

// From milliseconds since epoch (Jan 1, 1970 UTC)
new Date(0);                            // 1970-01-01T00:00:00.000Z
new Date(1000000000000);                // 2001-09-09T01:46:40.000Z

// From date string
new Date("2024-12-31");                 // 2024-12-31T00:00:00.000Z
new Date("2024-12-31T10:30:00");        // 2024-12-31T10:30:00.000Z
new Date("December 31, 2024");          // 2024-12-31

// From individual components (month is 0-indexed!)
new Date(2024, 11, 31);                 // December 31, 2024 (month 11 = December)
new Date(2024, 11, 31, 10, 30, 45);     // Dec 31, 2024, 10:30:45
new Date(2024, 11, 31, 10, 30, 45, 500); // With 500ms

// Invalid date
new Date("invalid");                    // Invalid Date
```

---

## Getting Date Components

### `getFullYear()`
Returns 4-digit year in local time. Returns `number`.

```typescript
new Date("2024-12-31").getFullYear();   // 2024
new Date("1999-01-01").getFullYear();   // 1999
```

---

### `getMonth()`
Returns month (0-11) in local time. Returns `number`.
- 0 = January, 11 = December

```typescript
new Date("2024-01-15").getMonth();      // 0 (January)
new Date("2024-12-31").getMonth();      // 11 (December)
```

---

### `getDate()`
Returns day of month (1-31) in local time. Returns `number`.

```typescript
new Date("2024-12-31").getDate();       // 31
new Date("2024-01-01").getDate();       // 1
```

---

### `getDay()`
Returns day of week (0-6) in local time. Returns `number`.
- 0 = Sunday, 6 = Saturday

```typescript
new Date("2024-12-31").getDay();        // 2 (Tuesday)
new Date("2024-12-29").getDay();        // 0 (Sunday)
```

---

### `getHours()`
Returns hours (0-23) in local time. Returns `number`.

```typescript
new Date("2024-12-31T15:30:45").getHours();  // 15
new Date("2024-12-31T09:00:00").getHours();  // 9
```

---

### `getMinutes()`
Returns minutes (0-59) in local time. Returns `number`.

```typescript
new Date("2024-12-31T15:30:45").getMinutes(); // 30
```

---

### `getSeconds()`
Returns seconds (0-59) in local time. Returns `number`.

```typescript
new Date("2024-12-31T15:30:45").getSeconds(); // 45
```

---

### `getMilliseconds()`
Returns milliseconds (0-999) in local time. Returns `number`.

```typescript
new Date("2024-12-31T15:30:45.123").getMilliseconds(); // 123
```

---

### `getTime()`
Returns milliseconds since Unix epoch (Jan 1, 1970 UTC). Returns `number`.

```typescript
new Date("2024-12-31").getTime();       // 1735603200000
new Date(0).getTime();                  // 0 (epoch start)
Date.now();                             // Current timestamp (shortcut)
```

---

### `getTimezoneOffset()`
Returns timezone offset in minutes (local - UTC). Returns `number`.

```typescript
new Date().getTimezoneOffset();         // e.g., -330 (for UTC+5:30)
                                        // e.g., 300 (for UTC-5:00)
// Convert to hours: offset / 60
```

---

## Getting UTC Components

### `getUTCFullYear()`
Returns 4-digit year in UTC. Returns `number`.

```typescript
new Date("2024-12-31T23:00:00Z").getUTCFullYear(); // 2024
```

---

### `getUTCMonth()`
Returns month (0-11) in UTC. Returns `number`.

```typescript
new Date("2024-12-31T23:00:00Z").getUTCMonth(); // 11 (December)
```

---

### `getUTCDate()`
Returns day of month (1-31) in UTC. Returns `number`.

```typescript
new Date("2024-12-31T23:00:00Z").getUTCDate(); // 31
```

---

### `getUTCDay()`
Returns day of week (0-6) in UTC. Returns `number`.

```typescript
new Date("2024-12-31T23:00:00Z").getUTCDay(); // Day in UTC
```

---

### `getUTCHours()`
Returns hours (0-23) in UTC. Returns `number`.

```typescript
new Date("2024-12-31T15:30:00Z").getUTCHours(); // 15
```

---

### `getUTCMinutes()`
Returns minutes (0-59) in UTC. Returns `number`.

```typescript
new Date("2024-12-31T15:30:00Z").getUTCMinutes(); // 30
```

---

### `getUTCSeconds()`
Returns seconds (0-59) in UTC. Returns `number`.

```typescript
new Date("2024-12-31T15:30:45Z").getUTCSeconds(); // 45
```

---

### `getUTCMilliseconds()`
Returns milliseconds (0-999) in UTC. Returns `number`.

```typescript
new Date("2024-12-31T15:30:45.123Z").getUTCMilliseconds(); // 123
```

---

## Setting Date Components

### `setFullYear(year, month?, date?)` MUTATING
Sets year (and optionally month and date) in local time. Returns timestamp.
- `year`: 4-digit year (mandatory)
- `month`: month 0-11 (optional)
- `date`: day 1-31 (optional)

```typescript
let d = new Date("2024-12-31");
d.setFullYear(2025);                    // Changes to 2025-12-31
d.setFullYear(2026, 0, 15);             // Changes to 2026-01-15
```

---

### `setMonth(month, date?)` MUTATING
Sets month (and optionally date) in local time. Returns timestamp.
- `month`: month 0-11 (mandatory)
- `date`: day 1-31 (optional)

```typescript
let d = new Date("2024-12-31");
d.setMonth(0);                          // Changes to 2024-01-31
d.setMonth(5, 15);                      // Changes to 2024-06-15
```

---

### `setDate(date)` MUTATING
Sets day of month in local time. Returns timestamp.
- `date`: day 1-31 (mandatory)

```typescript
let d = new Date("2024-12-31");
d.setDate(15);                          // Changes to 2024-12-15
d.setDate(0);                           // Last day of previous month
d.setDate(32);                          // Rolls to next month
```

---

### `setHours(hours, min?, sec?, ms?)` MUTATING
Sets hours (and optionally minutes, seconds, ms) in local time. Returns timestamp.
- `hours`: 0-23 (mandatory)
- `min`: 0-59 (optional)
- `sec`: 0-59 (optional)
- `ms`: 0-999 (optional)

```typescript
let d = new Date("2024-12-31T10:30:45");
d.setHours(15);                         // Changes to 15:30:45
d.setHours(20, 0, 0, 0);                // Changes to 20:00:00.000
```

---

### `setMinutes(min, sec?, ms?)` MUTATING
Sets minutes (and optionally seconds, ms) in local time. Returns timestamp.
- `min`: 0-59 (mandatory)
- `sec`: 0-59 (optional)
- `ms`: 0-999 (optional)

```typescript
let d = new Date("2024-12-31T10:30:45");
d.setMinutes(45);                       // Changes to 10:45:45
d.setMinutes(0, 0, 0);                  // Changes to 10:00:00.000
```

---

### `setSeconds(sec, ms?)` MUTATING
Sets seconds (and optionally ms) in local time. Returns timestamp.
- `sec`: 0-59 (mandatory)
- `ms`: 0-999 (optional)

```typescript
let d = new Date("2024-12-31T10:30:45");
d.setSeconds(0);                        // Changes to 10:30:00
d.setSeconds(30, 500);                  // Changes to 10:30:30.500
```

---

### `setMilliseconds(ms)` MUTATING
Sets milliseconds in local time. Returns timestamp.
- `ms`: 0-999 (mandatory)

```typescript
let d = new Date("2024-12-31T10:30:45.123");
d.setMilliseconds(0);                   // Changes to 10:30:45.000
```

---

### `setTime(time)` MUTATING
Sets date from timestamp (ms since epoch). Returns timestamp.
- `time`: milliseconds since epoch (mandatory)

```typescript
let d = new Date();
d.setTime(0);                           // Changes to 1970-01-01T00:00:00.000Z
d.setTime(Date.now());                  // Changes to current time
```

---

## Setting UTC Components

### `setUTCFullYear(year, month?, date?)` MUTATING
Sets year in UTC. Returns timestamp.
- Parameters same as `setFullYear()`

```typescript
let d = new Date("2024-12-31T00:00:00Z");
d.setUTCFullYear(2025);                 // Changes to 2025-12-31T00:00:00Z
```

---

### `setUTCMonth(month, date?)` MUTATING
Sets month in UTC. Returns timestamp.
- Parameters same as `setMonth()`

```typescript
let d = new Date("2024-12-31T00:00:00Z");
d.setUTCMonth(0);                       // Changes to 2024-01-31T00:00:00Z
```

---

### `setUTCDate(date)` MUTATING
Sets day in UTC. Returns timestamp.

```typescript
let d = new Date("2024-12-31T00:00:00Z");
d.setUTCDate(15);                       // Changes to 2024-12-15T00:00:00Z
```

---

### `setUTCHours(hours, min?, sec?, ms?)` MUTATING
Sets hours in UTC. Returns timestamp.

```typescript
let d = new Date("2024-12-31T10:30:00Z");
d.setUTCHours(20);                      // Changes to 20:30:00Z
```

---

### `setUTCMinutes(min, sec?, ms?)` MUTATING
Sets minutes in UTC. Returns timestamp.

```typescript
let d = new Date("2024-12-31T10:30:00Z");
d.setUTCMinutes(45);                    // Changes to 10:45:00Z
```

---

### `setUTCSeconds(sec, ms?)` MUTATING
Sets seconds in UTC. Returns timestamp.

```typescript
let d = new Date("2024-12-31T10:30:45Z");
d.setUTCSeconds(0);                     // Changes to 10:30:00Z
```

---

### `setUTCMilliseconds(ms)` MUTATING
Sets milliseconds in UTC. Returns timestamp.

```typescript
let d = new Date("2024-12-31T10:30:45.123Z");
d.setUTCMilliseconds(0);                // Changes to 10:30:45.000Z
```

---

## Formatting Methods

### `toString()`
Returns string representation in local timezone. Returns `string`.

```typescript
new Date("2024-12-31").toString();
// "Tue Dec 31 2024 00:00:00 GMT+0530 (India Standard Time)"
```

---

### `toDateString()`
Returns date portion in local timezone. Returns `string`.

```typescript
new Date("2024-12-31").toDateString();  // "Tue Dec 31 2024"
```

---

### `toTimeString()`
Returns time portion in local timezone. Returns `string`.

```typescript
new Date("2024-12-31T15:30:45").toTimeString();
// "15:30:45 GMT+0530 (India Standard Time)"
```

---

### `toISOString()`
Returns ISO 8601 format in UTC (YYYY-MM-DDTHH:mm:ss.sssZ). Returns `string`.

```typescript
new Date("2024-12-31T10:30:45.123Z").toISOString();
// "2024-12-31T10:30:45.123Z"
```

---

### `toUTCString()`
Returns string in UTC format. Returns `string`.

```typescript
new Date("2024-12-31").toUTCString();
// "Tue, 31 Dec 2024 00:00:00 GMT"
```

---

### `toLocaleDateString(locales?, options?)`
Returns formatted date string for locale. Returns `string`.
- `locales`: locale string (optional, e.g., "en-US", "fr-FR")
- `options`: formatting options object (optional)

```typescript
let d = new Date("2024-12-31");

d.toLocaleDateString("en-US");          // "12/31/2024"
d.toLocaleDateString("en-GB");          // "31/12/2024"
d.toLocaleDateString("de-DE");          // "31.12.2024"

// With options
d.toLocaleDateString("en-US", {
    weekday: "long",
    year: "numeric",
    month: "long",
    day: "numeric"
});  // "Tuesday, December 31, 2024"
```

---

### `toLocaleTimeString(locales?, options?)`
Returns formatted time string for locale. Returns `string`.
- `locales`: locale string (optional)
- `options`: formatting options object (optional)

```typescript
let d = new Date("2024-12-31T15:30:45");

d.toLocaleTimeString("en-US");          // "3:30:45 PM"
d.toLocaleTimeString("en-GB");          // "15:30:45"

// With options
d.toLocaleTimeString("en-US", {
    hour: "2-digit",
    minute: "2-digit"
});  // "03:30 PM"
```

---

### `toLocaleString(locales?, options?)`
Returns formatted date and time string for locale. Returns `string`.
- `locales`: locale string (optional)
- `options`: formatting options object (optional)

```typescript
let d = new Date("2024-12-31T15:30:45");

d.toLocaleString("en-US");              // "12/31/2024, 3:30:45 PM"
d.toLocaleString("en-GB");              // "31/12/2024, 15:30:45"

// With options
d.toLocaleString("en-US", {
    dateStyle: "full",
    timeStyle: "short"
});  // "Tuesday, December 31, 2024 at 3:30 PM"
```

---

### `toJSON()`
Returns ISO string for JSON serialization. Returns `string`.

```typescript
new Date("2024-12-31").toJSON();        // "2024-12-31T00:00:00.000Z"
JSON.stringify({date: new Date("2024-12-31")});
// {"date":"2024-12-31T00:00:00.000Z"}
```

---

### `valueOf()`
Returns timestamp (same as getTime()). Returns `number`.

```typescript
new Date("2024-12-31").valueOf();       // 1735603200000
```

---

## Static Methods (Date.method)

### `Date.now()` STATIC
Returns current timestamp. Returns `number`.

```typescript
Date.now();                             // e.g., 1735603200000
// Same as: new Date().getTime()
```

---

### `Date.parse(dateString)` STATIC
Parses date string and returns timestamp. Returns `number` (or NaN).
- `dateString`: date string (mandatory)

```typescript
Date.parse("2024-12-31");               // 1735603200000
Date.parse("December 31, 2024");        // 1735603200000
Date.parse("invalid");                  // NaN
```

---

### `Date.UTC(year, month, date?, hours?, min?, sec?, ms?)` STATIC
Returns timestamp for UTC date. Returns `number`.
- `year`: year (mandatory)
- `month`: month 0-11 (mandatory)
- Other parameters optional

```typescript
Date.UTC(2024, 11, 31);                 // 1735603200000
Date.UTC(2024, 11, 31, 23, 59, 59);     // 1735689599000
// Compare with: new Date(2024, 11, 31) uses local timezone
```

---

## Validation & Comparison

### Invalid Date Check

```typescript
let d = new Date("invalid");
isNaN(d.getTime());                     // true (invalid date)
d.toString();                           // "Invalid Date"

// Better check
function isValidDate(d: Date): boolean {
    return d instanceof Date && !isNaN(d.getTime());
}
```

---

### Comparing Dates

```typescript
let d1 = new Date("2024-12-31");
let d2 = new Date("2025-01-01");

d1 < d2;                                // true (can use comparison operators)
d1.getTime() < d2.getTime();            // true (explicit comparison)

d1 === d2;                              // false (different objects)
d1.getTime() === d2.getTime();          // false (different timestamps)
```

---

## Quick Tips

**Month is 0-indexed** - January = 0, December = 11  
**Day of week is 0-indexed** - Sunday = 0, Saturday = 6  
**Use Date.now()** instead of `new Date().getTime()` for current timestamp  
**toISOString() always UTC** - Returns ISO 8601 format in UTC timezone  
**Set methods return timestamp** - Can chain with new Date()  
**Dates are mutable** - Setter methods modify the original date  
**Use UTC methods** when working across timezones  
**Date parsing is inconsistent** - Prefer ISO 8601 format (YYYY-MM-DD)  
**getDate() is day of month** - getDay() is day of week!  
**Setting date to 0** - Goes to last day of previous month

---

## Common Patterns

```typescript
// Get current date at midnight (start of day)
function startOfDay(date: Date = new Date()): Date {
    const d = new Date(date);
    d.setHours(0, 0, 0, 0);
    return d;
}

// Get end of day (23:59:59.999)
function endOfDay(date: Date = new Date()): Date {
    const d = new Date(date);
    d.setHours(23, 59, 59, 999);
    return d;
}

// Add days to date
function addDays(date: Date, days: number): Date {
    const result = new Date(date);
    result.setDate(result.getDate() + days);
    return result;
}

// Add months to date
function addMonths(date: Date, months: number): Date {
    const result = new Date(date);
    result.setMonth(result.getMonth() + months);
    return result;
}

// Get days between two dates
function daysBetween(date1: Date, date2: Date): number {
    const ms = Math.abs(date2.getTime() - date1.getTime());
    return Math.floor(ms / (1000 * 60 * 60 * 24));
}

// Check if same day
function isSameDay(date1: Date, date2: Date): boolean {
    return date1.getFullYear() === date2.getFullYear() &&
           date1.getMonth() === date2.getMonth() &&
           date1.getDate() === date2.getDate();
}

// Check if date is today
function isToday(date: Date): boolean {
    return isSameDay(date, new Date());
}

// Format as YYYY-MM-DD
function formatDate(date: Date): string {
    const year = date.getFullYear();
    const month = String(date.getMonth() + 1).padStart(2, "0");
    const day = String(date.getDate()).padStart(2, "0");
    return `${year}-${month}-${day}`;
}

// Get month name
function getMonthName(date: Date, locale = "en-US"): string {
    return date.toLocaleDateString(locale, { month: "long" });
}

// Get day name
function getDayName(date: Date, locale = "en-US"): string {
    return date.toLocaleDateString(locale, { weekday: "long" });
}

// Clone date
function cloneDate(date: Date): Date {
    return new Date(date.getTime());
}

// Get first day of month
function firstDayOfMonth(date: Date): Date {
    return new Date(date.getFullYear(), date.getMonth(), 1);
}

// Get last day of month
function lastDayOfMonth(date: Date): Date {
    return new Date(date.getFullYear(), date.getMonth() + 1, 0);
}

// Get age from birthdate
function getAge(birthdate: Date): number {
    const today = new Date();
    let age = today.getFullYear() - birthdate.getFullYear();
    const monthDiff = today.getMonth() - birthdate.getMonth();
    if (monthDiff < 0 || (monthDiff === 0 && today.getDate() < birthdate.getDate())) {
        age--;
    }
    return age;
}

// Check if leap year
function isLeapYear(year: number): boolean {
    return (year % 4 === 0 && year % 100 !== 0) || (year % 400 === 0);
}

// Get week number of year
function getWeekNumber(date: Date): number {
    const d = new Date(Date.UTC(date.getFullYear(), date.getMonth(), date.getDate()));
    const dayNum = d.getUTCDay() || 7;
    d.setUTCDate(d.getUTCDate() + 4 - dayNum);
    const yearStart = new Date(Date.UTC(d.getUTCFullYear(), 0, 1));
    return Math.ceil((((d.getTime() - yearStart.getTime()) / 86400000) + 1) / 7);
}

// Check if date is weekend
function isWeekend(date: Date): boolean {
    const day = date.getDay();
    return day === 0 || day === 6;
}

// Get relative time string
function getRelativeTime(date: Date): string {
    const now = new Date();
    const diffMs = now.getTime() - date.getTime();
    const diffMins = Math.floor(diffMs / 60000);
    const diffHours = Math.floor(diffMs / 3600000);
    const diffDays = Math.floor(diffMs / 86400000);
    
    if (diffMins < 1) return "just now";
    if (diffMins < 60) return `${diffMins} minute${diffMins > 1 ? "s" : ""} ago`;
    if (diffHours < 24) return `${diffHours} hour${diffHours > 1 ? "s" : ""} ago`;
    return `${diffDays} day${diffDays > 1 ? "s" : ""} ago`;
}
```
