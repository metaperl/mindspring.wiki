# "There should be one-- and preferably only one --obvious way to do it."

## So should `map` be removed from Python and only list comprehensions exist?

1. Should list comprehensions be removed because a for-loop can do anything a list comprehension can do?
1. Should for-loops be removed from Python because `while True:` and a counter can do anything a for-loop can do?
1. Should `while True` be rmeoved from Python because recursion and a base-case can do what a `while True` loop can do?

## python is a multi-paradigm-language

Why have a language with OO, functional and procedural support is there is only one way to do things? If you only want one way to do things, then choose Prolog or Haskell.




## What is the one-way to format strings

As noted by [Abdur-Rahmaan Janhangeer, who noted it from Victor Stinner,](https://dev.to/abdurrahmaanj/the-zen-of-python-as-related-by-masters-1p9i) - strings are one place where there is clearly more than one way to do it.

# "Flat is better than nested."

Jason MacDonald [has an excellent example of flat better than nested](https://youtu.be/ZHY5SCBckwg?t=1512) in his PyCon talk writing Zenlike Python.

## When is better flat than nested? 

Certainly not data structures or a well-normalized OLTP database schema?

A modular decomposition of a problem is nested, not flat.


### SQLAlchemy is as Pythonic as it gets, but it is not Zen-of-Python certified...
because it uses hierarchical object trees to get the job done. Witness [a complex problem solved with SQLAlchemy](https://www.kite.com/blog/python/sqlalchemy/).

#### PyDAL is Pythonic but flat

PyDAL, the [database abstraction layer](https://speakerdeck.com/zzzeek/introduction-to-sqlalchemy-pycon-2013?slide=9) extracted from the web2py webapp framework. Is quite Pythonic. But it models databases in a flat as opposed to nested manner.

So Python libraries can be Pythonic regardless of whether they are flat or not.



