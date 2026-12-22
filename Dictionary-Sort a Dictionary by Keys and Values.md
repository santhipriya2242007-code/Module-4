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
```
my_dict = {'b': 'banana', 'a': 'apple', 'c': 'cherry'}

print("Original Dictionary:", my_dict)

sort_keys = dict(sorted(my_dict.items()))
print("Dictionary sorted by keys:", sort_keys)

sort_values = dict(sorted(my_dict.items(), key=lambda item: item[1]))
print("Dictionary sorted by values:", sort_values)
```

## Sample Output
<img width="617" height="92" alt="image" src="https://github.com/user-attachments/assets/cc2b4641-ce00-492a-8646-32c3daf6418a" />

## Result
# **Dictionary – Python Program to Sort a Dictionary by Keys and Values**

## **🎯 Aim**

To write a Python program that sorts a dictionary's keys and values in alphabetical order.

## **🧠 Algorithm**

1. Create a dictionary with key-value pairs.
2. Use `sorted()` to sort the dictionary by keys.
3. Use `sorted()` with `lambda` to sort by values.
4. Convert the sorted items into a dictionary using `dict()`.
5. Display the original and sorted dictionaries.

## **🧪 Program**

```
my_dict = {'b': 'banana', 'a': 'apple', 'c': 'cherry'}print("Original Dictionary:", my_dict)sort_keys = dict(sorted(my_dict.items()))print("Dictionary sorted by keys:", sort_keys)sort_values = dict(sorted(my_dict.items(), key=lambda item: item[1]))print("Dictionary sorted by values:", sort_values)
```

## **🖥️ Output**

```
Original Dictionary: {'b': 'banana', 'a': 'apple', 'c': 'cherry'}
Dictionary sorted by keys: {'a': 'apple', 'b': 'banana', 'c': 'cherry'}
Dictionary sorted by values: {'a': 'apple', 'b': 'banana', 'c': 'cherry'}
```

## **✅ Result**

Thus, the Python program to sort a dictionary alphabetically by keys and values was executed successfully.
