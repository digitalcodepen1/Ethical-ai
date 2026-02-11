# Exercise 2: Strengthening Through Variations

# Objective: Extend your solution and practice independent problem-solving.

- Task 1: Modify your palindrome function to:

        Ignore spaces and punctuation.

        Be case-insensitive.

        Return the position where the string stops being a palindrome (if not one).

- My solution:

```python
def is_palindrome(word):
    clean_word = "".join(char.lower() for char in word if char.isalnum())

    if clean_word == clean_word[::-1]
    return True
    else:
        return False
```


- Task 2: After your first attempt, ask AI:

"I modified my palindrome function to handle more cases.
Did I miss anything? Can it be more efficient?"

- Task 3: Reflect on what AI added that you didn't consider initially.

