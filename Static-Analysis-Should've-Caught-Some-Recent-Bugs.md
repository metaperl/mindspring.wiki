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

# Invoking a method without a required argument

In another case, I had a method like this:

```python
def x(y):
    ...
```

that I invoked like this: `x()`

## This should've been caught at static analysis time.

Is there anyway to catch such things in Python


## This led to a runtime failure.

Any way to catch this with static analysis in Python?

