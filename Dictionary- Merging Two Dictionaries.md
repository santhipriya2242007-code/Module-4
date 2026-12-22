## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program
```
def merge():
    dict1 = {'a': 1, 'b': 2}
    dict2 = {'c': 3, 'd': 4}

    result = {**dict1, **dict2}
    print(result)

merge()
```

## Output
<img width="337" height="47" alt="image" src="https://github.com/user-attachments/assets/0d2f59e4-7564-4fb3-99c7-025eda231624" />


## Result
## **Dictionary Operations in Python: Merging Two Dictionaries**

### **🎯 Aim**

To write a Python program that merges two dictionaries and combines their key-value pairs.

### **🧠 Algorithm**

1. Define two dictionaries `dict1` and `dict2`.
2. Create a function named `merge()`.
3. Use the `**` unpacking operator to merge both dictionaries.
4. Print the merged dictionary.

### **🧾 Program**

```
def merge():    dict1 = {'a': 1, 'b': 2}    dict2 = {'c': 3, 'd': 4}    result = {**dict1, **dict2}    print(result)merge()
```

### **📤 Output**

```
{'a': 1, 'b': 2, 'c': 3, 'd': 4}
```

### **✅ Result**

Thus, the Python program to merge two dictionaries using the `**` unpacking operator was executed successfully.
