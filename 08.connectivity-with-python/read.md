## Read Data

# Find()

```py

for datas in students.find():
    print(datas)
```



## Method: find_one()

```py
result = students.find_one()

print(result)


# Find a specific student:

result = students.find_one({
    "name": "Rahul"
})

print(result)

```
