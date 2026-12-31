# Python Essentials 2 (PCAP Preparation)

Exercises, labs, and study notes from the **Python Essentials 2** course on [Edube](https://edube.org/learn/pe-2), preparing for the **PCAP (Certified Associate in Python Programming)** certification.

## Repository Structure

```text
python-essentials-2/
\u251c\u2500\u2500 module_1_modules_packages/      # Modules, packages, and PIP
\u2502   \u251c\u2500\u2500 modules/                    # Custom standalone modules
\u2502   \u251c\u2500\u2500 packages/                   # Custom package hierarchy (extra/)
\u2502   \u2514\u2500\u2500 progs/                      # Entry-point scripts testing imports
\u251c\u2500\u2500 module_2_strings_exceptions/    # Strings, list methods, and exceptions
\u2502   \u251c\u2500\u2500 strings_basics/             # ASCII/Unicode, slicing, and indexing
\u2502   \u251c\u2500\u2500 list_and_string_methods/    # Labs (Caesar cipher, palindrome, Sudoku, etc.)
\u2502   \u2514\u2500\u2500 exceptions_labs/            # try/except/else/finally, raise, assert
\u251c\u2500\u2500 module_3_oop/                   # Object-Oriented Programming (OOP)
\u2502   \u251c\u2500\u2500 stacks_procedural_vs_oop/   # Stack and Queue implementations
\u2502   \u251c\u2500\u2500 properties_and_methods/     # Instance/class vars, Timer, Weeker, Point
\u2502   \u251c\u2500\u2500 inheritance/                # Single/multiple inheritance, MRO, polymorphism
\u2502   \u2514\u2500\u2500 custom_exceptions/          # Custom exception classes
\u2514\u2500\u2500 module_4_misc/                  # Generators, closures, I/O, and utilities
    \u251c\u2500\u2500 generators_and_iterators/   # __iter__, __next__, yield, comprehensions
    \u251c\u2500\u2500 lambdas_and_closures/       # lambda, map(), filter(), closures
    \u251c\u2500\u2500 file_io/                    # Text and binary file processing
    \u2514\u2500\u2500 os_datetime_calendar/       # os, datetime, time, and calendar labs
```

## Course Progress

- [ ] **Module 1:** Modules, Packages, and PIP
  - [ ] Importing and using standard modules (`math`, `random`, `platform`)
  - [ ] Creating custom modules and packages (`__init__.py`, `sys.path`)
  - [ ] Package management with `pip`
- [ ] **Module 2:** Strings, List Methods, and Exceptions
  - [ ] Characters, strings, and encodings (ASCII / Unicode / UTF-8)
  - [ ] String and list methods & classic labs (Caesar cipher, anagrams, palindromes, Sudoku)
  - [ ] Exception handling (`try`, `except`, `else`, `finally`, `raise`, `assert`)
- [ ] **Module 3:** Object-Oriented Programming (OOP)
  - [ ] Procedural vs. OOP approach (Stacks & Queues)
  - [ ] Properties, methods, encapsulation, and name mangling
  - [ ] Inheritance, polymorphism, and custom exceptions
- [ ] **Module 4:** Miscellaneous
  - [ ] Generators, iterators, and list comprehensions
  - [ ] Lambdas, `map()`, `filter()`, and closures
  - [ ] Working with real files (text & binary streams)
  - [ ] System utilities (`os`, `datetime`, `time`, `calendar`)

## Local Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/Starluxe/python-essentials-2.git
   cd python-essentials-2
   ```
2. Create and activate a virtual environment:
   ```bash
   # Linux / macOS
   python3 -m venv .venv
   source .venv/bin/activate

   # Windows (PowerShell)
   python -m venv .venv
   .\u005c.venv\u005cScripts\u005cActivate.ps1
   ```
3. Open the folder in VS Code / Cursor and select the `.venv` interpreter.