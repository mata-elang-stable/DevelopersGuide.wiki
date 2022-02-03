## Purpose
The Mata Elang source code consists of several programming and scripting languages.
In Mata Elang development, we have a minimum coding standard for developers to understand the source code.

## Cording Styles
- [Declare](#declare)
- [Names](#names)
- [Line breaking](#linebreaking)
- [Comments](#comments)
- [Indentation](#indentation)
- [Spacing](#spacing)
- [License](#License)

## Declare
  - Be sure to declare variables and functions **at the beginning of the script**

**Right:**
```python
int intColumnA
int intColumnB
int intColumnC

intColumnA = 123
intColumnB = 223
intColumnC = 323
```

**Wrong:**
```python
int intColumnA
int intColumnB

intColumnA = 123
intColumnB = 223

int intColumnC

intColumnC = 323
```
  
## Names
  - Naming variables are adjusted globally for easy understanding by others
  - Use descriptive verbs in function names

**Right:**
```python
def AddNum():
```

**Wrong:**
```python
def Num():
```


## Line breaking
  - Each statement should get its own line

**Right**
```python
num = 2
num = num + a
if num == 5:
   print('Number is 5')
```

**Wrong**
```python
num = 2
num = num + a
if num == 5: print('Number is 5')
```

## Comments
  - Comments must be added for understandable reasons in every statement context

**Right :**
```python
# Show the number to check the pattern 
num = 2
num = num + a
if num == 5: print('Pattern is 5')
```

**Wrong :**
```python
# Add num to a, print Number of num
num = 2
num = num + a
if num == 5: print('Pattern is 5')
```

## Indentation
  - Use spaces, not tabs
  - The indent size is 4 spaces

**Right :**
```python
if num == 5:
    print('Number is 5')
```

**Wrong :**
```python
if num == 5:
  print('Number is 5')
```

  - Boolean expressions at the same nesting the level that spans multiple lines should have its operators on the left side of the line instead of the right side

**Right :**
```python
if columnA == 1 
    \ and columnB == 2 
    \ and columnC == 3:
    print(Correct!)
```

**Wrong :**
```python
if columnA == 1 and \
   columnB == 2 and \
   columnC == 3:
    print(Correct!)
```
  - Be careful not to add a blank line at the end of the source code

**Right :**
```python
if columnA == 1 
    \ and columnB == 2 
    \ and columnC == 3:
    print(Correct!)
```

**Wrong :**
```python
if columnA == 1 and \
   columnB == 2 and \
   columnC == 3:
    print(Correct!) [blank space]       
```

## Spacing
  - Do not place spaces around unary operators

**Right :**
```python
for(i=0; i<10; i++)
{
​    printf(i) 
}
```

**Wrong :**
```python
for(i=0; i<10; i ++)
{
​    printf(i) 
}     
```
 
  - Do not place spaces before comma and semicolon, colon

**Right :**
```python
result = 0
 
while(result < 3):
    print(result)
    result += 1
```

**Wrong :**
```python
result = 0
 
while(result < 3) :
    print(result)
    result += 1   
```


[>> Back to HOME](https://github.com/Mata-Elang-Stable/DevelopersGuide/wiki)