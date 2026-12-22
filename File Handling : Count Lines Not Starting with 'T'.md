# File Handling in Python: Count Lines Not Starting with 'T'

## 🎯 Aim
To write a Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'`.

## 🧠 Algorithm
1. Open the file `story.txt` in **read mode**.
2. Initialize a counter `count` to zero.
3. Iterate through each line of the file:
   - Check if the first character of the line is **not** `'T'`.
   - If the line does not start with `'T'`, increment the `count` by 1.
4. After processing all lines, print the `count` value, which represents the number of lines that do not start with `'T'`.

## 🧾 Program
```
count = 0

with open("story.txt", "r") as file:
    for line in file:
        if not line.startswith('T'):
            count += 1

print("Number of lines not starting with T:", count)
```

## Output
<img width="181" height="140" alt="image" src="https://github.com/user-attachments/assets/93a38dd4-55d2-4347-9c54-24b310d70bdb" /></b>
<img width="395" height="27" alt="image" src="https://github.com/user-attachments/assets/83b18b85-3da8-4035-b3bd-48ad8b500d9f" />


## Result
# **File Handling in Python: Count Lines Not Starting with 'T'**

## **🎯 Aim**

To write a Python program that counts the number of lines in a text file `story.txt` that do not start with the alphabet `'T'`.

## **🧠 Algorithm**

1. Open the file `story.txt` in read mode.
2. Initialize `count = 0`.
3. Read each line from the file.
4. Check whether the line does not start with `'T'`.
5. If true, increment the count by 1.
6. Print the final count.

## **🧾 Program**

```
count = 0with open("story.txt", "r") as file:    for line in file:        if not line.startswith('T'):            count += 1print("Number of lines not starting with T:", count)
```

## **🖥️ Output**

Assume `story.txt` contains:

```
The sun is shining.
Apple is a fruit.
Today is Monday.
Python is easy.
This is a book.
```

Output:

```
Number of lines not starting with T: 2
```

## **✅ Result**

Thus, the Python program to count the number of lines that do not start with the alphabet `'T'` in a text file was executed successfully.
