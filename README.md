# Library Digitalization

A Python implementation of a small digital library system using sorting and custom hash-table data structures. It was developed for the COL106 data structures course and demonstrates both merge-sort/binary-search indexing and hash-based indexing.

## Features

- `MuskLibrary`: stores sorted book words, returns distinct words, counts them, and searches for keywords with binary search.
- `JGBLibrary`: supports three hash-table collision strategies:
  - chaining (`Jobs`)
  - linear probing (`Gates`)
  - double hashing (`Bezos`)
- `HashSet` and `HashMap`: custom polynomial-hash implementations for string keys.
- `DynamicHashSet` and `DynamicHashMap`: hash tables that rehash as load factor grows.

## Project Files

- `library.py` - library implementations
- `hash_table.py` - hash set, hash map, and collision handling
- `dynamic_hash_table.py` - dynamic hash-set and hash-map rehashing
- `main.py` - small demonstration and correctness checks
- `checker.py` - runs the full dataset in `input.txt` and compares output
- `maindynamic.py` - stress test for dynamic hash sets and maps
- `prime_generator.py` - supplies table sizes for rehashing

## Requirements

Python 3 is required. The dynamic-hash stress test also needs `tqdm`:

```bash
pip install tqdm
```

## Running

Run the demonstration:

```bash
python3 main.py
```

Run the provided checker:

```bash
python3 checker.py
```

The checker reads `input.txt`, writes results to `output.txt`, and compares them with `model_output.txt`.

Run the dynamic hash-table stress test:

```bash
python3 maindynamic.py
```
