# Chapter 03 – Built-In Data Structures, Functions, and Files

**HBAC Generation 6 – Research & Development**

## 1. Project Information

| Information | Details |
|---|---|
| Author | Le Van Tuan Anh |
| Organization | HUST Business Analytics Club |
| Reference Book | Python for Data Analysis |
| Book Author | Wes McKinney |
| Edition | Third Edition, 2022 |
| Chapter | Chapter 03 |
| Scope | Sections 3.1–3.3 |
| Programming Language | Python 3 |
| Environment | Google Colab |
| Application Domain | E-commerce Data Analysis |
| GitHub Issue | [Issue #1](https://github.com/HBAC-GEN-6-R-D/Training/issues/1) |

---

## 2. Chapter Overview

This project explores Python's built-in data structures,
functions, and file processing mechanisms through practical
business analytics applications.

The project combines theoretical explanations, executable
Python examples, performance benchmarks, and six practical
exercises.

Synthetic e-commerce datasets are used to demonstrate
customer behavior analysis, revenue aggregation,
transaction validation, and automated data processing.

---

## 3. Learning Objectives

- Understand mutable and immutable data structures.
- Apply indexing, slicing, and tuple unpacking.
- Perform dictionary aggregation and set operations.
- Implement list, dictionary, and set comprehensions.
- Develop reusable functions and transformation pipelines.
- Apply lambda expressions and custom sorting.
- Process sequential data using generators and iterators.
- Handle invalid data through targeted exception handling.
- Perform UTF-8 file operations and CSV processing.
- Evaluate algorithmic performance through benchmarking.
- Build a reproducible ETL pipeline.

---

## 4. Project Deliverables

| File | Description |
|---|---|
| [report.md](./report.md) | Editable technical learning report |
| [report.pdf](./report.pdf) | Formatted PDF report |
| [implementation.ipynb](./implementation.ipynb) | Python implementations and performance benchmarks |
| [exercises.ipynb](./exercises.ipynb) | Six practical exercises with verified solutions |
| [assets](./assets/) | Supporting figures and analytical visualizations |

---

## 5. Implementation Notebook

The implementation notebook contains ten main sections.

| Section | Topic |
|---|---|
| 1 | Tuples, indexing and unpacking |
| 2 | Lists, mutation, sorting and slicing |
| 3 | Dictionaries, sets and hashability |
| 4 | Built-in sequence functions and comprehensions |
| 5 | Functions, namespaces and lambda expressions |
| 6 | Generators, lazy evaluation and itertools |
| 7 | Exception handling and data validation |
| 8 | File handling and UTF-8 encoding |
| 9 | Empirical performance benchmarks |
| 10 | End-to-end e-commerce ETL pipeline |

---

## 6. Practice Exercises

| Exercise | Difficulty | Main Topic |
|---|---|---|
| 1 | Basic | Customer retention analysis |
| 2 | Basic | Revenue aggregation |
| 3 | Intermediate | Product data cleaning |
| 4 | Intermediate | Transaction stream validation |
| 5 | Advanced | Customer session analysis |
| 6 | Advanced | High-value order processing |

The exercise notebook separates problem descriptions
from worked solutions to support independent practice.

All six solutions include assertion-based verification tests.

---

## 7. Key Analytical Results

### 7.1. Business Analytics

| Metric | Result |
|---|---:|
| Customer retention rate | 60% |
| Session conversion rate | 75% |
| Revenue in Exercise 2 | 81,700,000 VND |
| Validated ETL revenue | 78,400,000 VND |
| High-value order revenue | 67,000,000 VND |
| ETL acceptance rate | 66.67% |

The metrics originate from separate educational datasets
and should be interpreted within their respective exercises.

### 7.2. Performance Benchmarks

| Experiment | Recorded Speedup |
|---|---:|
| Set vs. list membership testing (100,000 elements) | 15,361.04x |
| Append vs. repeated concatenation (10,000 elements) | 329.89x |

These measurements were obtained from the recorded
Google Colab execution environment. Actual execution
times may vary between systems.

### 7.3. ETL Pipeline

![E-commerce ETL Pipeline](./assets/fig4-etl-pipeline.png)

The ETL pipeline processes fifteen raw transaction records,
accepts ten valid transactions, and separates five rejected
records for further inspection.

---

## 8. Setup and Reproducibility

### Requirements

- Python 3.10 or later
- Google Colab, Jupyter Notebook, or JupyterLab

Both notebooks use Python's standard library and generate
their required input datasets locally.

No external datasets or API credentials are required.

### Option 1. Google Colab

1. Open Google Colab.
2. Upload the selected notebook.
3. Restart the runtime.
4. Select Run all.
5. Inspect the generated outputs and verification tests.

### Option 2. Local Jupyter Environment

Install Jupyter Notebook if necessary.

```bash
python -m pip install notebook
```

Navigate to the project directory and launch Jupyter.

```bash
jupyter notebook
```

Open the notebooks and execute all cells sequentially.

### Verification

The following results should be obtained after execution:

- All six exercise solutions pass their verification tests.
- The ETL pipeline accepts ten valid transactions.
- Five invalid transaction records are identified.
- Four high-value orders are exported successfully.

---

## 9. Data and Reproducibility Notes

All datasets are synthetic and designed for educational
purposes.

The notebooks automatically create the necessary data
directories and files during execution.

Running all cells again regenerates demonstration files
with the same names.

The figures included in the report were created using
Matplotlib based on experimental results and calculated
business metrics.

---

## 10. References

- McKinney, W. (2022). *Python for Data Analysis* (3rd ed.).
  O'Reilly Media.
- [Python for Data Analysis – Chapter 3](https://wesmckinney.com/book/python-builtin)
- [Python Documentation](https://docs.python.org/3/)
- [Python Data Structures](https://docs.python.org/3/tutorial/datastructures.html)
- [Python Time Complexity](https://wiki.python.org/moin/TimeComplexity)
- HBAC Chapter 03 Sample Reference Deliverable.

---

*HUST Business Analytics Club – Generation 6*

*Research & Development | Le Van Tuan Anh*