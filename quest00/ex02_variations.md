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

- My solution: 
## AI
Since you’ve added the cleaning step (lowercase and alphanumeric filtering), your function is now much more robust! It can handle sentences, mixed casing, and punctuation.

However, there are a few syntax errors to fix and some ways to push the efficiency even further.
1. Syntax Fixes

Your current code will throw a SyntaxError. In Python, if statements need a colon, and the code following them must be indented.

Corrected Logic:
Python

def is_palindrome(word):
    clean_word = "".join(char.lower() for char in word if char.isalnum())
    # Return the comparison directly (it evaluates to True or False)
    return clean_word == clean_word[::-1]

2. Efficiency: Time vs. Space

Your current approach is very "Pythonic" and readable, but let's look at the trade-offs:

    Time Complexity: O(n). You traverse the string once to clean it, and once to reverse/compare it.

    Space Complexity: O(n). This is where you can improve. Currently, you create a clean_word string and a reversed copy. If the input is a massive 1GB text file, you'd need 2GB of extra RAM just to check it.

The "Two-Pointer" Approach (O(1) Space)

To be more efficient, you can compare the characters in place without creating new strings. This is the gold standard for technical interviews.
Python

def is_palindrome_optimized(word):
    left, right = 0, len(word) - 1
    
    while left < right:
        # Skip non-alphanumeric characters
        if not word[left].isalnum():
            left += 1
        elif not word[right].isalnum():
            right -= 1
        else:
            # Compare characters directly
            if word[left].lower() != word[right].lower():
                return False
            left += 1
            right -= 1
    return True

3. Did you miss anything? (Edge Cases)

Even with your current improvements, keep these niche cases in mind:

    Empty Strings / Only Punctuation: If you pass ",,,,", your code results in an empty clean_word. Most systems consider an empty string a palindrome (True). Is that what you want?

    Unicode/Accents: Your code treats e and é as different. In some languages, people expect these to match. You'd need unicodedata to "normalize" them.

    Non-String Inputs: If someone passes an integer (e.g., 12321), the code will crash because integers aren't iterable. You might want to cast the input to a string first: word = str(word).

Comparison Summary
Method	Time	Space	Best For...
Slicing ([::-1])	O(n)	O(n)	Most daily tasks; easy to read.
Two-Pointer	O(n)	O(1)	Performance-critical or memory-limited apps.

Would you like me to show you how to handle the Unicode/accented characters (like 'é') so your function works internationally?

- Task 3: Reflect on what AI added that you didn't consider initially.
- my solution:
AI called my attention to the syntax, efficiency and edge case.
