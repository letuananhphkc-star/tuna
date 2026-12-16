# Chapter 03 – Built-In Data Structures, Functions, and Files

## Technical Learning Report

**HUST Business Analytics Club (HBAC)**

**Generation 6 – Research & Development**

---

| Information | Details |
|---|---|
| Author | Le Van Tuan Anh |
| Reference Book | Python for Data Analysis |
| Book Author | Wes McKinney |
| Edition | Third Edition, 2022 |
| Chapter | Chapter 03 |
| Scope | Sections 3.1, 3.2 and 3.3 |
| Programming Language | Python 3 |
| Development Environment | Google Colab |
| Application Domain | E-commerce Data Analysis |
| Submission Date | December 13, 2026 |

---

## 1. Chapter Overview

Python provides a collection of built-in data structures and
programming tools that form the foundation of data analysis.

Chapter 3 of *Python for Data Analysis* by Wes McKinney (2022)
introduces three fundamental areas of Python programming:
data structures and sequences, functions, and file operations.

These concepts are essential for understanding how data can
be stored, organized, transformed, validated, and retrieved
before applying specialized analytical libraries such as
NumPy and pandas.

In practical business environments, raw data frequently
contains missing values, duplicated records, inconsistent
formatting, and invalid numerical information. Processing
these datasets requires an understanding of both Python
syntax and appropriate data processing techniques.

This report examines the theoretical foundations of Chapter 3
and demonstrates their practical applications through an
e-commerce data analysis case study.

The implementation focuses on customer retention analysis,
product data cleaning, revenue aggregation, transaction
validation, and automated file processing.

Two performance benchmarks are also conducted to investigate
how the choice of data structures and algorithms affects
execution time.

### 1.1. Scope of the Report

| Section | Main Topics |
|---|---|
| 3.1. Data Structures and Sequences | Tuples, lists, dictionaries, sets, slicing and comprehensions |
| 3.2. Functions | Function arguments, namespaces, lambda expressions, generators and exception handling |
| 3.3. Files and the Operating System | File operations, context managers, UTF-8 encoding and binary data |

### 1.2. Practical Context

The practical component of this report uses synthetic
e-commerce datasets to simulate common business analytics
problems.

The following questions guide the implementation:

- How can customer transaction histories be represented efficiently?
- How can returning and newly observed customers be identified?
- How can inconsistent product information be standardized?
- How can invalid transactions be detected and handled?
- How does the choice of data structure affect processing performance?
- How can raw transaction records be transformed into a clean dataset?

The final implementation integrates these concepts into an
Extract, Transform, Load (ETL) pipeline that processes raw
order records and exports validated transaction data.

---

## 2. Learning Objectives

Upon completion of this chapter, learners should be able
to achieve the following objectives.

### 2.1. Data Structures and Sequences

- Distinguish between mutable and immutable data structures.
- Select appropriate collections based on ordering,
  uniqueness, mutability, and lookup requirements.
- Apply tuple unpacking, indexing, and sequence slicing.
- Perform dictionary-based aggregation and set operations.
- Utilize built-in sequence functions such as `enumerate()`,
  `zip()`, `sorted()`, and `reversed()`.
- Construct list, dictionary, set, and nested comprehensions.

### 2.2. Functions and Data Transformation

- Define reusable functions with positional, keyword,
  and default arguments.
- Explain variable scope and namespace resolution.
- Return multiple values using tuple packing and unpacking.
- Treat functions as first-class objects.
- Apply lambda expressions to custom sorting operations.
- Implement generators for memory-efficient sequential processing.
- Use `itertools.groupby()` to aggregate consecutive records.
- Handle expected exceptions without hiding unrelated errors.

### 2.3. File Processing and Data Validation

- Read and write text files using context managers.
- Distinguish between text and binary file operations.
- Explain the relationship between Unicode and UTF-8 encoding.
- Validate transaction records before further analysis.
- Export structured datasets using the CSV module.

### 2.4. Analytical and Computational Skills

- Compare algorithmic time complexity across different
  data structures.
- Measure execution performance using the `timeit` module.
- Interpret benchmark results and identify computational
  trade-offs.
- Calculate business metrics such as customer retention,
  revenue contribution, and conversion rates.
- Design a reproducible ETL workflow using Python's
  standard library.

---

## 3. Fundamental Concepts

This section introduces the fundamental concepts required
to understand Python's built-in data structures, functions,
and file processing mechanisms.

These concepts provide the theoretical foundation for the
implementation and practical applications presented in
subsequent sections.
The following descriptions are based on McKinney (2022,
Chapter 3) and the official Python documentation on

### 3.1. Built-In Data Structures

A data structure is a method of organizing and storing
data so that it can be accessed, modified, and processed
efficiently.

Python provides four fundamental built-in collections
that are particularly useful in data analysis: tuples,
lists, dictionaries, and sets.


[data structures](https://docs.python.org/3/tutorial/datastructures.html).
#### 3.1.1. Tuple

A tuple is an ordered and immutable collection of Python
objects. Its elements can be accessed through indexing
and slicing.

Tuples are suitable for representing structured records
whose fields should remain fixed, such as customer
identifiers, transaction records, and geographical
coordinates.

Example: `("C001", "Gold", 500000)`

This tuple represents a customer ID, membership tier,
and total spending.

#### 3.1.2. List

A list is an ordered and mutable collection that supports
dynamic insertion, deletion, replacement, and sorting.

Lists are appropriate for datasets that require frequent
updates or sequential processing.

Example: `[120, 250, 180, 320, 400]`

This list represents a sequence of daily sales values.

#### 3.1.3. Dictionary

A dictionary is a collection of key-value pairs that
provides efficient access to values through unique keys.

Dictionary keys must be hashable, while values may contain
arbitrary Python objects.

Dictionaries preserve insertion order in modern Python
versions and are commonly used for data aggregation,
frequency counting, and structured record representation.

Example: `{"Laptop": 45000, "Phone": 25000}`

This dictionary associates product categories with their
corresponding revenue.

#### 3.1.4. Set

A set is an unordered collection of unique, hashable
elements.

Sets support mathematical operations such as union,
intersection, difference, and symmetric difference.

They are particularly useful for duplicate removal,
membership testing, and customer segmentation.

Example: `{"C001", "C002", "C003"}`

#### 3.1.5. Comparison of Built-In Collections

| Property | Tuple | List | Dictionary | Set |
|---|---|---|---|---|
| Mutable | No | Yes | Yes | Yes |
| Ordered | Yes | Yes | Insertion order | No |
| Duplicate elements | Yes | Yes | Unique keys | No |
| Positional indexing | Yes | Yes | No | No |
| Slicing | Yes | Yes | No | No |
| Membership testing | O(n) | O(n) | O(1) average | O(1) average |

**Table 1.** Comparison of Python's built-in collections.

Dictionary membership testing refers to searching for keys.
The average complexity of hash-based lookup assumes
well-distributed hash values.

### 3.2. Mutability and Immutability

Mutability describes whether the internal state of an
object can be modified after its creation.

Mutable objects allow their contents to be changed
without creating a replacement object. Immutable objects
do not allow their own stored values or references to
be reassigned after creation.

| Mutable Objects | Immutable Objects |
|---|---|
| List | Tuple |
| Dictionary | String |
| Set | Integer |
| Bytearray | Float |

**Table 2.** Examples of mutable and immutable Python objects.

An important distinction is that tuple immutability applies
to the references stored within the tuple.

If a tuple contains a mutable object, such as a list,
the contents of that list may still be modified.

This distinction is important when working with shared
references, nested data structures, and copies of datasets.

In business analytics, mutable collections are useful
during data preprocessing, while immutable collections
can help preserve fixed record structures.

### 3.3. Hashability

Hashability is a property that allows an object to be
represented by a hash value that remains stable throughout
its lifetime.

Objects that compare equal must also produce equal
hash values.

Python dictionaries and sets use hash-based lookup
mechanisms to locate stored elements efficiently.

| Data Type | Hashable |
|---|---|
| Integer | Yes |
| Float | Yes |
| String | Yes |
| Tuple | Conditional |
| List | No |
| Dictionary | No |
| Set | No |

**Table 3.** Hashability of common Python data types.

A tuple is hashable only when all its elements are hashable.

Hash-based collections are particularly useful when an
application requires repeated membership testing or
efficient retrieval of information.

For example, a set of previously processed transaction IDs
can be used to detect duplicate orders during data validation.

### 3.4. Sequence Operations

Sequences are ordered collections that support operations
such as indexing, slicing, iteration, and membership testing.

Python uses zero-based indexing, meaning that the first
element of a sequence has an index of zero.

Negative indexing provides access to elements relative
to the end of a sequence.

#### 3.4.1. Indexing and Slicing

The general syntax for sequence slicing is:

`sequence[start:stop:step]`

The start position is inclusive, while the stop position
is exclusive.

Consider the following sequence:

`[100, 200, 300, 400, 500, 600]`

| Value | 100 | 200 | 300 | 400 | 500 | 600 |
|---|---|---|---|---|---|---|
| Positive index | 0 | 1 | 2 | 3 | 4 | 5 |
| Negative index | -6 | -5 | -4 | -3 | -2 | -1 |

**Table 4.** Positive and negative indexing conventions.

| Expression | Result |
|---|---|
| `sales[1:4]` | `[200, 300, 400]` |
| `sales[:3]` | `[100, 200, 300]` |
| `sales[-2:]` | `[500, 600]` |
| `sales[::2]` | `[100, 300, 500]` |
| `sales[::-1]` | `[600, 500, 400, 300, 200, 100]` |

**Table 5.** Examples of sequence slicing.

In time-series analysis, slicing can be used to extract
recent observations, select specific periods, and reverse
chronological sequences.

#### 3.4.2. Built-In Sequence Functions

Python provides several built-in functions that simplify
sequence processing.

| Function | Purpose |
|---|---|
| `enumerate()` | Associates elements with sequential indices |
| `zip()` | Combines corresponding elements from iterables |
| `sorted()` | Returns a new sorted list |
| `reversed()` | Returns a reverse iterator |
| `len()` | Returns the number of elements |
| `sum()` | Calculates the sum of numerical values |

**Table 6.** Common functions for sequence processing.

#### 3.4.3. Comprehensions

Comprehensions provide a concise syntax for creating
collections from existing iterables.

They combine iteration, transformation, and optional
filtering conditions within a single expression.

Python supports list, dictionary, and set comprehensions,
as well as nested comprehensions.

These expressions are useful for filtering transactions,
transforming numerical values, standardizing product names,
and extracting unique identifiers.

### 3.5. Functions and Namespaces

A function is a reusable block of code designed to
perform a specific operation.

Functions improve modularity, readability, maintainability,
and code reuse.

Python supports positional arguments, keyword arguments,
default parameter values, and variable-length argument lists.

Functions may also return multiple values through tuple
packing and unpacking.
Further details on function definitions, parameter passing,
and default arguments are provided in the
[Python control flow documentation](https://docs.python.org/3/tutorial/controlflow.html).

#### 3.5.1. Variable Scope

A namespace is a mapping between names and Python objects.

Python generally resolves variable names according to
the LEGB rule.

| Scope | Description |
|---|---|
| Local | Names defined inside the current function |
| Enclosing | Names defined in enclosing functions |
| Global | Names defined at the module level |
| Built-in | Names provided by Python |

**Table 7.** Python namespace resolution order.

Understanding variable scope helps prevent unintended
changes to shared data and reduces naming conflicts.

#### 3.5.2. Functions as First-Class Objects

Python treats functions as first-class objects.

A function can be assigned to a variable, stored in a
collection, passed as an argument, or returned from
another function.

This property enables the construction of reusable
data transformation pipelines.

#### 3.5.3. Lambda Expressions

A lambda expression defines an anonymous function
containing a single expression.

Lambda functions are commonly used to specify custom
sorting criteria or short transformation operations.

Named functions are generally preferable when the
required logic involves multiple processing steps.

### 3.6. Iterators and Generators

An iterable is an object capable of providing its elements
one at a time through iteration.

An iterator maintains its current iteration state and
provides successive elements through the `next()` function.

A generator is a specialized iterator that produces values
on demand.

Generator functions use the `yield` keyword to suspend
execution while preserving their internal state.

| Property | List | Generator |
|---|---|---|
| Evaluation | Immediate | Lazy |
| Result storage | Entire collection | On demand |
| Positional indexing | Supported | Not supported |
| Repeated iteration | Supported | Requires recreation after exhaustion |
| Typical application | Reusable datasets | Sequential processing |

**Table 8.** Comparison between lists and generators.

Lazy evaluation can reduce memory consumption when
processing large datasets because intermediate results
do not necessarily need to be stored simultaneously.

However, actual memory usage depends on the underlying
algorithm and any objects retained during iteration.

### 3.7. Exception Handling

An exception is an event that interrupts the normal
execution of a program.

Python provides structured exception handling mechanisms
to manage expected errors and improve program reliability.

| Keyword | Function |
|---|---|
| `try` | Executes operations that may raise exceptions |
| `except` | Handles specified exceptions |
| `else` | Executes when the try block succeeds |
| `finally` | Performs cleanup when leaving the statement |
| `raise` | Explicitly raises an exception |

**Table 9.** Exception handling mechanisms.

In practical data processing, exceptions frequently occur
when converting malformed numerical values, accessing
missing dictionary keys, or opening unavailable files.

Targeted exception handling allows invalid records to
be identified while preserving the processing of valid data.

### 3.8. File Operations and Character Encoding

File operations allow Python programs to exchange data
with external storage systems.

Python supports both text and binary file processing.

Text mode interprets data as Unicode characters using
a specified encoding, while binary mode processes raw bytes.

| Mode | Purpose |
|---|---|
| `r` | Read an existing text file |
| `w` | Create or overwrite a text file |
| `a` | Append content to a file |
| `x` | Create a new file exclusively |
| `rb` | Read binary data |
| `wb` | Write binary data |

**Table 10.** Common Python file modes.

UTF-8 is a variable-length character encoding that
supports multilingual text, including Vietnamese names
and product descriptions.

The `with` statement provides a context management
mechanism that ensures file resources are closed when
the associated block is exited.

These mechanisms are essential for building reliable
data extraction, transformation, and export workflows.

---

## 4. Technical Explanation

This section examines the mechanisms underlying Python's
built-in collections, functional programming features,
iteration protocols, and file processing operations.

Understanding these mechanisms supports informed decisions
about execution time, memory consumption, and data integrity.

The discussion follows the concepts introduced by McKinney
(2022, Chapter 3). Implementation-specific explanations
refer to CPython.

### 4.1. Internal Structure of Lists and Tuples

#### 4.1.1. Dynamic Array Representation

CPython implements lists using dynamic arrays of object
references.

Each position in the underlying array stores a reference
to a Python object. This organization allows a single
list to contain elements of different data types.

Consider the following example:

```python
sales = [120, 250, 180, 320, 400]
```

| Index | Referenced Value |
|---:|---:|
| 0 | 120 |
| 1 | 250 |
| 2 | 180 |
| 3 | 320 |
| 4 | 400 |

**Table 11.** Logical representation of a Python list.

The location of an individual reference can be determined
directly from its index.

Conceptually, the address calculation is represented by:

$$
A(i) = B + i \times S
$$

Where:

- B represents the starting address of the reference array.
- i represents the element index.
- S represents the size of each object reference.

Since locating an element does not require sequential
traversal, positional indexing has O(1) time complexity.

#### 4.1.2. Dynamic Resizing

When a new element is appended to a list, CPython checks
whether sufficient allocated capacity is available.

If additional capacity is required, the underlying array
may be resized or relocated.

CPython allocates additional capacity during growth to
reduce the frequency of future resizing operations.

Although an individual resizing operation may require
O(n) time, the amortized cost of appending an element
is O(1).

This makes lists suitable for incrementally collecting
transaction records during data processing.

#### 4.1.3. Tuple Immutability and Reference Semantics

A tuple stores a fixed sequence of object references.
Once created, its individual references cannot be reassigned.

However, a tuple may contain references to mutable objects.

```python
history = [120, 250]

customer = ("C001", history)

history.append(180)

print(customer)
```

Expected output:

```text
('C001', [120, 250, 180])
```

The tuple continues to reference the original list.
The contents of that list have changed independently
of the tuple's fixed structure.

This behavior is important when designing data models
that contain nested collections.

### 4.2. Hash Tables and Membership Testing

Dictionaries and sets rely on hash-based data structures
to support efficient membership testing.

#### 4.2.1. Sequential Search in Lists

Consider the following collection:

```python
customer_ids = ["C001", "C002", "C003", "C004"]

print("C004" in customer_ids)
```

Python compares the target with successive elements
until a match is found or the sequence is exhausted.

When the target is located at the end of the list or
does not exist, the search examines all n elements.

The worst-case time complexity is therefore:

$$
T(n) = O(n)
$$

#### 4.2.2. Hash-Based Lookup

A hash table uses the hash value of a key to determine
an initial location within its internal storage.

A simplified lookup process consists of the following steps:

1. Compute the hash value of the requested key.
2. Determine an initial candidate position.
3. Examine the stored entry.
4. Compare the requested key with the candidate key.
5. Continue probing if a collision occurs.

A hash collision occurs when different keys compete
for the same initial storage position.

CPython uses an open-addressing approach to resolve
collisions in dictionaries and sets.

Under typical conditions, membership testing has
average-case time complexity of O(1).

In unfavorable cases involving extensive collisions,
lookup performance may degrade to O(n).

#### 4.2.3. Complexity Comparison

The following table summarizes common operations,
assuming constant-time comparisons and hash calculations
where applicable.

| Operation | List | Dictionary | Set |
|---|---|---|---|
| Positional indexing | O(1) | N/A | N/A |
| Membership testing | O(n) | O(1) avg. | O(1) avg. |
| Append | O(1) amortized | N/A | N/A |
| Insert at beginning | O(n) | N/A | N/A |
| Key lookup | N/A | O(1) avg. | N/A |
| Add new key or element | N/A | O(1) avg. | O(1) avg. |
| Full iteration | O(n) | O(n) typical | O(n) typical |

**Table 12.** Time complexity of common collection operations.

These differences explain why a set is suitable for
tracking processed order identifiers, while a dictionary
is appropriate for accumulating revenue by category.

*Source: Adapted from the Python Wiki's
[Time Complexity](https://wiki.python.org/moin/TimeComplexity)
reference for CPython collections.*

### 4.3. Sequence Manipulation and Computational Complexity

#### 4.3.1. Slicing Mechanics

List slicing creates a new list containing references
to selected elements from the original sequence.

```python
sales = [100, 200, 300, 400, 500]

recent_sales = sales[-3:]

print(recent_sales)
```

Expected output:

```text
[300, 400, 500]
```

If a slice contains k elements, constructing the resulting
list requires O(k) time and O(k) additional space.

A full reverse slice such as `sales[::-1]` therefore
requires O(n) additional space.

When only sequential reverse traversal is needed,
`reversed()` can avoid creating a complete reversed copy
of a list.

#### 4.3.2. List Concatenation and Append Operations

Consider two approaches to constructing a list.

**Method A. Repeated concatenation**

```python
result = []

for i in range(1000):
    result = result + [i]
```

Each concatenation creates a new list containing references
from the previous list and the newly added element.

The total number of references copied into successive
result lists follows the arithmetic series:

$$
T(n) = 1 + 2 + 3 + \cdots + n
$$

$$
T(n) = \frac{n(n+1)}{2}
$$

Therefore, the overall time complexity is:

$$
T(n) = O(n^2)
$$

**Method B. Incremental append**

```python
result = []

for i in range(1000):
    result.append(i)
```

The append method modifies the existing list and benefits
from the dynamic allocation strategy of CPython.

The total amortized time complexity is:

$$
T(n) = O(n)
$$

| Number of elements | References copied into concatenation results | Append calls |
|---:|---:|---:|
| 100 | 5,050 | 100 |
| 1,000 | 500,500 | 1,000 |
| 10,000 | 50,005,000 | 10,000 |

**Table 13.** Theoretical comparison of list construction methods.

The table illustrates growth patterns rather than measured
execution times. Append operations may occasionally require
additional work during resizing.

The empirical benchmark in the implementation notebook
investigates these differences experimentally.

### 4.4. Functions and Variable Resolution

#### 4.4.1. Parameter Passing

Python function arguments are passed through object
reference assignment, often described as call by sharing.

When an object is supplied to a function, the corresponding
parameter becomes a local name referring to that object.

Modifying a mutable object inside a function can affect
the original object.

```python
def add_transaction(records, amount):
    records.append(amount)

sales = [100, 200]

add_transaction(sales, 300)

print(sales)
```

Expected output:

```text
[100, 200, 300]
```

The parameter `records` and the variable `sales` refer
to the same list during the function call.

Reassigning the local parameter to a different object
would leave the original binding unchanged.

#### 4.4.2. Namespace Resolution

Python generally searches for names according to the
Local, Enclosing, Global, and Built-in (LEGB) rule.

```python
discount = 0.1

def calculate_price(price):
    discount = 0.2
    return price * (1 - discount)

print(calculate_price(1000))
print(discount)
```

Expected output:

```text
800.0
0.1
```

The function uses its local discount rate of 20%.
The global discount rate remains unchanged at 10%.

Keeping variables local whenever possible reduces
unintended dependencies between functions.

#### 4.4.3. Functional Transformation Pipelines

Python functions can be stored in collections and
executed sequentially.

This capability supports modular data transformation
pipelines in which each function performs a specific
operation.

| Stage | Transformation | Example Output |
|---|---|---|
| Input | Original product name | `  LAPTOP!!!  ` |
| 1 | Remove punctuation | `  LAPTOP  ` |
| 2 | Normalize whitespace | `LAPTOP` |
| 3 | Standardize capitalization | `Laptop` |

**Table 14.** Sequential product name standardization.

Separating transformations into independent functions
allows each operation to be tested, modified, and reused.

This approach is demonstrated in Exercise 3 of the
accompanying exercises notebook.

### 4.5. Iteration and Lazy Evaluation

#### 4.5.1. Iterator Protocol

Python's iteration mechanism is based on the iterator
protocol.

The `iter()` function obtains an iterator from an iterable,
while `next()` retrieves the next available element.

```python
sales = [120, 250, 180]

iterator = iter(sales)

print(next(iterator))
print(next(iterator))
print(next(iterator))
```

Expected output:

```text
120
250
180
```

After all elements have been consumed, an additional
call to `next()` raises StopIteration unless a default
value is provided.

A Python for loop handles this termination condition
automatically.

#### 4.5.2. Generator Execution

A generator function contains a yield expression that
temporarily suspends execution and returns a value
to the caller.

The generator preserves its local variables and execution
position until the next value is requested.

```python
def generate_sales(records):
    for amount in records:
        if amount >= 300:
            yield amount

sales = [120, 350, 200, 500, 400]

print(list(generate_sales(sales)))
```

Expected output:

```text
[350, 500, 400]
```

In this example, the generator evaluates one transaction
at a time. Conversion to a list is used only to display
the complete result.

#### 4.5.3. Memory Efficiency

Consider two alternative methods of calculating the
sum of squared integers.

```python
result_a = sum([x ** 2 for x in range(10000)])

result_b = sum(x ** 2 for x in range(10000))

assert result_a == result_b
```

The first expression constructs an intermediate list
containing all calculated values.

The second expression supplies values directly to the
sum function through a generator expression.

| Method | Time Complexity | Auxiliary Space |
|---|---|---|
| List comprehension | O(n) | O(n) |
| Generator expression | O(n) | O(1) |

**Table 15.** Complexity comparison for sequential summation
under bounded-size arithmetic assumptions.

Both methods perform the same number of squaring operations.
The generator reduces intermediate storage requirements.

This advantage becomes particularly relevant when
processing large transaction files.

#### 4.5.4. Grouping Sequential Records

The `itertools.groupby()` function groups consecutive
elements that share the same grouping key.

When a complete group is required for each unique key,
the input should first be sorted or otherwise arranged
by that key.

In customer session analysis, records are sorted by
customer identifier and timestamp.

The grouping stage then processes each customer's
activity independently.

Sorting requires O(n log n) time in the worst case,
while the subsequent grouping stage requires O(n) time
for bounded-cost key comparisons.

The grouping behavior described above follows the official
[Python itertools documentation](https://docs.python.org/3/library/itertools.html#itertools.groupby).

### 4.6. Exception Handling and Data Integrity

Structured exception handling is particularly important
when processing external data sources.

A record may be syntactically readable while containing
an invalid business value.

For example, a negative transaction amount may be
successfully converted into a floating-point number
but violate the requirements of a sales dataset.

| Input | Conversion Result | Validation Decision |
|---|---|---|
| `"120"` | 120.0 | Accept |
| `"250.5"` | 250.5 | Accept |
| `"invalid"` | ValueError | Reject |
| `None` | TypeError | Reject |
| `"-100"` | -100.0 | Reject |
| `"NaN"` | Non-finite value | Reject |
| `"inf"` | Positive infinity | Reject |

**Table 16.** Numerical conversion and validation outcomes.

A reliable validation workflow separates two categories
of checks:

- Technical validation determines whether a value can
  be converted into the required data type.
- Business validation determines whether the converted
  value satisfies the requirements of the application.

The transaction processing example rejects non-positive
amounts because the dataset represents completed sales.

Applications involving refunds or returns would require
different validation rules.

The exception handling mechanisms used in this report
follow the official Python documentation on
[errors and exceptions](https://docs.python.org/3/tutorial/errors.html).
### 4.7. File Processing and UTF-8 Encoding

#### 4.7.1. Text and Binary Representation

Text files store encoded bytes that must be interpreted
using an appropriate character encoding.

Python's text mode automatically performs decoding
when reading files and encoding when writing files.

Binary mode provides direct access to the underlying bytes.

```python
text = "Việt Nam"

encoded = text.encode("utf-8")

print(len(text))
print(len(encoded))
```

Expected output:

```text
8
10
```

The character `ệ` requires three bytes in UTF-8,
while the remaining seven characters each require
one byte.

| Representation | Length |
|---|---:|
| Unicode code points | 8 |
| UTF-8 bytes | 10 |

**Table 17.** Character and byte representation of Vietnamese text.

Understanding this distinction helps prevent decoding
errors and incorrect assumptions about file positions.

*Reference: Python Software Foundation,
[Unicode HOWTO](https://docs.python.org/3/howto/unicode.html).*

#### 4.7.2. Context Managers and Resource Management

The `with` statement establishes a context in which
file resources are managed automatically.

```python
from pathlib import Path

demo_file = Path("encoding-demo.txt")

with open(demo_file, "w", encoding="utf-8") as file:
    file.write("Việt Nam")

with open(demo_file, "r", encoding="utf-8") as file:
    content = file.read()

print(content)
```

The file is closed automatically when each context
is exited, including when an exception interrupts
the associated operation.

This reduces the risk of resource leaks and makes
file processing code easier to maintain.

#### 4.7.3. Sequential File Processing

Reading an entire file into memory requires storage
proportional to the file size.

Processing individual lines allows a program to reduce
its input buffering requirements.

However, the memory complexity of the complete workflow
also depends on whether processed records, aggregation
results, and unique identifiers are retained.

The ETL implementation uses sequential reading together
with a set for duplicate detection and separate collections
for accepted and rejected records.

Consequently, the complete workflow still requires
memory proportional to the number of stored records.

---

## 5. Code Implementation and Walkthroughs

This section presents selected implementations from the
accompanying Jupyter notebooks and explains how theoretical
concepts are applied to practical data processing tasks.

All examples were developed using Python in Google Colab.
The implementation relies on built-in data structures and
modules from the Python standard library.

### 5.1. Development Environment

| Component | Specification |
|---|---|
| Programming language | Python 3 |
| Development platform | Google Colab |
| Notebook format | Jupyter Notebook (.ipynb) |
| Standard library modules | re, math, csv, itertools, pathlib, collections, timeit |
| Character encoding | UTF-8 |
| Dataset type | Synthetic e-commerce data |

**Table 18.** Development environment and implementation tools.

The accompanying notebooks generate their required datasets
locally and can be executed independently.

### 5.2. Customer Record Processing

#### Objective

Extract customer information and reverse transaction histories
using tuple unpacking, dictionaries, and sequence slicing.

#### Implementation

```python
q3_records = [
    ("C001", "Gold", 120, 250, 180),
    ("C002", "Silver", 100, 150),
    ("C003", "Gold", 300, 400)
]

reversed_history = {}

for customer_id, tier, *purchases in q3_records:
    reversed_history[customer_id] = purchases[::-1]

print(reversed_history)
```

#### Expected Output

```text
{'C001': [180, 250, 120], 'C002': [150, 100], 'C003': [400, 300]}
```

#### Code Walkthrough

The first two elements of each tuple contain the customer
identifier and membership tier.

The starred expression collects the remaining elements
into a list, allowing records with different numbers of
transactions to be processed uniformly.

Negative-step slicing reverses each purchase history,
while the dictionary associates the resulting list with
its corresponding customer ID.

#### Practical Significance

Reversing transaction histories allows analysts to inspect
recent purchases first when the original records are stored
in chronological order.

This technique can support customer profiling, purchase
history visualization, and behavioral analysis.

### 5.3. Dictionary-Based Revenue Aggregation

#### Objective

Calculate total revenue for each product category using
dictionary-based accumulation.

#### Implementation

```python
transactions = [
    ("Laptop", 20),
    ("Phone", 10),
    ("Laptop", 25),
    ("Mouse", 2),
    ("Phone", 15),
    ("Keyboard", 3),
    ("Mouse", 1)
]

category_revenue = {}

for category, amount in transactions:
    category_revenue[category] = (
        category_revenue.get(category, 0) + amount
    )

print(category_revenue)
```

#### Output

| Category | Revenue (million VND) |
|---|---:|
| Laptop | 45 |
| Phone | 25 |
| Mouse | 3 |
| Keyboard | 3 |
| Total | 76 |

**Table 19.** Revenue aggregation by product category.

#### Code Walkthrough

The dictionary initially contains no entries.

For each transaction, the `get()` method retrieves the
current accumulated revenue. If the category has not
previously appeared, the method returns zero.

The transaction amount is then added to the existing value.

This process prevents repeated category names from
overwriting earlier transaction amounts.

#### Complexity Analysis

Assuming average constant-time dictionary operations,
processing n transactions requires O(n) expected time.

The additional storage requirement is O(k), where k
represents the number of distinct product categories.

### 5.4. Functional Data Cleaning Pipeline

#### Objective

Standardize inconsistent product names through reusable
transformation functions.

#### Implementation

```python
import re

def remove_symbols(text):
    return re.sub(r"[^\w\s]", "", text)

def normalize_spaces(text):
    return " ".join(text.split())

def standardize_case(text):
    return text.title()

def clean_product(text, operations):
    for operation in operations:
        text = operation(text)

    return text

operations = [
    remove_symbols,
    normalize_spaces,
    standardize_case
]

product = clean_product("  LAPTOP!!! ", operations)

print(product)
```

#### Output

```text
Laptop
```

#### Code Walkthrough

Each function performs one transformation.

The cleaning function receives a sequence of operations
and applies them in the specified order.

The modular design allows additional transformations
to be introduced without modifying the existing loop.

The complete implementation in Exercise 3 processes
twelve raw product records and produces seven unique
standardized product names.

### 5.5. Generator-Based Transaction Processing

#### Objective

Process transaction values sequentially while rejecting
invalid numerical records.

#### Implementation

```python
import math

def valid_transactions(records):
    for record in records:
        try:
            amount = float(record)
        except (ValueError, TypeError):
            continue

        if math.isfinite(amount) and amount > 0:
            yield amount

records = ["120", "invalid", "250", None, "400"]

total = sum(valid_transactions(records))

print(total)
```

#### Output

```text
770.0
```

#### Code Walkthrough

The generator attempts to convert each input record into
a floating-point number.

Malformed values and unsupported input types are skipped
through targeted exception handling.

The remaining numerical values are checked for positive
and finite values before being yielded.

The `sum()` function consumes the generator directly,
avoiding the creation of an intermediate result list.

The full solution in Exercise 4 additionally tracks
accepted and rejected transactions and handles empty inputs.

### 5.6. Empirical Performance Benchmarks

Two performance experiments were conducted using Python's
`timeit` module to investigate the relationship between
algorithmic complexity and measured execution time.

The experiments compare:

1. List and set membership testing.
2. Repeated list concatenation and incremental append operations.

The following measurements were obtained from the saved
execution outputs of the implementation notebook.

#### 5.6.1. Benchmark Methodology

| Parameter | Configuration |
|---|---|
| Execution environment | Google Colab |
| Measurement module | timeit |
| Repeated measurements | 3 |
| Reported statistic | Minimum execution time |
| Measurement unit | Milliseconds |
| Membership tests per measurement | 1,000 |
| List construction runs per measurement | 1 |

**Table 20.** Benchmark configuration.

The benchmark methodology follows the recommendations
provided in the official
[timeit documentation](https://docs.python.org/3/library/timeit.html).

The minimum execution time was selected to reduce the
influence of temporary system activity.

The membership benchmark excludes the initial construction
cost of the list and set.

#### 5.6.2. List vs. Set Membership Testing

The first experiment evaluates the time required to search
for an absent customer identifier.

Three dataset sizes were tested: 1,000, 10,000, and
100,000 elements.

The target value was absent from both collections,
requiring the list to perform a complete sequential search.

| Dataset Size | List (ms) | Set (ms) | Speedup |
|---:|---:|---:|---:|
| 1,000 | 7.7546 | 0.0662 | 117.07x |
| 10,000 | 69.8007 | 0.0452 | 1,544.91x |
| 100,000 | 681.7230 | 0.0444 | 15,361.04x |

**Table 21.** Experimental results of membership testing.

![Membership Testing Performance](assets/fig1-membership-testing.png)

*Figure 1. Execution time comparison between list and set
membership testing using logarithmic scales.
Source: Experimental results from implementation.ipynb.*

The speedup ratio is calculated as follows:

$$
S = \frac{T_{List}}{T_{Set}}
$$

When the dataset size increases from 10,000 to 100,000
elements, list lookup time increases by approximately
9.77 times.

Set lookup time remains relatively stable across the
tested dataset sizes.

These observations are consistent with the theoretical
difference between linear-time sequential search and
average constant-time hash-based lookup.

The measured speedup is specific to this experiment
and should not be interpreted as a universal performance
ratio.

#### 5.6.3. List Concatenation vs. Append

The second experiment compares two methods of constructing
a list containing consecutive integers.

Both implementations were verified to generate identical
results before execution times were measured.

| Dataset Size | Concatenation (ms) | Append (ms) | Speedup |
|---:|---:|---:|---:|
| 1,000 | 0.8222 | 0.0257 | 31.99x |
| 5,000 | 19.8559 | 0.1247 | 159.27x |
| 10,000 | 80.5645 | 0.2442 | 329.89x |

**Table 22.** Experimental results of list construction.

![List Construction Performance](assets/fig2-list-construction.png)

*Figure 2. Comparison of repeated list concatenation and
incremental append operations. The panels use independent
vertical scales to illustrate their growth patterns.
Source: Experimental results from implementation.ipynb.*

Increasing the dataset size from 5,000 to 10,000 elements
causes repeated concatenation time to increase by
approximately 4.06 times.

The execution time of the append method increases by
approximately 1.96 times.

These results are consistent with the expected quadratic
growth of repeated concatenation and the linear amortized
growth of incremental append operations.

#### 5.6.4. Benchmark Interpretation and Limitations

The experiments demonstrate that implementation choices
can significantly influence computational performance.

For repeated membership testing, sets provide substantial
performance benefits when additional memory is available.

For incremental list construction, the append method
avoids unnecessary repeated copying.

However, several experimental limitations must be considered:

- Google Colab operates in a shared computing environment.
- Execution times may vary between runtime sessions.
- Collection construction costs were excluded from the
  membership benchmark.
- Only absent-element membership testing was evaluated.
- Memory consumption was not measured directly.
- Three repeated measurements provide limited information
  about execution-time variability.

Consequently, the results should be interpreted alongside
theoretical complexity analysis and application-specific
requirements.

---

## 6. Practical Applications

The concepts introduced in Chapter 3 can be applied to
business analytics tasks involving customer behavior,
revenue distribution, transaction processing, and data quality.

This section presents four practical applications using
the synthetic datasets developed in the accompanying
notebooks.

Each case study uses an independent dataset unless
explicitly stated otherwise.

### 6.1. Customer Retention Analysis

#### Business Problem

An e-commerce company wants to determine how many
customers remain active between two consecutive quarters.

Monitoring customer retention provides additional insight
into customer loyalty and purchasing behavior.

#### Analytical Approach

Customer identifiers are converted into sets to remove
duplicate observations.

The intersection of the two sets identifies returning
customers, while set differences identify customers
observed in only one quarter.

The customer retention rate is calculated as:

$$
R = \frac{|Q_3 \cap Q_4|}{|Q_3|} \times 100\%
$$

#### Results

| Customer Metric | Result |
|---|---:|
| Unique Q3 customers | 5 |
| Unique Q4 customers | 5 |
| Retained customers | 3 |
| Inactive customers | 2 |
| Newly observed customers | 2 |
| Retention rate | 60% |

**Table 23.** Customer retention results from Exercise 1.

#### Business Interpretation

Although both quarters contain five unique customers,
only three customers remain active across both periods.

The retention rate is therefore 60%.

Two previous customers become inactive, while two
additional customers appear in the second quarter.

The unchanged customer count conceals changes in the
composition of the customer base.

A business monitoring only the total number of active
customers could overlook this change.

Further investigation would be required to determine
whether inactive customers have permanently stopped
purchasing or simply delayed their next transaction.

### 6.2. Product Category Revenue Analysis

#### Business Problem

An online retailer wants to understand how individual
product categories contribute to total revenue.

#### Analytical Approach

Transactions are grouped by product category using
dictionary-based aggregation.

The percentage contribution of each category is
calculated using the following formula:

$$
P_i = \frac{R_i}{R_{total}} \times 100\%
$$

Where:

- P represents the percentage contribution.
- R represents category revenue.
- Total revenue includes all product categories.

#### Results

| Product Category | Revenue (VND) | Contribution |
|---|---:|---:|
| Laptop | 45,000,000 | 55.08% |
| Phone | 25,000,000 | 30.60% |
| Mouse | 1,200,000 | 1.47% |
| Keyboard | 3,000,000 | 3.67% |
| Monitor | 7,500,000 | 9.18% |
| Total | 81,700,000 | 100.00% |

**Table 24.** Revenue distribution from Exercise 2.

![Revenue Distribution](assets/fig3-revenue-distribution.png)

*Figure 3. Revenue distribution across five product categories.
Source: Exercise 2, exercises.ipynb.*

#### Business Interpretation

The Laptop category contributes the largest proportion
of total revenue, accounting for approximately 55.08%.

Laptop and Phone together generate 85.68% of total revenue.

The observed revenue distribution indicates a concentration
of sales value in two product categories.

Potential areas for further investigation include:

- Inventory availability for high-revenue products.
- Profit margins across product categories.
- Opportunities for accessory cross-selling.
- Revenue exposure to changes in customer demand.

Revenue alone cannot determine product profitability.
Additional information about purchasing costs, operating
expenses, and sales volumes would be required.

### 6.3. Customer Session and Conversion Analysis

#### Business Problem

An e-commerce platform wants to evaluate how browsing
activity translates into completed purchases.

#### Analytical Approach

Customer events are sorted by identifier and timestamp.

A new session is created whenever the gap between two
consecutive events exceeds 30 minutes.

A session is classified as converted when it contains
at least one purchase event.

The session conversion rate is calculated as:

$$
C = \frac{N_{converted}}{N_{total}} \times 100\%
$$

#### Results

| Customer | Start Time | Duration (min) | Purchases |
|---|---:|---:|---:|
| C001 | 10 | 30 | 1 |
| C001 | 75 | 15 | 2 |
| C002 | 60 | 30 | 1 |
| C002 | 121 | 0 | 0 |

**Table 25.** Customer session identification results.

| Performance Indicator | Value |
|---|---:|
| Total events | 8 |
| Unique customers | 2 |
| Total sessions | 4 |
| Converted sessions | 3 |
| Purchase events | 4 |
| Session conversion rate | 75% |

**Table 26.** Customer activity metrics from Exercise 5.

#### Business Interpretation

Three out of four sessions contain at least one purchase,
resulting in a session conversion rate of 75%.

The second session of customer C001 contains two purchases.
However, it contributes only one converted session.

This distinction prevents multiple purchases within
a single session from artificially increasing the
session conversion rate.

The session timeout threshold also affects the analytical
results. A different threshold may produce a different
number of sessions and a different conversion rate.

### 6.4. End-to-End Transaction ETL Pipeline

#### 6.4.1. Business Problem

Raw transaction data frequently contains inconsistencies
that reduce the reliability of business reports.

An automated ETL pipeline was developed to demonstrate
how Python's standard library can be used to transform
raw order records into a structured and validated dataset.

The pipeline processes fifteen synthetic transaction
records containing both valid and intentionally
incorrect data.
![ETL Pipeline](assets/fig4-etl-pipeline.png)

*Figure 4. E-commerce ETL workflow showing extraction,
validation, duplicate removal, data export, and revenue analysis.
Source: Section 10, implementation.ipynb.*
#### 6.4.2. Extract Stage

The source file is stored in UTF-8 format and contains
four pipe-separated fields.

| Field | Description |
|---|---|
| Order ID | Unique transaction identifier |
| Customer | Customer name |
| Category | Product category |
| Amount | Transaction value in thousands of VND |

**Table 27.** Structure of the raw transaction dataset.

The extraction function uses a generator to read the
input file sequentially.

This approach avoids loading the entire source file
into an intermediate list during extraction.

#### 6.4.3. Transform Stage

The transformation process applies the following rules:

1. Verify that each record contains exactly four fields.
2. Remove unnecessary leading and trailing whitespace.
3. Standardize order identifiers and product categories.
4. Reject missing customer or product information.
5. Convert transaction amounts into numerical values.
6. Reject non-positive and non-finite amounts.
7. Remove duplicate order identifiers.
8. Preserve rejected records and their rejection reasons.

A set is used to track accepted order identifiers.

Only the first valid occurrence of each order identifier
is retained.

#### 6.4.4. Data Quality Assessment

| Record Classification | Number of Records |
|---|---:|
| Valid transactions | 10 |
| Duplicate order ID | 1 |
| Invalid transaction amount | 2 |
| Missing information | 1 |
| Invalid record format | 1 |
| Total | 15 |

**Table 28.** Transaction validation results.

The acceptance rate is calculated as:

$$
\frac{10}{15} \times 100\% = 66.67\%
$$

The rejection rate is calculated as:

$$
\frac{5}{15} \times 100\% = 33.33\%
$$

Retaining rejected records provides an opportunity
to investigate data quality issues and correct the
underlying data collection process.

#### 6.4.5. Load Stage

Validated transactions and rejected records are exported
into separate CSV files.

| Output File | Purpose |
|---|---|
| `clean-orders.csv` | Validated transaction records |
| `rejected-orders.csv` | Rejected records and rejection reasons |

**Table 29.** ETL output files.

CSV file operations are implemented using Python's standard
[csv module](https://docs.python.org/3/library/csv.html).

The clean dataset is reopened after export to verify
that the expected number of records has been written.

#### 6.4.6. Revenue Analysis after Validation

| Product Category | Revenue (VND) |
|---|---:|
| Laptop | 45,000,000 |
| Phone | 22,000,000 |
| Monitor | 7,500,000 |
| Keyboard | 2,700,000 |
| Mouse | 1,200,000 |
| Total | 78,400,000 |

**Table 30.** Revenue distribution after ETL processing.

The principal business indicators are summarized below.

| Key Performance Indicator | Result |
|---|---:|
| Raw transaction records | 15 |
| Accepted transactions | 10 |
| Rejected transactions | 5 |
| Acceptance rate | 66.67% |
| Total revenue | 78,400,000 VND |
| Average order value | 7,840,000 VND |
| Highest-revenue category | Laptop |
| Laptop revenue contribution | 57.40% |

**Table 31.** Business performance indicators after validation.

#### 6.4.7. High-Value Customer Transactions

Exercise 6 extends the ETL case study by selecting
transactions worth at least 10 million VND.

| Order ID | Category | Revenue (VND) |
|---|---|---:|
| DH001 | Laptop | 20,000,000 |
| DH002 | Phone | 10,000,000 |
| DH009 | Laptop | 25,000,000 |
| DH010 | Phone | 12,000,000 |
| Total | | 67,000,000 |

**Table 32.** Qualified high-value orders.

The four selected orders represent 40% of all accepted
transactions and generate approximately 85.46% of
total validated revenue.

This result illustrates how a relatively small number
of high-value orders can account for a substantial
proportion of revenue within a dataset.

#### 6.4.8. Limitations

The implementation demonstrates a simplified analytical
workflow using synthetic data.

Several limitations should be considered before applying
the pipeline to a production environment:

- The dataset is intentionally small.
- Duplicate detection relies exclusively on order IDs.
- Conflicting duplicate records require additional review.
- Negative values are rejected without separate refund handling.
- Floating-point arithmetic may introduce precision issues.
- Accepted and rejected records are retained in memory.
- The results cannot be generalized to actual market conditions.

Future improvements could include database integration,
incremental output processing, decimal-based financial
calculations, and more comprehensive validation rules.

---

## 7. Common Errors and Best Practices

Python's flexible syntax makes data processing relatively
accessible. However, inappropriate use of data structures,
functions, and file operations can introduce logical errors,
performance problems, and data integrity issues.

This section identifies common programming mistakes and
provides recommended solutions.

### 7.1. Attempting to Modify Immutable Objects

Tuples do not support direct element reassignment.

**Demonstration of the error**

```python
customer = ("C001", 500000)

try:
    customer[1] = 750000
except TypeError as error:
    print("Error:", error)
```

**Expected output**

```text
Error: 'tuple' object does not support item assignment
```

The operation raises a TypeError because tuple elements
cannot be reassigned.

The exception is handled explicitly so that the program
can continue executing subsequent instructions.

**Recommended implementation**

```python
customer = ("C001", 500000)

customer = (customer[0], 750000)

print(customer)
```

**Expected output**

```text
('C001', 750000)
```

Creating a new tuple allows the updated customer record
to be represented without modifying the original tuple.

When frequent modifications are required, a list or
dictionary may be more appropriate.

### 7.2. Unintended Modification of Shared References

Assigning a list to another variable creates an additional
reference to the same object.

**Incorrect implementation**

```python
original = [100, 200, 300]

copied = original

copied.append(400)

print(original)
```

Output:

```text
[100, 200, 300, 400]
```

The original list changes because both variables reference
the same object.

**Recommended implementation**

```python
original = [100, 200, 300]

copied = original.copy()

copied.append(400)

print(original)
```

Output:

```text
[100, 200, 300]
```

The `copy()` method creates a shallow copy.
Nested mutable objects may still be shared between
the original collection and its copy.

### 7.3. Accessing Missing Dictionary Keys

Attempting to retrieve a nonexistent dictionary key
raises a KeyError.

**Demonstration of the error**

```python
customer = {"name": "Tuan"}

try:
    print(customer["email"])
except KeyError as error:
    print("Missing key:", error)
```

**Expected output**

```text
Missing key: 'email'
```

The dictionary does not contain an email field.
The exception handler identifies the missing key
and allows the program to continue.

**Recommended implementation**

```python
customer = {"name": "Tuan"}

email = customer.get("email", "Not available")

print(email)
```

**Expected output**

```text
Not available
```

The `get()` method provides a default value when the
requested key does not exist.

This approach is useful when processing incomplete
customer records.

However, missing financial values should not automatically
be replaced with zero because this may distort analytical
results.

### 7.4. Mutable Default Arguments

Python evaluates default parameter values when a function
is defined.

Using a mutable object as a default argument can therefore
cause information to persist across function calls.

**Incorrect implementation**

```python
def add_order(order, records=[]):
    records.append(order)
    return records
```

**Recommended implementation**

```python
def add_order(order, records=None):
    if records is None:
        records = []

    records.append(order)

    return records
```

Using None ensures that a new list is created whenever
the caller does not supply an existing collection.

### 7.5. Inefficient List Construction

Repeated list concatenation introduces unnecessary
memory allocation and copying.

The performance benchmark presented in Section 5.6
demonstrates that constructing 10,000 elements through
repeated concatenation required approximately 329.89
times as much execution time as incremental append
operations in the recorded experiment.

The `append()` method is generally preferable when
constructing lists incrementally.

### 7.6. Incorrect Use of Generators

A generator becomes exhausted after all its values
have been consumed.

```python
numbers = (x for x in range(5))

print(list(numbers))
print(list(numbers))
```

Output:

```text
[0, 1, 2, 3, 4]
[]
```

When repeated processing is required, the generator
should be recreated or its results should be stored
in a reusable collection when memory permits.

### 7.7. Incorrect Grouping with Itertools

The `groupby()` function operates on consecutive elements
sharing the same grouping key.

Unsorted input may produce multiple independent groups
for the same category.

When all records belonging to a category must be processed
together, the dataset should first be arranged according
to the grouping key.

For large datasets, dictionary-based aggregation may
avoid the additional sorting stage.

### 7.8. Excessively Broad Exception Handling

Catching every exception can conceal programming errors
and make debugging difficult.

**Incorrect implementation**

```python
try:
    amount = float("invalid")
except:
    pass
```

**Recommended implementation**

```python
try:
    amount = float("invalid")
except (ValueError, TypeError) as error:
    print("Invalid transaction:", error)
```

Specific exception handling improves transparency
and allows unexpected programming errors to propagate
for investigation.

### 7.9. Incorrect File Handling

File processing introduces several common risks,
including accidental overwriting, encoding errors,
and incomplete resource management.

The following practices improve reliability:

- Use context managers when opening files.
- Specify UTF-8 encoding explicitly for text operations.
- Confirm the intended file mode before writing.
- Use relative paths when distributing notebooks.
- Validate exported records after writing.
- Preserve rejected records for auditing purposes.

### 7.10. Summary of Recommended Practices

| Common Problem | Recommended Practice |
|---|---|
| Tuple reassignment | Create a new tuple |
| Shared list references | Use appropriate copying methods |
| Missing dictionary keys | Use get() or explicit validation |
| Mutable default arguments | Initialize with None |
| Repeated list concatenation | Use append() |
| Generator exhaustion | Recreate the generator |
| Incorrect grouping | Arrange records by grouping key |
| Broad exception handling | Catch specific exceptions |
| Encoding errors | Specify UTF-8 explicitly |
| Duplicate transactions | Track validated identifiers using a set |

**Table 33.** Summary of common programming errors and
recommended practices.

---

## 8. Chapter Summary

Chapter 3 establishes the fundamental programming concepts
required for practical data analysis using Python.

The study of built-in collections demonstrates how data
organization influences computational efficiency,
maintainability, and analytical accuracy.

Tuples provide fixed record structures, while lists support
dynamic modifications and sequential processing.

Dictionaries enable efficient key-based retrieval and
transaction aggregation. Sets support duplicate detection,
membership testing, and customer segmentation.

Functions introduce modularity and allow repeated operations
to be implemented as reusable components.

The use of generators and iterators demonstrates how
sequential processing can reduce intermediate memory
requirements.

Exception handling and file operations provide the
mechanisms required to process external datasets reliably.

The empirical benchmarks demonstrate that the selection
of data structures and algorithms can produce substantial
performance differences.

The practical applications further illustrate how these
programming concepts support business analytics tasks,
including customer retention analysis, revenue aggregation,
session identification, and transaction validation.

### 8.1. Key Learning Outcomes

| Concept | Practical Application |
|---|---|
| Tuple unpacking | Customer record extraction |
| List slicing | Transaction history analysis |
| Dictionary aggregation | Revenue calculation |
| Set operations | Customer retention analysis |
| Comprehensions | Data filtering and transformation |
| Functions | Reusable processing workflows |
| Lambda expressions | Custom sorting |
| Generators | Sequential transaction processing |
| Exception handling | Invalid record detection |
| File operations | Data extraction and export |

**Table 34.** Relationship between Python concepts and
business analytics applications.

### 8.2. Connection to Further Study

The concepts developed in this chapter provide a foundation
for subsequent study of numerical computing and
tabular data analysis.

Understanding Python's native collections supports
the transition to more specialized tools such as
NumPy arrays and pandas DataFrames.

Knowledge of indexing, filtering, aggregation, and
data validation will remain relevant when working
with these libraries.

---

## 9. Exercises and Further Learning

Six practical exercises were developed to reinforce
the concepts introduced throughout this chapter.

The exercises are organized into three difficulty levels
and are provided in the accompanying notebook.

[Open the exercises notebook](./exercises.ipynb)

### 9.1. Basic Exercises

#### Exercise 1. Customer Retention Analysis

The objective is to extract customer transaction histories
and compare customer populations across two quarters.

The exercise combines extended tuple unpacking,
sequence slicing, and mathematical set operations.

**Verified result:** Three out of five customers returned,
producing a retention rate of 60%.

#### Exercise 2. Revenue Analysis by Product Category

The objective is to aggregate transaction values,
identify high-performing categories, and calculate
percentage contributions.

The exercise applies dictionary-based accumulation,
comprehensions, and descriptive statistics.

**Verified result:** Total revenue reaches 81.7 million VND,
with Laptop contributing approximately 55.08%.

### 9.2. Intermediate Exercises

#### Exercise 3. Product Data Cleaning

The objective is to standardize inconsistent product names
through a reusable functional transformation pipeline.

The exercise combines regular expressions, string methods,
first-class functions, sets, and lambda expressions.

**Verified result:** Twelve raw product records are
transformed into seven unique standardized product names.

#### Exercise 4. Transaction Stream Validation

The objective is to process transaction amounts sequentially
while rejecting malformed and invalid numerical values.

The exercise applies generators, targeted exception handling,
and numerical validation.

**Verified result:** Seven valid transactions are accepted,
eight records are rejected, and the average valid
transaction value is 296.57 in the input units.

### 9.3. Advanced Exercises

#### Exercise 5. Customer Session Analysis

The objective is to transform individual customer events
into browsing sessions and evaluate purchasing behavior.

The exercise applies sorting, lambda expressions,
state management, and itertools.groupby().

**Verified result:** Four sessions are identified,
three of which contain purchases, producing a session
conversion rate of 75%.

#### Exercise 6. High-Value Order Processing

The objective is to develop a complete file processing
workflow that validates, filters, and exports high-value
transactions.

The exercise integrates UTF-8 file operations, generators,
sets, exception handling, and CSV processing.

**Verified result:** Four qualified orders are exported,
with combined revenue of 67 million VND.

### 9.4. Exercise Verification Summary

| Exercise | Difficulty | Primary Result |
|---|---|---|
| 1 | Basic | 60% retention |
| 2 | Basic | 81.7 million VND |
| 3 | Intermediate | 7 unique products |
| 4 | Intermediate | 7 valid transactions |
| 5 | Advanced | 75% conversion |
| 6 | Advanced | 67 million VND |

**Table 35.** Summary of practical exercise results.

The exercises notebook contains 34 assertion statements
that verify expected outputs, intermediate results,
and selected edge cases.

All six solutions were executed successfully during
verification.

### 9.5. Further Learning Opportunities

The following topics could extend the current implementation:

- Compare Python dictionaries with pandas groupby operations.
- Investigate the effect of different session timeout thresholds.
- Measure peak memory consumption using tracemalloc.
- Implement exact financial calculations using Decimal.
- Introduce automated unit testing.
- Integrate transaction processing with SQL databases.
- Develop interactive visualizations for business metrics.

---

## 10. References

McKinney, W. (2022). *Python for data analysis: Data wrangling
with pandas, NumPy, and Jupyter* (3rd ed.). O'Reilly Media.

https://wesmckinney.com/book/python-builtin

Python Software Foundation. (n.d.). *Data structures*.
Python documentation.

https://docs.python.org/3/tutorial/datastructures.html

Python Software Foundation. (n.d.). *More control flow tools*.
Python documentation.

https://docs.python.org/3/tutorial/controlflow.html

Python Software Foundation. (n.d.). *Errors and exceptions*.
Python documentation.

https://docs.python.org/3/tutorial/errors.html

Python Software Foundation. (n.d.). *Input and output*.
Python documentation.

https://docs.python.org/3/tutorial/inputoutput.html

Python Software Foundation. (n.d.). *itertools — Functions
creating iterators for efficient looping*.
Python documentation.

https://docs.python.org/3/library/itertools.html

Python Software Foundation. (n.d.). *timeit — Measure execution
time of small code snippets*.
Python documentation.

https://docs.python.org/3/library/timeit.html

Python Software Foundation. (n.d.). *csv — CSV file reading
and writing*.
Python documentation.

https://docs.python.org/3/library/csv.html

Python Software Foundation. (n.d.). *Unicode HOWTO*.
Python documentation.

https://docs.python.org/3/howto/unicode.html

Python Wiki. (n.d.). *Time complexity*.

https://wiki.python.org/moin/TimeComplexity

HBAC Core Team. (2026). *Chapter 03: Built-In Data Structures,
Functions, and Files — Sample reference deliverable*.
HBAC Generation 6 Training Repository.

https://github.com/HBAC-GEN-6-R-D/Training/tree/main/Chapters/Chapter-03

---

## 11. Appendices

### Appendix A. Repository Structure

The project contains the following deliverables.

| File or Directory | Description |
|---|---|
| README.md | Chapter overview and execution instructions |
| report.md | Editable technical learning report |
| report.pdf | Formatted PDF report |
| implementation.ipynb | Technical demonstrations and benchmarks |
| exercises.ipynb | Six exercises with verified solutions |
| assets/ | Supporting figures and generated datasets |

**Table 36.** Project deliverables.

### Appendix B. Reproducibility Instructions

#### B.1. Software Requirements

- Python 3.10 or later.
- Google Colab, Jupyter Notebook, or JupyterLab.
- Python standard library.
- Matplotlib for regenerating the report figures.

The implementation and exercises notebooks do not require
third-party analytical libraries.

#### B.2. Execution Procedure

1. Open the project directory.
2. Open `implementation.ipynb`.
3. Restart the Python runtime.
4. Execute all cells sequentially.
5. Verify the benchmark results and ETL output files.
6. Open `exercises.ipynb` in a separate runtime.
7. Execute all starter cells before running the solutions.
8. Confirm that all assertion tests pass.

Execution times may vary depending on hardware,
interpreter version, and runtime conditions.

#### B.3. Generated Data Files

| File | Purpose |
|---|---|
| sample-sales.txt | File reading and writing demonstration |
| unicode-demo.txt | UTF-8 encoding demonstration |
| sample-orders-raw.txt | Raw e-commerce transaction dataset |
| clean-orders.csv | Validated transaction records |
| rejected-orders.csv | Invalid records and rejection reasons |
| practice/orders.txt | Exercise 6 input dataset |
| practice/high-value-orders.csv | Qualified transaction records |

**Table 37.** Files generated under the assets directory.

### Appendix C. Benchmark Results

The following table summarizes the largest dataset
evaluated in each performance experiment.

| Benchmark | Baseline (ms) | Alternative (ms) | Speedup |
|---|---:|---:|---:|
| Membership testing, n = 100,000 | 681.7230 | 0.0444 | 15,361.04x |
| List construction, n = 10,000 | 80.5645 | 0.2442 | 329.89x |

**Table 38.** Performance benchmark summary.

The membership benchmark compares list and set lookup.

The list construction benchmark compares repeated
concatenation with incremental append operations.

Speedup ratios are calculated using the original
measurements before rounding the displayed execution times.

### Appendix D. Data Validation Rules

The transaction processing workflow applies the following
validation rules.

| Validation Rule | Expected Behavior |
|---|---|
| Missing required fields | Reject record |
| Incorrect field count | Reject record |
| Invalid numerical conversion | Reject record |
| Negative transaction amount | Reject record |
| Zero transaction amount | Reject record |
| Non-finite numerical value | Reject record |
| Duplicate valid order ID | Retain first valid occurrence |
| Valid transaction | Accept record |
| High-value threshold | Amount greater than or equal to 10 million VND |

**Table 39.** Transaction validation rules.

### Appendix E. Dataset and Implementation Notes

All customer names, order identifiers, transaction values,
and event records used in this report are synthetic examples
created for educational purposes.

The datasets are designed to demonstrate specific programming
concepts and include intentionally malformed records to
evaluate validation and exception handling.

The analytical findings are limited to these datasets and
should not be interpreted as actual commercial statistics.

The accompanying notebooks contain executable implementations
that allow readers to reproduce the reported calculations.

---

*End of Technical Learning Report*

*HBAC Generation 6 – Research and Development*