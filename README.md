# time

A lightweight time library and datatype for Carp.

## Installation

```clojure
(load "git@github.com:carpentry-org/time@0.7.2")
```

## Usage

This library exports two important datatypes, `Datetime` and `Duration`.
`Datetime` is meant to be a low friction datatype; this means that it should
be relatively easy to create, modify, and convert to other types!

`Duration` represents a duration on the scale of seconds to weeks. You can add
or subtract one from a `Datetime`, measure the span between two `Datetime`s,
combine and scale deltas, compare them, and render them in a human-readable
form.

### Formatting

Format a `Datetime` into a string using `strftime`:

```clojure
(defn main []
  (println*
    &(Datetime.strftime
      &(Duration.sub &(Datetime.now) &(Duration.days 2))
      "%Y-%m-%d %I:%M:%S.%n %p %z")))
```

### Parsing

Parse a string into a `Datetime` using `strptime`:

```clojure
(defn main []
  (match (Datetime.strptime "2024-03-15 14:30:00" "%Y-%m-%d %H:%M:%S")
    (Result.Success dt) (println* &(Datetime.isoformat &dt))
    (Result.Error e) (println* &e)))
```

`strptime` returns a `(Result Datetime String)`. On failure, the error
contains a message describing what went wrong.

Parsing is strict. Numeric fields take ASCII digits only, though a two-digit
field may be space-padded as in `Nov  6`. Every field must be in its range, the
date must exist (`2100-02-29` is an error), and the whole input must be
consumed. A format without a year parses into year `0`, which is a leap year.

### RFC 3339

`from-rfc3339` reads the timestamps that most JSON APIs send, and `to-rfc3339`
writes them:

```clojure
(defn main []
  (match (Datetime.from-rfc3339 "2024-03-15T14:30:00.25+01:00")
    (Result.Success dt) (println* &(Datetime.to-rfc3339 &(Datetime.to-utc &dt)))
    (Result.Error e) (println* &e)))
```

This prints `2024-03-15T13:30:00.250Z`. A `Datetime` without a timezone is
written as UTC.

### Format specifiers

Both `strftime` and `strptime` support the same set of format specifiers,
mirroring [the C formatting API](http://www.cplusplus.com/reference/ctime/strftime/):

| Specifier | Description                    | Example          |
|-----------|--------------------------------|------------------|
| `%Y`      | 4-digit year                   | `2024`           |
| `%y`      | 2-digit year                   | `24`             |
| `%m`      | Month as zero-padded number    | `03`             |
| `%b`      | Abbreviated month name         | `Mar`            |
| `%B`      | Full month name                | `March`          |
| `%d`      | Day as zero-padded number      | `15`             |
| `%H`      | Hour (24h) as zero-padded number | `14`           |
| `%I`      | Hour (12h) as zero-padded number | `02`           |
| `%p`      | AM or PM                       | `PM`             |
| `%M`      | Minute as zero-padded number   | `30`             |
| `%S`      | Second as zero-padded number   | `45`             |
| `%n`      | Nanoseconds (9 digits)         | `123456789`      |
| `%a`      | Abbreviated weekday name       | `Fri`            |
| `%A`      | Full weekday name              | `Friday`         |
| `%w`      | Weekday as number (0=Mon)      | `4`              |
| `%j`      | Day of year (3 digits)         | `075`            |
| `%U`      | Week number (Sunday start)     | `11`             |
| `%W`      | Week number (Monday start)     | `11`             |
| `%V`      | ISO 8601 week number           | `11`             |
| `%G`      | ISO 8601 week-based year       | `2024`           |
| `%u`      | ISO weekday (1=Mon, 7=Sun)     | `5`              |
| `%z`      | UTC offset                     | `+0530`          |
| `%Z`      | Timezone name                  | `UTC`            |
| `%c`      | Locale datetime                | `Fri Mar 15 14:30:45 2024` |
| `%x`      | ISO date                       | `2024-03-15`     |
| `%X`      | ISO time                       | `14:30:45`       |
| `%F`      | ISO date (`%Y-%m-%d`)          | `2024-03-15`     |
| `%T`      | 24-hour time (`%H:%M:%S`)      | `14:30:45`       |
| `%R`      | 24-hour time (`%H:%M`)         | `14:30`          |
| `%D`      | US date (`%m/%d/%y`)           | `03/15/24`       |
| `%r`      | 12-hour time (`%I:%M:%S %p`)   | `02:30:45 PM`    |
| `%h`      | Abbreviated month (alias `%b`) | `Mar`            |
| `%%`      | Literal `%`                    | `%`              |

When parsing with `strptime`, an explicit calendar date wins: if the format
supplies both a month (`%m`, `%b` or `%B`) and a day (`%d`), the date comes from
those and the week and day-of-year fields are only range-checked. Otherwise the
date is reconstructed from a year plus `%j`, from `%G`/`%V` plus a weekday, or
from a year, `%U` or `%W`, and a weekday. An incomplete set — or a value
impossible for its year, like `%V` of `53` in a 52-week ISO year — is an error.
A weekday on its own carries no date and is ignored.

### Durations

A `Duration` is a duration you can build from seconds up to weeks, shift a
`Datetime` by, or compute from the span between two `Datetime`s:

```clojure
(defn main []
  (let-do [span (Duration.between
                  &(Datetime.date 2024 3 15)
                  &(Datetime.date 2024 3 10))]
    (println* &(Duration.str &span))                       ; => 5d
    (println* &(Duration.str &(Duration.scale &span 2))))) ; => 10d
```

Deltas can be combined (`plus`, `minus`, `negate`, `scale`/`mul`), compared
(`=`, `<`, `>`), and inspected (`zero?`, `pos?`, `neg?`). The total-unit
accessors `to-seconds`, `to-minutes`, `to-hours`, and `to-days` return whole
units, truncated toward zero. `str` renders a delta like `1d 2h 3m 4s`, omitting
zero components and prefixing negatives with `-`.

### Time zones

`ZoneInfo` is a named time zone, such as `Europe/Berlin`, read from the zone
files of the system. `Datetime.in-zone` shows an instant in a zone, and
`Datetime.localize` reads a date and time as local time there. Both find the
offset that holds at that moment:

```clojure
(defn show [dt] (println* &(Datetime.strftime dt "%F %R %Z")))

(defn main []
  (let-do [berlin (Result.unsafe-from-success (ZoneInfo.load "Europe/Berlin"))
           tokyo (Result.unsafe-from-success (ZoneInfo.load "Asia/Tokyo"))
           call (Datetime.from-unix-timestamp 1774620000l)
           nine (Duration.add &(Datetime.date 2026 3 28) &(Duration.hours 9))
           alarm (Datetime.localize &nine &berlin)]
    (show &(Datetime.in-zone &call &berlin)) ; => 2026-03-27 15:00 CET
    (show &(Datetime.in-zone &call &tokyo)) ; => 2026-03-27 23:00 JST

    ; 9:00 every day, on March 29 clocks go forward
    (for [i 0 3]
      (do
        (show &alarm) ; => 2026-03-28 09:00 CET, 2026-03-29 09:00 CEST, ...
        (set! alarm
              (Datetime.localize
                &(Duration.add &alarm &(Duration.days 1))
                &berlin))))))
```

`Duration.add` keeps the old offset, so the loop calls `localize` again after
adding a day. A time that happens twice, when clocks go back, is the first of
the two. A time that doesn't exist, when they go forward, is read with the
offset from before the change, so 02:30 becomes 03:30.

`ZoneInfo.load` returns a `(Result ZoneInfo String)`. If the system has no zone
files, as in many containers, install its `tzdata` package, set the environment
variable `TZDIR` to a directory with a copy, or give the contents of a zone file
to `ZoneInfo.from-bytes`.

## Testing

```
carp -x test/time.carp
```

You can find the API documentation [online](https://veitheller.de/time/)!

<hr/>

Have fun!
