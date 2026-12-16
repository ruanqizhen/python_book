# Regular Expressions

:::tip
Regular Expressions (commonly abbreviated as Regex or Regexp) are patterns used to match character combinations in strings. They are like the "Swiss Army knife" of text processing. In many high-level programming languages, regular expressions are considered an extremely important and powerful tool. Although they may seem obscure and difficult at first, once you grasp their core principles, you can easily handle various complex text search, extraction, and replacement tasks.
:::

Python provides excellent support for regular expressions through its built-in `re` module. In this chapter, we will start from the basics, first learning the pattern syntax of regular expressions, and then mastering the practical usage of Python's `re` module.

## Why Do We Need Regular Expressions?

Before learning regular expressions, let's first see what problems they can solve.

Suppose we have a piece of text and need to find all phone numbers in it. The phone numbers might be in formats like `212-555-0199` or `415-555-0142` (i.e., a 3-digit area code followed by a hyphen, a 3-digit prefix, a hyphen, and a 4-digit line number).

If we only used the string methods we've learned so far, the code would be very verbose and fragile:
```python
text = "Please call: 212-555-0199 or 415-555-0142."

# Using only plain string methods, we would need to tediously slice, check lengths,
# check the position of "-", check whether each part is all digits, etc., and it would be very error-prone.
```
With regular expressions, however, we only need to write a concise pattern: `r"\d{3}-\d{3}-\d{4}"`, and call `re.findall()`!

## Basic Syntax of Regular Expressions

A regular expression consists of ordinary characters (such as letters `a` to `z`) and special characters (called "metacharacters"). Metacharacters give regular expressions their powerful pattern description capabilities.

Below are some of the most commonly used syntax rules in regular expressions:

### 1. Character Matching (Character Classes)

| Metacharacter | Description | Example and Explanation |
| :--- | :--- | :--- |
| `.` | Matches **any single character** except newline. | `p.t` can match `pat`, `pet`, `p-t`, `p9t`, etc. |
| `[abc]` | **Character set**: Matches any single character within the brackets. | `p[ae]t` matches only `pat` and `pet`. |
| `[^abc]` | **Negated character set**: Matches any single character NOT within the brackets. | `p[^ae]t` matches `pot`, but not `pat` or `pet`. |
| `[a-z]` | **Character range**: Matches any single character within the specified range. | `[0-9]` matches any digit, `[a-zA-Z]` matches any English letter. |

### 2. Predefined Character Sets (Shorthands)

For convenience, regular expressions provide shorthand sequences (escape sequences) for commonly used character sets:

| Shorthand | Equivalent Character Set (ASCII approximation) | Description |
| :--- | :--- | :--- |
| `\d` | `[0-9]` | Matches any **digit** (d stands for decimal). |
| `\D` | `[^0-9]` | Matches any **non-digit**. |
| `\w` | `[a-zA-Z0-9_]` | Matches any **letter, digit, or underscore** (w stands for word). |
| `\W` | `[^a-zA-Z0-9_]` | Matches any character that is **not a letter, digit, or underscore**. |
| `\s` | `[ \t\n\r\f\v]` | Matches any **whitespace character** (including spaces, tabs, newlines, etc.; s stands for space). |
| `\S` | `[^ \t\n\r\f\v]` | Matches any **non-whitespace character**. |

> [!NOTE]
> **The table above is only an ASCII approximation — do not treat `\d` as `[0-9]`.** For strings, Python 3 uses Unicode mode by default: `\d` also matches full-width digits (such as `１２３`) and other Unicode decimal digits, `\w` includes Chinese and other Unicode letters, and `\s` includes Unicode whitespace such as the ideographic space. The uppercase `\D`, `\W`, and `\S` are likewise complements over the whole Unicode range.
>
> ```python
> import re
>
> print(re.findall(r"\d+", "１２３ and 456"))            # Output: ['１２３', '456'] — full-width digits count
> print(re.findall(r"\w+", "你好 world"))                 # Output: ['你好', 'world'] — Chinese characters are word characters
> print(re.findall(r"\d+", "１２３ and 456", re.ASCII))  # Output: ['456'] — re.ASCII restricts matching to ASCII
> ```
>
> When validating ZIP codes, protocol fields, IDs, or anything else that should accept ASCII only, either pass the `re.ASCII` flag (short form `re.A`) or write an explicit range such as `[0-9]`. Never assume `\d` means `0-9` only.

### 3. Position Anchors

Anchors do not match specific characters but rather **positions between characters** or **string boundaries**:

| Metacharacter | Description | Example |
| :--- | :--- | :--- |
| `^` | Matches the **start** of a string. If multiline mode is enabled, also matches the start of each line. | `^Hello` matches strings starting with "Hello". |
| `$` | Matches the **end** of a string. If multiline mode is enabled, also matches the end of each line. | `world$` matches strings ending with "world". |
| `\b` | Matches a **word boundary** (the position between a word character and a non-word character). | `\bcat\b` matches only the standalone word "cat", not "category" or "copycat". |

### 4. Quantifiers

Quantifiers specify the **number of times** the preceding character or character set should **repeat**:

| Metacharacter | Description | Example and Explanation |
| :--- | :--- | :--- |
| `*` | Repeat **0 or more times** (equivalent to `{0,}`). | `ab*` matches `a`, `ab`, `abb`, `abbb`, etc. |
| `+` | Repeat **1 or more times** (equivalent to `{1,}`). | `ab+` matches `ab`, `abb`, but not `a`. |
| `?` | Repeat **0 or 1 time** (i.e., the character is optional, equivalent to `{0,1}`). | `colors?` matches `color` or `colors`. |
| `{n}` | Repeat exactly **n times**. | `\d{6}` matches 6 consecutive digits (like a zip code). |
| `{n,}` | Repeat **at least n times**. | `\d{3,}` matches 3 or more consecutive digits. |
| `{n,m}` | Repeat **n to m times**. | `\d{3,5}` matches 3, 4, or 5 consecutive digits. |

> [!WARNING]
> **Greedy vs. Non-greedy**
>
> By default, all quantifiers are **greedy**, meaning they match as many characters as possible.
> For example, using the pattern `a.*b` to match the string `"a1b2b3b"` will match the entire `"a1b2b3b"` (up to the last `b`).
> To make it **non-greedy (lazy)** — matching as few characters as possible — simply add a question mark `?` after the quantifier.
> For example, using the pattern `a.*?b` to match the same string will only match up to the first `b`, i.e., `"a1b"`.

### 5. Grouping and Alternation

- **Grouping `(...)`**: Parentheses are used to combine multiple characters into a single unit, allowing quantifiers to apply to the whole group. Additionally, parentheses "capture" the matched substring for later extraction. For example, `(ab)+` can match `ab`, `abab`, `ababab`, etc.
- **Alternation `|`**: Acts as a logical OR, matching one of several alternative patterns. For example, `cat|dog` matches either `cat` or `dog`. It is often used with parentheses, such as `I like (apples|bananas).`
- **Named groups `(?P<name>...)`**: Give a group a name and retrieve it later with `group("name")`. Once you have several groups, counting parentheses is error-prone; a name explains itself (see "Group Capturing" below for a worked example).
- **Lookahead assertions `(?=...)`**: A zero-width assertion that checks what follows without actually consuming any characters. For example, `r"\d+(?= dollars)"` extracts only the number before " dollars", and the word itself is not part of the match. The negative form `(?!...)` means what follows must **not** match the pattern.

---

## Python's `re` Module in Practice

Now that we've mastered the basic syntax of regular expressions, let's see how to use them in Python code.

### The Magic of Raw Strings

When writing regular expressions in Python, **it is strongly recommended to use raw strings (strings prefixed with `r`)**, such as `r"\d{3}-\d{8}"`.

Why is this? Because in ordinary strings, the backslash `\` acts as an escape character (e.g., `\n` represents a newline, `\t` represents a tab). Without raw strings, to represent `\d` in a regex, you would have to write `"\\d"`. To match a literal backslash `\`, you would even need to write `"\\\\"` (the notorious four-backslash nightmare!).

By using `r"..."`, Python passes backslashes directly to the regex engine without escaping, keeping the code much cleaner:
```python
# Recommended approach
pattern = r"\d+"
```

### 1. Finding the First Match: `re.search()`, `re.match()`, and `re.fullmatch()`

All three functions find matches in a string, but they anchor the match differently:
- **`re.match()`**: **Must match from the beginning of the string (index 0)**. If the start of the string does not match the pattern, it returns `None` — but it only cares about the beginning, not about whatever trails after the match.
- **`re.search()`**: Scans through the **entire string** to find the first match.
- **`re.fullmatch()`**: Requires the **entire string**, from start to finish, to match the pattern; one extra character is enough to fail. This is the right tool for validating input.

**New in Python 3.15**: `re.match()` has a more explicit alias, `re.prefixmatch()` (and `pattern.prefixmatch()` on compiled patterns), with identical behavior. New code should prefer `re.prefixmatch()` — the name says what it does. The old name keeps working and will not be removed, so existing code needs no changes. This is a nice example of the explicitness theme from the [Coding Style](coding_style) chapter. Note that `prefixmatch` and `fullmatch` are not the same thing: the former only anchors at the start and tolerates extra trailing characters, while the latter requires the whole string to conform.

Both return a **Match object** when a match is found, and `None` when there is no match.

```python
import re

text = "Python is 100% awesome, 99% useful!"

# match must match from the beginning
match_result = re.match(r"\d+", text)
print(f"re.match result: {match_result}")  # Output: None, because the string starts with "Python", not digits

# search looks for the first match in the entire string
search_result = re.search(r"\d+", text)
print(f"re.search result: {search_result}")  # Returns a Match object

if search_result:
    # Use the Match object's group() to get the matched text
    print(f"Matched content: {search_result.group()}")  # Output: 100
    # Get the start and end indices of the match in the original string
    print(f"Match position: {search_result.span()}")       # Output: (10, 13)

# fullmatch requires the entire string to conform — the right choice for validation
print(re.fullmatch(r"\d{6}", "123456"))    # Returns a Match object
print(re.fullmatch(r"\d{6}", "1234567"))   # Output: None — one extra digit is enough to fail
print(re.match(r"\d{6}", "1234567").group())  # Output: 123456 — a matching prefix is enough, a trap if you meant to validate
```

Do not use `^...$` as a substitute for `fullmatch`, either: `$` can also match just **before** a trailing newline, so `"123456\n"` passes `r"^\d{6}$"` but fails `re.fullmatch(r"\d{6}", ...)`.

### 2. Finding All Matches: `re.findall()` and `re.finditer()`

- **`re.findall()`**: Finds **all** matches of the pattern in the string and returns them as a **list** of matching substrings.
- **`re.finditer()`**: Returns an **iterator** that yields a Match object for each match. When processing very long text, using `re.finditer()` saves a lot of memory by yielding matches one by one rather than loading them all into memory at once.

```python
import re

text = "Python is 100% awesome, 99% useful, and 0% boring!"

# findall returns a list of plain text
numbers = re.findall(r"\d+", text)
print(f"findall result: {numbers}")  # Output: ['100', '99', '0']

# finditer returns an iterator of Match objects, allowing access to each match's specific position
for m in re.finditer(r"\d+", text):
    print(f"Found number: {m.group()}, position: {m.span()}")
```

### 3. Powerful Text Replacement: `re.sub()`

`re.sub(pattern, repl, string)` replaces occurrences of the pattern in the string with the replacement text `repl`.

```python
import re

text = "My phone number is 212-555-0199, his phone number is 415-555-0142."

# Example 1: Replace hyphens in phone numbers with spaces
new_text = re.sub(r"-", " ", text)
print(new_text)  # Output: My phone number is 212 555 0199, his phone number is 415 555 0142.

# Example 2: Phone number masking (hide the middle three digits)
# We use parentheses to split the phone number into three groups: first 3 digits, middle 3 digits, last 4 digits
# \1, \2, \3 correspond to the captured content of the first, second, and third groups respectively. We replace the second group with ***
secure_text = re.sub(r"(\d{3})-(\d{3})-(\d{4})", r"\1-***-\3", text)
print(secure_text)  # Output: My phone number is 212-***-0199, his phone number is 415-***-0142.
```

> [!TIP]
> The replacement `repl` in `re.sub()` can be either a string or a **function**!
> This function takes a Match object as its argument and returns the replacement string. This is extremely powerful for scenarios where the replacement text needs to be computed dynamically:
> ```python
> # Dynamic replacement: double all numbers in the text
> text = "Alex has 5 apples and 12 bananas."
> doubled_text = re.sub(r"\d+", lambda m: str(int(m.group()) * 2), text)
> print(doubled_text)  # Output: Alex has 10 apples and 24 bananas.
> ```

### 4. String Splitting: `re.split()`

Python's built-in `str.split()` can only split by a fixed separator, whereas `re.split()` can split strings based on complex regular expression patterns.

```python
import re

text = "apple,banana;orange   watermelon\tcantaloupe"

# Split by commas, semicolons, or any whitespace (including tabs)
fruits = re.split(r"[,;]|\s+", text)
print(fruits)  # Output: ['apple', 'banana', 'orange', 'watermelon', 'cantaloupe']
```

---

## Compiling Regular Expressions: `re.compile()`

In real-world development, if the same regular expression is used repeatedly (for example, inside a loop), parsing the regex pattern every time can be inefficient.

In such cases, we can use `re.compile()` to **pre-compile** the regex pattern into a reusable `Pattern` object. The compiled object can then call methods like `search()`, `findall()`, `sub()`, etc., which optimizes runtime performance.

```python
import re

# Compile the regular expression (10-digit phone numbers)
phone_pattern = re.compile(r"\b[2-9]\d{9}\b")

# Call methods directly on the Pattern object, no need to pass the pattern argument again
text1 = "Contact: 2125550199"
text2 = "Customer service: 4155550142"

print(phone_pattern.search(text1).group())  # Output: 2125550199
print(phone_pattern.search(text2).group())  # Output: 4155550142
```

---

## Group Capturing and Match Objects

When a regular expression contains parentheses `(...)`, they capture the corresponding matched substrings. We can extract these captured subgroups using specific methods of the Match object:

- `group(0)` or `group()`: Returns the **entire** matched text.
- `group(n)`: Returns the text captured by the **n-th** parenthesized group (1-indexed).
- `groups()`: Returns the content captured by all parenthesized groups as a **tuple**.

```python
import re

email = "user.name@example.com"
# Group 1: Username (\w+\.?\w+)
# Group 2: Domain (\w+\.\w+)
pattern = r"^([\w\.]+)@([\w\.]+)$"

match = re.match(pattern, email)  # Python 3.15+: re.prefixmatch(pattern, email) is equivalent but more explicit
if match:
    print(f"Full email: {match.group(0)}")   # Output: user.name@example.com
    print(f"Username:   {match.group(1)}")   # Output: user.name
    print(f"Domain:     {match.group(2)}")   # Output: example.com
    print(f"All groups: {match.groups()}")    # Output: ('user.name', 'example.com')
```

> [!WARNING]
> **The email pattern above is a teaching simplification — do not use it for real validation.** It happily accepts consecutive dots and a leading dot, so `a..b@example..com` and `.a@example.com` both pass, and the domain does not even need to contain a dot. Real email addresses follow far more intricate rules, and a hand-written "perfect" email regex is almost guaranteed to be wrong. For real validation, use the dedicated `email-validator` library (`from email_validator import validate_email`); and to confirm an address actually belongs to the user, the only reliable method is sending a confirmation link to it.

#### Named Groups `(?P<name>...)`

Once you have more than two or three groups — or come back to the pattern weeks later — retrieving values by number with `group(1)`, `group(2)`, and so on is an easy place to miscount. Named groups explain themselves, and `groupdict()` hands you all of them as a dictionary at once:

```python
import re

m = re.search(r"(?P<year>\d{4})-(?P<month>\d{2})-(?P<day>\d{2})", "Published on 2026-12-13")
print(m.group("year"))   # Output: 2026
print(m.groupdict())     # Output: {'year': '2026', 'month': '12', 'day': '13'}
```

#### Lookahead Assertions `(?=...)`

A lookahead stands at the current position and peeks ahead: the match succeeds only if what follows fits the pattern, but no characters are consumed. Beyond extracting the amount before the word "dollars", lookaheads are a common way to validate that several conditions hold at once:

```python
import re

print(re.findall(r"\d+(?= dollars)", "100 dollars, 200 euros"))  # Output: ['100']

# Password validation: at least 8 characters, containing both letters and digits
password_pattern = r"(?=.*\d)(?=.*[A-Za-z]).{8,}"
print(bool(re.fullmatch(password_pattern, "abcd1234")))  # Output: True
print(bool(re.fullmatch(password_pattern, "abcdefgh")))  # Output: False — no digit
```

Both `(?=...)` assertions peek ahead from the start — one checks that a digit appears somewhere ahead, the other that a letter does — without moving the match position; only then does `.{8,}` actually match the whole string. The negative form `(?!...)` means the pattern must **not** appear ahead.

> [!NOTE]
> **Non-capturing Groups `(?:...)`**
>
> Sometimes, we use parentheses solely to group characters together to apply a quantifier (e.g., `(?:abc)+` to match one or more repetitions of `abc`), without needing to capture the substring or retrieve it via `groups()`.
> In such cases, add `?:` immediately after the opening parenthesis to define a **non-capturing group**. This is useful for optimizing performance and avoiding clutter in group indices.

---

## Regular Expression Flags

Python's `re` module allows passing optional flag arguments to adjust matching behavior. Multiple flags can be combined using the bitwise OR operator `|`:

| Flag Name | Short Form | Description |
| :--- | :--- | :--- |
| `re.IGNORECASE` | `re.I` | Perform **case-insensitive** matching. |
| `re.MULTILINE` | `re.M` | **Multiline mode**. Causes `^` to match the start of the string and the start of each line, and `$` to match the end of the string and the end of each line. |
| `re.DOTALL` | `re.S` | **Dot-all mode**. Causes the `.` metacharacter to match any character, including the newline character `\n`. |
| `re.ASCII` | `re.A` | **ASCII-only mode**. Causes `\d`, `\w`, `\s`, and friends to match ASCII characters only, excluding full-width digits, Chinese characters, and other Unicode characters. |

```python
import re

# 1. Ignore case
text = "Python python PYTHON"
print(re.findall(r"python", text, re.IGNORECASE))  # Output: ['Python', 'python', 'PYTHON']

# 2. Dot-all mode (DOTALL)
html = "<div>first line\nsecond line</div>"
# By default, . cannot span newlines, so matching fails
print(re.search(r"<div>.*</div>", html))  # Output: None
# With re.S, . can match newlines
print(re.search(r"<div>.*</div>", html, re.S).group())  
# Output: <div>first line\nsecond line</div>
```

---

## Beware Catastrophic Backtracking (ReDoS)

When a match fails, the regex engine "backtracks" — it steps back and retries with a different way of splitting up the input. That is normally harmless, but with **nested quantifiers** it can explode: matching `(a+)+$` against a run of `a`s followed by `!` (`aaaaaaaaaaaaaaaa!`), an input that *almost* matches, forces the engine to try every possible way of partitioning those `a`s before it finally gives up. The running time grows exponentially with the length of the input. This is **catastrophic backtracking**.

If the pattern runs on user-controlled input, an attacker only needs one long crafted string to pin the CPU — an attack known as **ReDoS** (Regular Expression Denial of Service). Python's `re` module has no timeout parameter, so the defense has to be built into the pattern itself: avoid nested or overlapping quantifiers such as `(a+)+` and `(a|aa)+` (`(a+)+` can simply be written as `a+`), cap the length of the input, and test your patterns against long near-miss strings.

---

## Practice Exercises

Writing and testing regular expressions yourself is the best way to master them. Try completing the following exercises:

1. **Basic Validation**: Write a regular expression to validate whether an input string is a valid US ZIP code (a 5-digit number, or 5 digits followed by a hyphen and 4 digits). Hint: use `fullmatch`, and decide whether full-width digits should count.
2. **Extract Information**: Given HTML text, write a program to extract all link URLs (i.e., the values of `href` attributes).
   For example, extract `https://google.com` from `<a href="https://google.com">Google</a>`.
3. **Text Masking**: Write a program using `re.sub()` to locate US Social Security Numbers (SSNs in the format `XXX-XX-XXXX`) and replace the middle two digits with `**` (e.g., `XXX-**-XXXX`).
4. **Log Parsing**: Suppose you have the following line from a web server log:
   `192.168.1.100 - - [28/May/2026:12:34:56 +0800] "GET /index.html HTTP/1.1" 200 4523`
   Write a regular expression to extract: the IP address, request time, request method (e.g., GET/POST), request path, and HTTP status code.
5. **Word Frequency Statistics**: Write a program that uses `re.split()` to extract all individual words from an English paragraph (filtering out punctuation like commas, periods, exclamation marks, and quotes) and then count them to find the top 3 most common words.
