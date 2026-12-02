## Lesson Plan: Entity Feed Normaliser 

The aim of the lessons I am creating is to learn each of the things I had to google / found hard in the capstone. Every lesson maps to one piece of the final project, so by the end you've built all the parts and rebuilding the whole thing is mostly assembly.

### How each lesson works
Each lesson takes about 15 to 20 minutes and has four parts:
1. Objective: one sentence saying what you'll be able to do.
2. How it works: a short explanation with 2 or 3 tiny examples to run yourself.
3. Task: you write the code in your own scratch notebook, on a different domain (books, products, sensor readings, not entities). That way you can't copy and paste, and you have to apply the idea. I'll give you assert checks to confirm it works.
4. Close-the-tab retrieval: you rewrite the key snippet from memory with no docs. This is the step that builds recall, and it's the one that matters most for an interview.

Every lesson after the first also opens with a 2-minute recall question from an earlier lesson, so nothing fades before the capstone. 

### The lessons

#### 1. Cleaning Strings

**Objective**

Learn to clean and normalise strings using:
- `strip()`, `rstrip()`
- `split()` and `join()`
- `lower()`

Understand that `rstrip(".,")` removes any trailing characters contained in the argument, rather than a specific substring.

**Practical exercise**

Write `clean_title()` to clean messy book titles.

Example:

```python
" the hobbit!! "  →  "the hobbit"
```

**Connection to the original project:** `normalise_name`

---

#### 2. Safe Access and Validation

**Objective**

Learn to handle unreliable data safely using:
- `.get()` for dictionary access
- `isinstance()` for type checking
- Truthiness and falsy values
- `x or []` for safe iteration

Understand how to skip malformed records rather than allowing them to crash the program.

**Practical exercise**

Write `is_valid_product()` to reject records containing:
- Missing fields
- `None` values
- Non-string values
- Whitespace-only strings

**Connection to the original project:** Requirement 1

---

#### 3. Errors and Exception Handling

**Objective**

Understand common Python exceptions and how to handle them appropriately:
- `ValueError`
- `TypeError`
- `KeyError`
- `AttributeError`
- Handling `NaN` values
- Catching the narrowest appropriate exception with `try/except`

**Practical exercise**

Write `parse_temperature()` to process sensor readings.

Return `None` when a reading is unparseable or outside the permitted range.

**Connection to the original project:** `parse_score`

---

#### 4. Timestamps and Datetimes

**Objective**

Learn to:
- Parse ISO timestamps using `fromisoformat()`
- Compare datetime objects
- Understand timezone-aware versus timezone-naive datetimes
- Recognise why comparing timestamp strings can be unreliable

**Practical exercise**

Given a collection of messy ISO timestamp strings:
1. Identify the latest reading.
2. Handle invalid timestamps.
3. Explain why comparing timestamp strings directly can be risky.

**Connection to the original project:** `latest_timestamp`

---

#### 5. Sets and Per-Field Merging

**Objective**

Learn to work with sets and understand how to merge duplicate records using different rules for different fields.

Key concepts:
- `set()`
- `.add()`
- `sorted()`
- `max()`
- Field-specific merging strategies

Understand that merging records does not mean applying one universal rule to every field.

**Practical exercise**

Merge three duplicate customer records into one:
- Keep the maximum spend.
- Combine tags using a set union.
- Return tags in sorted order.

**Connection to the original project:** The merge model — the biggest identified knowledge gap.

---

#### 6. Grouping with Dictionaries

**Objective**

Learn to group and