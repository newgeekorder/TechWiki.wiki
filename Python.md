Back [[Home]]

## Strings 
```python
# This prints out "John is 23 years old."
name = "John"
age = 23
print "%s is %d years old." % (name, age)
```
Any object which is not a string can be formatted using the %s operator as well. 

```python
# This prints out: A list: [1, 2, 3]
mylist = [1,2,3]
print "A list: %s" % mylist
```