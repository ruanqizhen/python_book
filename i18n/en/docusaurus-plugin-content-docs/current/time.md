# Time

In programming, handling time seems simple at first glance but is notoriously error-prone. From querying the current time to managing complex cross-timezone scheduling, Python provides robust tools to navigate temporal logic.

## Common Modules

Python offers several built-in and third-party libraries for handling time, each serving a different purpose:

* **time**: The most basic module, mainly dealing with timestamps and operations related to the underlying system time.
* **datetime**: The most commonly used module, providing objects such as `date`, `time`, `datetime`, and `timedelta`, with a more object-oriented interface that is easy to use.
* **calendar**: Specializes in calendar-related operations, such as printing monthly calendars and determining leap years.
* **zoneinfo** (Python 3.9+) / **pytz**: Used for handling complex timezone issues. `zoneinfo` is the modern solution added to the standard library in Python 3.9, while `pytz` is the established third-party library.
* **dateutil**: This is a powerful third-party library (requires `pip install python-dateutil`; see the installation conventions in [All-Powerful](all_powerful#install)) that can parse all kinds of bizarre time strings and supports relative time calculations (e.g., "this day next month").

## Getting the Current Time

Querying the current time is a fundamental operation. In a previous section, we used the `time` module to [measure function execution time](decorator#timing-function-execution). However, if you need to work with specific calendar fields like year, month, or day, the `datetime` module is far more convenient.

### Using the time Module

The `time` module primarily operates on Unix timestamps. A timestamp is the total number of seconds elapsed since the Unix epoch (January 1, 1970, 00:00:00 UTC).

```python
import time

current_timestamp = time.time()       # Get the current timestamp (float)
local_time_struct = time.localtime()  # Get local time (returns a struct_time object)
formatted_time = time.strftime('%Y-%m-%d %H:%M:%S', local_time_struct)  # Format

print(f"Timestamp: {current_timestamp}")
print(f"Local time: {formatted_time}")

```

### Using the datetime Module

The `datetime` module offers a more object-oriented and intuitive API, returning datetime instances with accessible attributes like `.year`, `.month`, and `.day`:

```python
from datetime import datetime

now = datetime.now()  # Get the current datetime object
print(f"Current time: {now}")
print(f"Today is: {now.year} year, {now.month} month, {now.day} day")

```

Note: `datetime.now()` with no arguments returns a "naive" time — it knows what the wall clock says, but not which timezone it is in. This chapter uses it a lot for simplicity, but in production code, get into the habit of passing a timezone: `datetime.now(ZoneInfo("Asia/Shanghai"))`, or `datetime.now(UTC)` (`UTC` is a ready-made UTC timezone object provided by the `datetime` module since Python 3.11). See [Setting Time Zones](#setting-time-zones) below for the reasoning.

While we are at it, beware a trap common in older tutorials: `datetime.utcnow()` looks like "get the current UTC time", but it actually returns a naive time whose value merely happens to be computed in UTC; comparing or doing arithmetic with timezone-aware times then goes wrong. It was deprecated in Python 3.12 (calling it emits a `DeprecationWarning`), so stop copying it from old code — the correct spelling is `datetime.now(UTC)`.

## Time Formatting and Parsing

We frequently need to convert between human-readable strings and computer-operable time objects. This is primarily done using two functions: `strftime` (String Format Time, for formatting objects to strings) and `strptime` (String Parse Time, for parsing strings into objects).

### Formatting Time to String (strftime)

```python
from datetime import datetime

now = datetime.now()
# Format as the familiar "year-month-day hour:minute:second"
formatted_time = now.strftime('%Y-%m-%d %H:%M:%S')
print(f"Formatted time: {formatted_time}")

```

### Parsing String to Time Object (strptime)

```python
from datetime import datetime

time_str = '2024-12-08 12:00:00'
# Note: The format used for parsing must exactly match the string
dt_obj = datetime.strptime(time_str, '%Y-%m-%d %H:%M:%S')
print(f"Parsed object type: {type(dt_obj)}")
print(f"Parsed time: {dt_obj}")

```

### Parsing ISO-Format Strings (fromisoformat)

In real projects, the time strings returned by servers and APIs are mostly in ISO 8601 format, such as `'2024-12-08T12:00:00+08:00'`. There is no need to hand-build a `strptime` format for these: `fromisoformat` parses them directly and picks up the timezone information automatically:

```python
from datetime import datetime, date

dt_obj = datetime.fromisoformat('2024-12-08T12:00:00+08:00')
print(dt_obj)          # 2024-12-08 12:00:00+08:00 (timezone-aware)
print(dt_obj.tzinfo)   # UTC+08:00

# For a date-only string with no time of day, use date.fromisoformat
d = date.fromisoformat('2024-12-08')
print(d)               # 2024-12-08

```

Since Python 3.11, `fromisoformat` also parses UTC times ending in `Z` directly (e.g. `'2024-12-08T12:00:00Z'`). Rule of thumb: **if the string is ISO format, use `fromisoformat`; only reach for `strptime` and its manual format matching when the format is truly odd.**

**Common Formatting Symbols Reference:**

* `%Y`: 4-digit year (2024)
* `%m`: Month (01-12)
* `%d`: Day (01-31)
* `%H`: Hour in 24-hour format (00-23)
* `%M`: Minute (00-59)
* `%S`: Second (00-59)

## Time Arithmetic

### Measuring Code Execution Time

Measuring how long a block of code takes to run is a basic profiling task. Note: **do not use `time.time()` for timing.** `time.time()` reads the system wall clock, which NTP synchronization or a manual change of the system time can jump forwards — or even backwards — making your measured duration suddenly balloon or go negative. The right tool is `time.perf_counter()`: it reads a monotonic, high-resolution timer that only ever moves forward, built specifically for measuring intervals (its absolute value is meaningless; only differences matter).

```python
import time

start_time = time.perf_counter()

# Simulate a time-consuming operation
time.sleep(1)

end_time = time.perf_counter()

print(f"Code execution time: {end_time - start_time:.4f} seconds")

```

If the code under test is tiny (say, comparing two ways of writing something), a single run is too short and too noisy. That is what the standard library's `timeit` module is for: it runs the code many times and reports the total, while avoiding common measurement pitfalls.

```python
import timeit

# Run sum(range(100)) 10000 times and return the total seconds
total = timeit.timeit("sum(range(100))", number=10000)
print(f"Average per run: {total / 10000 * 1e6:.2f} microseconds")

```

It also works from the command line: `python -m timeit "sum(range(100))"`. Rule of thumb: **use `perf_counter` to time a stretch of workflow, `timeit` to benchmark small snippets, and reserve `time.time()` for getting the current timestamp.**

### Adding and Subtracting Time (timedelta)

To calculate future or past dates (e.g., "tomorrow at this time" or "three days ago"), we use the `timedelta` class from the `datetime` module, which represents a duration.

```python
from datetime import datetime, timedelta

now = datetime.now()
one_day = timedelta(days=1)
three_hours = timedelta(hours=3)

tomorrow = now + one_day
yesterday = now - one_day
future_time = now + three_hours

print(f"Now: {now}")
print(f"Tomorrow: {tomorrow}")
print(f"Yesterday: {yesterday}")
print(f"Three hours later: {future_time}")

```

### Calculating Time Difference

Subtracting one `datetime` object from another yields a `timedelta` object representing the duration between them.

```python
from datetime import datetime

start = datetime(2024, 12, 1)
end = datetime(2024, 12, 8)

delta = end - start
print(f"Difference in days: {delta.days}")
print(f"Total difference in seconds: {delta.total_seconds()}")

```

## Timestamp Conversion

When storing time data (such as in databases), timestamps are generally the most compatible and efficient format. However, for user-facing displays, we convert them into datetime objects or formatted strings.

### Converting Timestamp to Time Object

```python
from datetime import datetime

timestamp = 1702048400
# fromtimestamp converts seconds to a datetime object
dt_obj = datetime.fromtimestamp(timestamp)
print(f"Time object: {dt_obj}")

```

### Converting Time Object to Timestamp

```python
from datetime import datetime

dt_obj = datetime(2024, 12, 8, 12, 0, 0)
timestamp = dt_obj.timestamp()
print(f"Timestamp: {timestamp}")

```

## Setting Time Zones

Managing time zones is often the most complex aspect of working with time. In Python, `datetime` objects are "naive" by default, meaning they do not contain any timezone information.

### Using zoneinfo (Recommended, Python 3.9+)

Introduced in Python 3.9, the standard library's `zoneinfo` module is the recommended modern solution for handling time zones.

```python
from datetime import datetime
from zoneinfo import ZoneInfo

# Get the current UTC time
utc_time = datetime.now(ZoneInfo("UTC"))
print(f"UTC time: {utc_time}")

# Convert to Shanghai time
shanghai_time = utc_time.astimezone(ZoneInfo("Asia/Shanghai"))
print(f"Shanghai time: {shanghai_time}")

# Convert to New York time
ny_time = utc_time.astimezone(ZoneInfo("America/New_York"))
print(f"New York time: {ny_time}")

```

UTC is the most commonly used timezone of all, and since Python 3.11 the `datetime` module provides a ready-made `UTC` object for it, which reads more concisely: after `from datetime import datetime, UTC`, `datetime.now(UTC)` is equivalent to `datetime.now(ZoneInfo("UTC"))` above. This is exactly the production habit mentioned earlier — always pass a timezone to `now()`.

### Using pytz (Legacy / Compatibility)

For older Python versions or legacy codebases, the third-party `pytz` library remains widely used.

```python
from datetime import datetime
import pytz

# Get the current time with timezone
utc_time = datetime.now(pytz.utc)

# Define the target timezone
local_tz = pytz.timezone('Asia/Shanghai')

# Convert timezone
local_time = utc_time.astimezone(local_tz)

print("UTC Time:", utc_time)
print("Local Time:", local_time)

```

## Calendar

### Printing a Monthly Calendar

The `calendar` module provides plain-text calendar utilities, making it ideal for command-line tools. The `calendar.month(year, month)` function returns a formatted multi-line string representing the calendar for a given month.

This function has 4 parameters:

* `theyear` (required): Specifies the year.
* `themonth` (required): Specifies the month (1-12).
* `w` (optional): Width of spacing between date columns, defaults to 0.
* `l` (optional): Height of spacing between rows, defaults to 0.

```python
import calendar
print(calendar.month(2025, 1))

```

The output is:

```
    January 2025
Mo Tu We Th Fr Sa Su
       1  2  3  4  5
 6  7  8  9 10 11 12
13 14 15 16 17 18 19
20 21 22 23 24 25 26
27 28 29 30 31

```

### Checking for Leap Years

Instead of writing custom logic to check divisibility by 4, 100, and 400, you can directly use built-in module functions:

```python
import calendar

year = 2024
is_leap = calendar.isleap(year)
print(f"Is {year} a leap year? {is_leap}")

# Count how many leap years are in a range
# Note the interval is half-open, [2000, 2024): 2000 is included, 2024 itself is not
leap_days = calendar.leapdays(2000, 2024)
print(f"Leap years from 2000 (inclusive) to 2024 (exclusive): {leap_days}")  # Prints 6

```
