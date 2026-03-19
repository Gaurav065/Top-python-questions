# 🔹 Regex Problem Set (30 Questions | Progressive | Production-Oriented)

## 🟢 Section 1: Foundational but Non-Trivial (1–8)

1. Extract all valid email addresses from a noisy log file where emails may be surrounded by brackets, quotes, or trailing punctuation.

2. Validate usernames:
   - 5–15 characters
   - Only alphanumeric + underscore
   - Cannot start with a digit

3. Extract all IPv4 addresses from a text file, but ensure each octet is between 0–255.

4. Find all dates in formats:
   - `DD-MM-YYYY`
   - `YYYY/MM/DD`
   Normalize extraction (same regex or multiple).

5. Extract hashtags from social media text:
   - Must start with `#`
   - Cannot be only numbers

6. Match all words that:
   - Start and end with same letter
   - Case insensitive

7. Extract monetary values:
   - `$123`, `$123.45`, `USD 123.45`
   - Ignore malformed ones like `$12.345`

8. Identify duplicate consecutive words in a sentence (e.g., `"the the"`).

---

## 🟡 Section 2: Intermediate (Edge Cases + Constraints) (9–18)

9. Validate password:
   - Min 8 chars
   - At least 1 uppercase, 1 lowercase, 1 digit, 1 special char

10. Extract file extensions from filenames, ignoring hidden files like `.gitignore`.

1Extract log level + date.

12. Extract domain names from URLs:
- Handle `http`, `https`, `www`
- Ignore query params

13. Validate Indian phone numbers:
- Optional `+91` or `0`
- 10 digits starting with 6–9

14. Extract quoted text:
- Support both `'` and `"`
- Handle escaped quotes

15. Match HTML tags (opening + closing):
- `<tag>content</tag>`
- No nesting required

16. Remove extra whitespace:
- Convert multiple spaces to single
- Preserve line breaks

17. Extract all numbers that are NOT part of words:
- e.g., `abc123` → ignore `123`

18. Match words that appear at least 3 times in a document.

---

## 🔴 Section 3: Advanced Real-World Patterns (19–26)

19. Extract JSON keys from a JSON-like string without using a JSON parser.

20. Validate credit card numbers:
- 13–16 digits
- Optional spaces or dashes

21. Extract all valid time formats:
- `HH:MM`
- `HH:MM:SS`
- 24-hour format only

22. Match repeated patterns:
- e.g., `"abcabcabc"` (same substring repeated)

23. Extract SQL table names from queries:
- `SELECT * FROM table_name`
- Handle aliases

24. Identify malformed HTML tags:
- Opening tag without closing tag

25. Extract Python function names from code:
- `def function_name(...):`

26. Validate URLs:
- Support protocol
- Domain + optional path
- Reject invalid domains

---

## 🔥 Section 4: Expert / Interview Killers (27–30)

27. Extract nested parentheses content (one level deep only):
- Example: `a(b(c)d)e` → extract `(b(c)d)`

28. Build a regex to split CSV lines:
- Handle commas inside quotes
- Example:
  `"a,b",c,d`

29. Detect and extract duplicated HTML attributes:
- `<input type="text" type="password">`

30. Write a regex to detect potential SQL injection patterns:
- Examples:
  - `' OR 1=1`
  - `-- comment`
  - `UNION SELECT`

---

## 🧠 How to Use This

- Solve 1–8 → master grouping, anchors, quantifiers  
- Solve 9–18 → learn lookaheads, boundaries  
- Solve 19–26 → think like a data engineer parsing messy logs  
- Solve 27–30 → understand regex limits (and when NOT to use it)