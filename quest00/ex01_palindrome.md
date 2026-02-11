# Exercise 1: The Palindrome Challenge

## Objective: Experience the difference between using AI as a shortcut and using it as a learning tool.

- Task 1: Do it yourself

    Write pseudocode for a function that checks if a string is a palindrome.

    Implement your solution in Python.

    Test with examples like "racecar", "hello", and "A man a plan a canal Panama".

    Add comments explaining your reasoning.

- My solution:

psuedocode: CheckForPalindrome
BEGIN:
    SET reversed_string TO the reverse of the word

    IF reversed_string is equal to the word RETURN TRUE
    ELSE RETURN FALSE
    END


```python
#Implementing
def CheckForPalindrome(word):
    reversed_string = [::-1]
    if reversed_string == word:
        return True
        else:
            return False
```
```python
#Testing
print(CheckForPalindrome("racecar"))
print(CheckForPalindrome("hello"))
print(CheckForPalindrome("A man a plan a canal Panama"))
```

```python
# Declaring a CheckForPalindrome function that accepts a word
def CheckForPalindrome(word):
    # i declared a reversed_string variable that reverse the initial word
    reversed_string = [::-1]
    # I compared the reversed_string with the initial word
    if reversed_string == word:
        # i return True if my condition if my contion is met
        return True
        else:
            # I return False if otherwise
            return False
```
```python
# testing my code
print(CheckForPalindrome("racecar"))
print(CheckForPalindrome("hello"))
print(CheckForPalindrome("A man a plan a canal Panama"))
```
-Task 2 - Use AI to learn

    Now that your function works, use AI to go deeper:
    "I wrote a palindrome function. Here's my code:
    [insert your code]

    What's the time complexity?
    What edge cases might I miss?
    Are there better approaches?"

- Task 3 - Reflection

    What did you learn from solving it before asking AI?

    How is your understanding different now?

    Could you now write similar functions (e.g., reverse a string) without help?

- My solution:
    1. Solving it before asking AI let my think deeper and allows me to do research on what i didn't understand.
    2. My understanding is much wider now.
    3. Yes i can now write similar functions without help.
