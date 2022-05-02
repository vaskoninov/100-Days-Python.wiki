# Try, Catch, Except Pattern

* in programming we can _catch_ exceptions

```python
try: # block of code in which you execute something that might cause a problem
except: # code that is executed in case of exception
else: # when try didn't fail and there were no exceptions
finally: # do this no matter what happens
```

# Raising Own Exceptions

* raise - allows to raise our own exceptions

```python
fruits = ["Apple", "Pear", "Orange"]

    try:
        fruit = fruits[index]
    except IndexError:
        print('Fruit pie')
    else:
        print(fruit + " pie")


make_pie(4)
```
```python
facebook_posts = [
    {'Likes': 21, 'Comments': 2}, 
    {'Likes': 13, 'Comments': 2, 'Shares': 1}, 
    {'Likes': 33, 'Comments': 8, 'Shares': 3}, 
    {'Comments': 4, 'Shares': 2}, 
    {'Comments': 1, 'Shares': 1}, 
    {'Likes': 19, 'Comments': 3}
]

total_likes = 0

for post in facebook_posts:
    try:
        total_likes = total_likes + post['Likes']
    except KeyError:
        pass

print(total_likes)
```

# JSON
* json.dump() - write data
* json.load() - read data
* json.update() - update data