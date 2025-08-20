
# Python Practice Tasks

This repository contains simple Python programs to demonstrate **dictionary operations** and **list slicing**.  

---

## Task 1: Student Marks Lookup (Dictionary)

### Problem Statement
Write a Python program that:
1. Creates a dictionary where student names are keys and their marks are values.  
2. Asks the user to input a student's name.  
3. Retrieves and displays the corresponding marks.  
4. If the student’s name is not found, display an appropriate message.  

### Code
```python
# Create a dictionary of students and their marks
students = {
    "Alice": 85,
    "Bob": 78,
    "Charlie": 92,
    "David": 74
}

# Ask user to input a student's name
name = input("Enter the student's name: ")

# Check if the student exists in the dictionary
if name in students:
    print(f"{name}'s marks: {students[name]}")
else:
    print("Student not found.")
```

### Example Output
```
Enter the student's name: Alice
Alice's marks: 85
```

```
Enter the student's name: John
Student not found.
```

---

## Task 2: Demonstrate List Slicing

### Problem Statement
Write a Python program that:
1. Creates a list of numbers from **1 to 10**.  
2. Extracts the **first five elements** from the list.  
3. Reverses these extracted elements.  
4. Prints both the extracted list and the reversed list.  

### Code
```python
# Create a list of numbers from 1 to 10
numbers = list(range(1, 11))

# Extract the first five elements using slicing
first_five = numbers[:5]

# Reverse the extracted list
reversed_five = first_five[::-1]

# Print the results
print("Original list:", numbers)
print("Extracted first five elements:", first_five)
print("Reversed extracted elements:", reversed_five)
```

### Example Output
```
Original list: [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
Extracted first five elements: [1, 2, 3, 4, 5]
Reversed extracted elements: [5, 4, 3, 2, 1]
```

---

## 📌 Concepts Covered
- **Dictionaries**: Key-value pairs, lookup, conditional checks.  
- **List Slicing**: Extracting subsets of lists, reversing lists with slicing.  
- **User Input Handling**.  

---

✍️ *These tasks are useful for beginners to practice Python basics.*
