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
```java
num = 2;
num = num + a;
if (num == 5) {
    print('Number is 5');
}
```

**Bad:**
```java
num = 2;
num = num + a;
if (num == 5) {
    print('Number is 5');
}
```

## Comments

- Comments must be added for understandable reasons in every statement context.

**Good:**
```java
# Show the number to check the pattern 
num = 2;
num = num + a;
if (num == 5) {
    print('Pattern is 5');
}
```

**Bad:**
```java
# Add num to a, print Number of num
num = 2;
num = num + a;
if (num == 5) {
    print('Pattern is 5');
}
```

## Indentation

- Use 4 or 2 spaces for indenting, not tabs.
- The other indent sizes are prohibited.

**Good:**
```java
if (num == 5) {
    print('Number is 5');
}
```

**Bad:**
```python
if (num == 5) {
      print('Number is 5');
}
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

[>> Back to HOME](https://github.com/mata-elang-stable/developersguide/wiki)
