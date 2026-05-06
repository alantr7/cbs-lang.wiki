### Main function
Main function is called as soon as the program starts.
```java
int main() {
}
```
<hr />

### Variables
Variables can be declared with `type name = value;`. Variables are statically typed. They can also be declared without a value. Variables can be declared outside a function too, which makes them accessible from all functions.
```java
string name = "Alan";

int main() {
    string greeting = "Hello ";
    string sentence = greeting + name;
}
```
<hr />

### If statements
Expressions must be surrounded by parentheses.
You can use `&&`, `||` and `!` operators.
If the expression is false, the `else`/`else if` block will be executed if present.
```java
import bot;
int main() {
    string foo = "bar"
    if (foo == "bar") {
        bot.chat("foo is bar");
    } else {
        bot.chat("foo is not bar");
    }
}
```
<hr />

### Arrays
Arrays can be declared with `type name[size]`.

By default, all elements in the array are initialized and will have their default value, for example if it's an array of integers, their values will be 0, or empty strings for string arrays.
```java
int numbers[8];
```

To access, or set an element in an array, use the square brackets.

```java
numbers[0] = 5;
bot.chat(numbers[0]);
```
<hr />

### Structs (Work in progress)
Structs are a datatype that can store multiple values. They are defined using `struct` keyword.
Properties of the record are defined in the parentheses. Properties are read-only.

Structs must be defined outside a function, so in the root of a module.
```c
struct Location(int x, int y, int z);
```

To create an instance of a struct, declare it like a regular variable.
```java
Location location;
```
To access a property of a record, use the dot operator.
```java
int x = location.x;
int z = location.z
```
<hr />

### Importing modules
You can import modules using the `import` keyword. To see all the modules available by default, please read this: [Standard Modules](https://github.com/alantr7/codebots/wiki/Standard-Modules)

```java
import bot;

int main() {
    bot.chat("Moving forward.");
    bot.move("forward");
}
```
<hr />