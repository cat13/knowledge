# create a list of objects.

generator expression is way to go if don't need generated list.

```Python
colors = ['black', 'white']
sizes = ['S', 'M', 'L']
```

- List comprehension
    
    ```Python
    tshirts = [(color, size) for color in sizes for color in colors]
    \#generate list of tuple
    ```
    
- generator expression. this method don't generate list, so save memory and efficient!
    
    ```Python
    for tshirt in ('%s %s' % (c, s) for c in colors for s in sizes):
    	print(tshirt)
    ```
    

# django

pipenv install djangorestframework