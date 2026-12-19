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
list1 = [10, 20, 30, 40, 50]

try:
    print(list1[5])

except IndexError:
    print("You're out of list range")

## Output
```
You're out of list range
```
## Result
## Program: Exception Handling in Python – Avoiding Index Errors

### Aim
To write a Python program to handle an `IndexError` when accessing an element beyond the available range of a list.

### Algorithm
1. Define a list named `list1` with integer elements.
2. Use a `try` block to access an invalid index.
3. Use an `except` block to catch the `IndexError`.
4. Print the custom error message.
5. Display the result.

### Program
```python
list1 = [10, 20, 30, 40, 50]

try:
    print(list1[5])

except IndexError:
    print("You're out of list range")
```

### Output
```text
You're out of list range
```

### Result
Thus, the Python program to handle an `IndexError` using try-except statements was executed successfully.
