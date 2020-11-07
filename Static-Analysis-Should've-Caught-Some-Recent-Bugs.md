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

## This led to a runtime failure.

Any way to catch this with static analysis in Python?

