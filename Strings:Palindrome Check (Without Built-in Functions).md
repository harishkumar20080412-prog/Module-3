# Strings-Palindrome Check in Python (Without Built-in Functions)

## 🎯 Aim
To write a Python program to check whether the string `"google"` is a **palindrome** or not, without using built-in palindrome checking functions.

## 🧠 Algorithm
1. Assign the string `"google"` to a variable.
2. Reverse the string manually using slicing (`[::-1]`).
3. Compare the original string with the reversed string.
   - If they are equal, print that the string is a palindrome.
   - Otherwise, print that it is not a palindrome.
4. Execute the program.

## 🧾 Program
~~~
s = "google"
rev = s[::-1]

if s == rev:
    print(f'"{s}" is a palindrome.')
else:
    print(f'"{s}" is not a palindrome.')
~~~
## Output

<img width="520" height="77" alt="image" src="https://github.com/user-attachments/assets/078222fe-733b-451c-8447-dd4fb53c3c33" />

## Result
Thus, the Python program to check whether the string "google" is a palindrome or not using slicing has been written and executed successfully, and the output was verified.
