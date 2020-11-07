I recently encountered 3 bugs in my code that static analysis should've caught.

# Invoking Method with wrong argument type

I had a function with signature:

```python
def x(List[str]):
    ...
```

That I accidentally called as follows:
```python
x('asasd', 'adfadfa')
```

because I forgot the square brackets.

## I wish I had caught this at release time instead of at run-time!

_Is there some way to catch things like this is Python before run-time?_

# Invoking a method without a required argument

In another case, I had a method like this:

```python
def x(y):
    ...
```

that I invoked like this: `x()`

## This should've been caught at static analysis time.

_Is there anyway to catch such things in Python?_

# Invoking a method that is not in the parent classes anymore

I refactored my code so that `methodName` was changed to `method_name` in all cases but one. 
At runtime, my code failed because I forgot to change that one invocation. 

_Is there Any way to catch non-existent methods at compile/build-time via something like mypy?_

# Invoking Method with wrong argument type (Case 2)

In another case, a method expected a string as input, but received a `datetime.datetime` instance.
_Is there anyway to catch problems like this via static analysis?_






## This led to a runtime failure.

Any way to catch this with static analysis in Python?

