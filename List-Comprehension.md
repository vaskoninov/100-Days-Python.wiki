# Python List Comprehension

```python
numbers = [1,2,3]
new_list = []
for n in numbers:
    add_1 = n + 1
    new_list.append(add_1)
```
```python
numbers = [1,2,3]
new_list = [n + 1 for n in numbers]
```
```python
name = "Angela"
new_list = [letter for letter in name]
```
```python
doubled = [i * 2 for i in range(1, 5)]
```
```python
# conditional list comprehension
names = ["Alex", "Beth", "Caroline", "Dave", "Eleanor", "Freddie"]
short_names = [name for name in names if len(name) < 5]
```
```python
names = ["Alex", "Beth", "Caroline", "Dave", "Eleanor", "Freddie"]
new = [name.upper() for name in names if len(name) > 4]
print(new)
```
```python
with open("file1.txt") as f1:
    data1 = [line for line in f1]

with open("file2.txt") as f2:
    data2 = [line for line in f2]

result = [int(line) for line in data1 if line in data2]

print(result)
```