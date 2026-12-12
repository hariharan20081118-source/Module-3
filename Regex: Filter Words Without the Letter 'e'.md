# Regex in Python: Filter Words Without the Letter 'e'

## 🎯 Aim
To write a Python program that filters out and returns all elements from a list **that do not contain the letter `'e'`**, using **regular expressions (regex)**.

## 🧠 Algorithm
1. Import the `re` module.
2. Initialize an empty list `l1` to store results.
3. Define a list of words:  
   `items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']`
4. Iterate through each word in the list:
   - Use `re.search(r"e", i)` to check if the word contains `'e'`.
   - If **not**, append the word to `l1`.
5. Print the final filtered list.

## 🧾 Program
<img width="680" height="261" alt="736577233-710cc1f5-d0a0-4069-b52e-76ddd6aff41d" src="https://github.com/user-attachments/assets/60f5d9ec-4c84-44c1-a1f1-62ee109a53e4" />

## Output
<img width="246" height="72" alt="736577322-d53bb697-9017-4971-8e5e-85ffe5e6f2ef" src="https://github.com/user-attachments/assets/ee9dd84b-ebee-49c1-ae7e-6db575bb708f" />

## Result
Thus, the Python program to filter out words that do not contain the letter 'e' using regular expressions was written and executed successfully, and the output was verified.
