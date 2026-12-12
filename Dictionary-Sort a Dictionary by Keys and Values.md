# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪Program
         d = {'c': 'mango', 'a': 'orange', 'd': 'apple', 'b': 'banana'}
         
         sorted_keys = dict(sorted(d.items()))
         sorted_values = dict(sorted(d.items(), key=lambda item: item[1]))
         
         print("Original dictionary:", d)
         print("Sorted by keys:", sorted_keys)
         print("Sorted by values:", sorted_values)

## Sample Output
         Original dictionary: {'c': 'mango', 'a': 'orange', 'd': 'apple', 'b': 'banana'}
         Sorted by keys: {'a': 'orange', 'b': 'banana', 'c': 'mango', 'd': 'apple'}
         Sorted by values: {'d': 'apple', 'b': 'banana', 'c': 'mango', 'a': 'orange'}
## Result
Thus, a Python program to sort a dictionary by its keys and by its values in alphabetical order was written and executed successfully, and the output was verified.
