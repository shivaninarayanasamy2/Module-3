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

```python
s = 'google'
if s == s[::-1]:
    print('Palindrome')
else:
    print('Not a palindrome')
```

**Explanation:** A slice with negative step reverses the string.

## Output

Expected sample output:
```text
Not a palindrome
```

## Result

The program demonstrates the specified Python concept.
