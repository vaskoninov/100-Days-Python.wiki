# Tkinter

* to create GUI

* Tkinter.pack()

# Optional Arguments inside functions (Advanced Arguments)

## Functions with default values
* if change is needed you can provide the change only to the value that is changed

```python
def func(a=1, b=2, c=3)

func(b=4)
```

## **kwargs - Unlimited Keyword Arguments

* **kwargs are turned into a dictionary
* if one kwarg not specified, it crashes
* we can use kwarg["something" or kwarg.get("something")
* the benefit of kwarg.get() method is that it will return None if there is no value and will not crash
* with kwarg.get() we can initialize with many arguments


## *args - Unlimited Positional Arguments

```python
def add(*args):
    for n in args:
        print(n)
```
* *args form a tuple
* you can access them by index