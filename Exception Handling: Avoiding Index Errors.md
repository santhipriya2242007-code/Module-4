<img width="295" height="31" alt="image" src="https://github.com/user-attachments/assets/0d8470ce-c2fa-4304-b788-acf317c437dc" /># Exception Handling in Python: Avoiding Index Errors

## 🎯 Aim
To write a Python program that handles an **IndexError** when trying to access an element beyond the available range of a list.

## 🧠 Algorithm
1. Define a list `list1` with some integer elements.
2. Use a **try-except** block:
   - In the `try` block, attempt to access an index that is out of range (e.g., `list1[5]`).
   - In the `except` block, catch the error and print a custom message `"You're out of list range"`.
3. Print the result based on whether the index access succeeds or fails.

## 🧾 Program
```
list1 = [10, 20, 30, 40, 50]

try:
    print(list1[5])
except IndexError:
    print("You're out of list range")
```

## Output

<img width="272" height="31" alt="image" src="https://github.com/user-attachments/assets/4d085cd7-21a9-46df-bd76-0d5479d3aea2" />


## Result
# **Exception Handling in Python: Avoiding Index Errors**

## **🎯 Aim**

To write a Python program that handles an `IndexError` when trying to access an element beyond the available range of a list.

## **🧠 Algorithm**

1. Create a list named `list1` with integer elements.
2. Use a `try` block to access an invalid list index.
3. Use an `except` block to catch the `IndexError`.
4. Print the custom error message.

## **🧾 Program**

```
list1 = [10, 20, 30, 40, 50]try:    print(list1[5])except IndexError:    print("You're out of list range")
```

## **🖥️ Output**

```
You're out of list range
```

## **✅ Result**

Thus, the Python program to handle `IndexError` using the `try-except` block was executed successfully.
