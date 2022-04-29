# Dictionary Comprehension

```python
new_dict = {new_key:new_value for item in list}
```
```python
new_dict = {new_key:new_value for (key, value) in dict.items()}
```
```python
new_dict = {new_key:new_value for (key, value) in dict.items() if test}
```
```python
names = ["Alex", "Beth", "Caroline", "Dave", "Eleanor", "Freddie"]
students_scores = {student:random.randint(1, 100) for student in names}
passed_students = {student:score for (student, score) in students_scores.items() if score > 60}
```
```python
sentence = "What is the Airspeed Velocity of an Unladen Swallow?"

result = {word:len(word) for word in sentence.split()}

print(result)
```
```python
weather_c = {
    "Monday": 12,
    "Tuesday": 14,
    "Wednesday": 15,
    "Thursday": 14,
    "Friday": 21,
    "Saturday": 22,
    "Sunday": 24,
}

weather_f = {day:(degree * 9/5 +32) for (day, degree) in weather_c.items()}

print(weather_f)
```
## Iterate with Pandas
```python
student_dict = {
    "student": ["Angela", "James", "Lily"],
    "score": [56, 76, 98],
}

import pandas

student_df = pandas.DataFrame(student_dict)

#for (key, value) in student_df.items():
#    print(key)

for (index, row) in student_df.iterrows():
    print(index)
    print(row)
    print(row.student)
