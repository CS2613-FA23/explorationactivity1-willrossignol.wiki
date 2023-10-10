## What is this module?

This module is an implementation of regular expression matching in Python. [1]\
For the uninitiated, a regular expressions, or regex, is a shorthand representation for a set of strings. [2] A regular expressions allows us to specify what characters are allowed in a string and how many times and in what order those characters are allowed.\
We can use regex to ensure that a string that was input by a user matches a required format, or to find specific types of strings throughout a document. Another great use case that I've seen in my research is using regex to convert old school JavaScript functions to the new arrow function format [3].\
Regular expressions are a very versatile tool to know how to use and pretty much every programming language has some sort of implementation for them. They are a quality of life tool.\
In this activity, regular expressions were used to validate the format of emails and ensure that provided passwords meet a certain security requirement. These are just two use cases for regex but there are many more cases where using regex would be beneficial. This is a very simple module that is very powerful when utilized by someone who understands it.

## Origins

The `re` module that is being used for this activity was first introduced in Python 1.5 [4] on January 3rd 1998 [5]. The module has been in Python's standard library since then. There is however another module called `regex` that, according to the `re` documentation, offers additional functionality and a more thorough Unicode support [1].

## Functionalities of the module

All of the following information comes from the `re` module documentation. [1] This portion of the page will focus more on the different functions available through the module and less on how to create regular expression patterns.

#### `compile()`

This function is a good tool if you have a long regular expression that you want to use multiple times throughout your code, but you don't want to copy the pattern over and over again everytime you need to use this regular expression. This function takes in a pattern as an argument and returns a regular expression object that can be stored and used throughout an application.

```python
pattern = (
        # Start of string
        "^"
        # At least one number
        "(?=.*[0-9]+.*)"
        # At least one lowercase letter
        "(?=.*[a-z]+.*)"
        # At least one uppercase letter
        "(?=.*[A-Z]+.*)"
        # At least one special character
        "(?=.*[!@#$%&_=,/<>?;':^*()+.\"{}\[\]\\\\-]+.*)"
        # No whitespace characters
        "(?!.*\s+.*)"
        # At least 8 characters
        ".{8,}"
        # End of string
        "$"
    )
long_expressions = re.compile(pattern)

long_expression.fullmatch("Password1!")
```

#### The `Match` object

A basic object containing the strings from a match or a search.

#### `search()`

This function uses a regular expression to search a string. The first occurence of the pattern found is returned in a Match object.

#### `findall()`

This function uses a regular expression to search a string. It will return all non-overlapping matches of the pattern as a list of strings or tuples.
```python
>>> re.findall(r"\w", "These are words")
["These", "are", "words"]
```

#### `match()`

This function returns a Match object for the supplied string if there is a match for the regular expression at the start of the string.

#### `fullmatch()`

This function is very similar to `match()` but it only returns a Match object if the whole string matches the regular expression.

#### `split()`

This function is used to tokenize a string. It will return a list of strings that do not match the regular expression given in the function call. In other words, the pattern given to this function is the delimiter to split the string.

```python
>>> re.split(",", "banana,apple,pear,peach")
["banana", "apple", "pear", "peach"]
>>> re.split("\W+", "These are words but not this: 123")
["These", "are", "words", "but", "not", "this"]
```

#### `sub()`

This functions is used to substitutes substrings that match the regular expression with another string. This is the equivalent of a "Find and replace" action.

```python
>>> re.sub("\sand\s", " & ", "Ed, Edd, and Eddy")
"Ed, Edd, & Eddy"
```

## References
[1] https://docs.python.org/3/library/re.html \
[2] https://towardsdatascience.com/everything-you-need-to-know-about-regular-expressions-8f622fe10b03 \
[3] https://blog.bitsrc.io/4-practical-use-cases-for-regular-expressions-b6ab140894fd \
[4] https://www.python.org/download/releases/1.5/whatsnew/ \
[5] https://python-history.blogspot.com/2009/01/brief-timeline-of-python.html