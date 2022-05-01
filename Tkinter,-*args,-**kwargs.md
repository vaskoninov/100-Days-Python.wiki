# Tkinter

* to create GUI

* Tkinter.pack()

## Tkinter Layout managers - pack(), place(), grid()

* pack() - packs each of the widgets next to each other; by default starts on the top and packs every widget below the previous one; it could be changed; it is quite difficult to define a precise position of a widget

* place() - all about precise positioning with x an y values; the downside of place is that it is so specific

* grid() - it imagines that the entire program is a grid of rows and columns
    * easiest way is to start with the widget you want in the top left corner and for the next to define their positions on the grid
    * you can't mix grid with pack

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