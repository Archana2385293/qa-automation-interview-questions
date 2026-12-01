# 2. Python for Automation (Questions 21-35)

**21. What is the difference between a list and a tuple?**
A list is mutable (can change after creation) and uses square brackets. A tuple is immutable and uses parentheses. Tuples can be dictionary keys and are slightly faster.

**22. What is the difference between a list and a set?**
A list is ordered and allows duplicates. A set is unordered and holds unique items, with very fast membership checks. A quick way to remove duplicates is set(my_list).

**23. How does a dictionary work and how do you loop through it?**
A dictionary stores key-value pairs with fast lookup by key. Loop with for key, value in data.items(). Use data.get("key", default) to avoid a KeyError.

**24. What is a list comprehension?**
A short way to build a list: names = [e.text for e in elements if e.is_displayed()]. It replaces a loop with append and is easy to read for simple cases.

**25. What are *args and **kwargs?**
*args collects extra positional arguments as a tuple. **kwargs collects extra keyword arguments as a dictionary. They let a function accept a flexible number of arguments, which is how many wrapper methods pass arguments through.

**26. What is the difference between == and is?**
== compares values. is compares identity (whether both names point to the same object). Use is for None checks: if x is None.

**27. Explain exception handling in Python.**
try runs the code, except catches specific errors, else runs if no error happened, and finally always runs (good for cleanup). In automation I catch specific exceptions such as TimeoutException or NoSuchElementException rather than a bare except.

**28. What is a decorator?**
A function that wraps another function to add behaviour without changing its code, for example a retry decorator or a timing decorator. Pytest fixtures and markers use decorator syntax.

**29. What is a generator and why is yield useful?**
A function that yields values one at a time instead of returning a whole list, saving memory. Pytest fixtures use yield: code before yield is setup and code after is teardown.

**30. What is OOP and which concepts do you use in a framework?**
Object-oriented programming. In a framework I use classes (page objects), encapsulation (locators and actions hidden inside the page class), inheritance (every page extends BasePage) and sometimes polymorphism.

**31. What is the difference between a class method, static method and instance method?**
An instance method takes self and works on one object. A class method takes cls and works on the class. A static method takes neither and is just a function grouped inside the class.

**32. How do you read and write files in Python?**
Use a with block: with open("data.json") as f: data = json.load(f). The with statement closes the file automatically. For CSV use the csv module, for JSON the json module, and for Excel openpyxl or pandas.

**33. What is a virtual environment and why use it?**
An isolated Python environment for one project, created with python -m venv venv. It keeps package versions separate between projects and makes requirements.txt reproducible.

**34. What is the difference between deep copy and shallow copy?**
A shallow copy copies the outer object but shares the inner objects. A deep copy (copy.deepcopy) copies everything, so changes to the copy never affect the original.

**35. Write a program to check if a string is a palindrome, and to count word frequency.**
Palindrome: s = s.lower(); return s == s[::-1]. Word count: from collections import Counter; Counter(text.split()). Expect small coding questions like these, so practise reversing strings, finding duplicates, finding the second largest number and counting characters.
