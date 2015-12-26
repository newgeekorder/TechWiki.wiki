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

some more formatting options 

```python
%s - String (or any object with a string representation, like numbers)
%d - Integers
%f - Floating point numbers
%.<number of digits>f - Floating point numbers with a fixed amount of digits to the right of the dot.
%x/%X - Integers in hex representation (lowercase/uppercase)
```
#### String default functions 
python has a number of default string functions 

```python
name = "richard" # type: string
print "my name is %s" %(name)
print name.upper()
print "location of %d " % name.index("i")
print "sub string 3 to 5, %s" % name[3:5]
```

#### Multi line strings

```python 
string = """line one
line two
line three"""
print string
```
will print out the strings as found including any indentations as found but 

```python 
string2 = ("this is an "
          "implicitly joined "
          "string")
print string2
```
will print 
```console
this is an implicitly joined string
```

## Conditions 

```python 
name = "richard" 

if name == "richard" or name == "donovan":
    print "the name matched"
else:
    print "the name did not match"

if name in ["richard", "max"]:
    print "name matched again"
```

### Loops 
similarly ranges can be used for number looping 

```python 
name = "richard" # type: string

for char in name:
    print char

print "##################\n"

for x in range(0, 3):
    print name[x]
```
prints
```
r
i
c
h
a
r
d
##################

r
i
c
```

While 

```python 
while count < 5:
    print count
    count += 1  
```

### Functions 

```python 
def printName( name ):
    print "got name %s " % name
    return True

result = printName(name)
print "got result %s" % result
```

**Note: ** the function must be defined in the script before it can be called 

## Classes
```python
class MyClass:
    variable = "blah"

    def function(self):
        print "This is a message inside the class."


mc = MyClass()
print mc.variable
mc.function()
```

## Dictionaries (Python for Maps)

A dictionary is an array with key values 

```python
phonebook = {}
phonebook["John"] = 938477566
print phonebook["John"]
del phonebook["John"]
```
an alternative initialization 
phonebook = {
"John":938477566
}



## Links and Reference 