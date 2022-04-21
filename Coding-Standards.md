The Mata Elang source code consists of several programming and scripting languages.

In Mata Elang development, there are minimal coding standards to improve and maintain software quality and maintainability.

## Cording Styles

- [Declare](#declare)
- [Names](#names)
- [Line breaking](#linebreaking)
- [Comments](#comments)
- [Indentation](#indentation)
- [Spacing](#spacing)

## Declare

- Be sure to declare variables and functions at the beginning of the script.

**Good:**
```java
int intColumnA;
int intColumnB;
int intColumnC;

intColumnA = 123;
intColumnB = 223;
intColumnC = 323;
```

**Bad:**
```java
int intColumnA;
int intColumnB;

intColumnA = 123;
intColumnB = 223;

int intColumnC;

intColumnC = 323;
```
  
## Names

- Naming variables are adjusted globally for easy understanding by others.
- Use descriptive verbs in function names.

**Good:**
```java
public static int addNum() { ... }
```

**Bad:**
```python
public static int num() { ... }
```

## Line breaking

- Each statement should get its own line.

**Good:**
```python
num = 2
num = num + a
if num == 5:
   print('Number is 5')
```

**Bad:**
```python
num = 2
num = num + a
if num == 5: print('Number is 5')
```

## Comments

- Comments must be added for understandable reasons in every statement context.

**Good:**
```python
# Show the number to check the pattern 
num = 2
num = num + a
if num == 5:
    print('Pattern is 5')
```

**Bad:**
```python
# Add num to a, print Number of num
num = 2
num = num + a
if num == 5:
    print('Pattern is 5')
```

## Indentation

- Use 4 or 2 spaces for indenting, not tabs.
- The other indent sizes are prohibited.

**Good:**
```java
if (num == 5)
    print('Number is 5');
```

**Bad:**
```python
if (num == 5)
      print('Number is 5');
```

- A case label should not be indented. The case statement is indented.

**Good:**
```java
switch (condition) {
case fooCondition:
case barCondition:
    i++;
    break;
default:
    i--;
}
```

**Bad:**
```java
switch (condition) {
    case fooCondition:
    case barCondition:
        i++;
        break;
    default:
        i--;
}
```

- Boolean expressions at the same nesting the level that spans multiple lines should have its operators on the left side of the line instead of the right side.

**Good**
```java
return attribute.name() == srcAttr
    || attribute.name() == lowsrcAttr
    || (attribute.name() == usemapAttr && attribute.value().string()[0] != '#');
```

**Bad**
```java
return attribute.name() == srcAttr ||
    attribute.name() == lowsrcAttr ||
    (attribute.name() == usemapAttr && attr->value().string()[0] != '#');
```

## Spacing

- Do not place spaces around unary operators

**Good:**
```java
i++;
```

**Bad:**
```java
i ++;
```

- Do not place spaces before comma and semicolon, colon

**Good:**
```python
result = 0
 
while(result < 3):
    print(result)
    result += 1
```

**Bad:**
```python
result = 0
 
while(result < 3) :
    print(result)
    result += 1   
```

[>> Back to HOME](https://github.com/mata-elang-stable/developersguide/wiki)
