## What is this module?

This module is an implementation of regular expression matching in Python. [1]\
For the uninitiated, a regular expressions, or regex, is a shorthand representation for a set of strings. [2] A regular expressions allows us to specify what characters are allowed in a string and how many times and in what order those characters are allowed.\
We can use regex to ensure that a string that was input by a user matches a required format, or to find specific types of strings throughout a document. Another great use case that I've seen in my research is using regex to convert old school JavaScript functions to the new arrow function format [3].\
Regular expressions are a very versatile tool to know how to use and pretty much every programming language has some sort of implementation for them. They are a quality of life tool.\
In this activity, regular expressions were used to validate the format of emails and ensure that provided passwords meet a certain security requirement. These are just two use cases for regex but there are many more cases where using regex would be beneficial. This is a very simple module that is very powerful when utilized by someone who understands it.

## Origins

The `re` module that is being used for this activity was first introduced in Python 1.5 [4] on January 3rd 1998 [5]. The module has been in Python's standard library since then. There is however another module called `regex` that, according to the `re` documentation, offers additional functionality and a more thorough Unicode support [1].

## Funcitonalities of the module

All of the following information comes from the `re` module documentation [1]



## References
[1] https://docs.python.org/3/library/re.html \
[2] https://towardsdatascience.com/everything-you-need-to-know-about-regular-expressions-8f622fe10b03 \
[3] https://blog.bitsrc.io/4-practical-use-cases-for-regular-expressions-b6ab140894fd \
[4] https://www.python.org/download/releases/1.5/whatsnew/ \
[5] https://python-history.blogspot.com/2009/01/brief-timeline-of-python.html