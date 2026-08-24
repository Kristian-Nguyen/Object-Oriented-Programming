# Week 1 C++ Review

This file summarizes the main material from Week 1 so you can keep it in your GitHub Codespace and review it later.

---

## 1. What is C++?

C++ is a **high-level, general-purpose programming language** that extends the C programming language.

It supports multiple programming styles:

- Procedural programming
- Object-oriented programming
- Generic programming with templates

C++ is commonly used for:

- System software
- Game development
- Embedded systems
- High-performance applications

C++ gives programmers both:
- High-level programming features
- Low-level control over memory and hardware

---

## 2. C vs. C++

### Similarities

C and C++ share:

- Similar syntax
- Loops
- Conditionals
- Functions
- Operators
- Primitive types like:
  - `int`
  - `char`
  - `float`
  - `double`

### Differences

| C | C++ |
|---|---|
| Function-driven | Object-driven |
| Does not support OOP features like inheritance/polymorphism/encapsulation | Supports inheritance, polymorphism, and encapsulation |
| `.c` files | `.cpp` files |
| Common header: `stdio.h` | Common header: `iostream` |
| No namespace feature | Supports namespaces |
| No exception handling | Supports exception handling |
| Pointers | Pointers and references |

---

## 3. Compiled vs. Interpreted Languages

### Compiled Languages

A compiler converts source code into machine code before the program runs.

Examples from lecture:

- C
- Go
- Rust

C++ is also compiled.

Basic idea:

```text
C++ source code
      ↓
Compiler
      ↓
Machine/executable code
      ↓
Program runs
```

### Interpreted Languages

An interpreter executes code during runtime.

Examples:

- Python
- JavaScript

### Mixed Languages

Use both compilation and interpretation.

Example:

- Java

---

# 4. GitHub Codespaces / Unix Commands

These commands are important.

## Create a folder

```bash
mkdir folder_name
```

Example:

```bash
mkdir bmi
```

---

## Enter a folder

```bash
cd folder_name
```

Example:

```bash
cd bmi
```

---

## Create/open a file

```bash
code file_name
```

Example:

```bash
code bmi.cpp
```

---

## List files in the current folder

```bash
ls
```

---

## Show your current directory

```bash
pwd
```

---

## Clear the terminal

```bash
clear
```

---

## Compile C++ code

```bash
g++ file.cpp
```

Example:

```bash
g++ bmi.cpp
```

By default, this usually creates an executable called:

```text
a.out
```

---

## Run the program

```bash
./a.out
```

---

## Full workflow example

```bash
mkdir bmi
cd bmi
code bmi.cpp
g++ bmi.cpp
./a.out
```

Think:

```text
create folder
→ enter folder
→ create code file
→ compile
→ run
```

---

# 5. Basic C++ Program Structure

```cpp
#include <iostream>
using namespace std;

int main()
{
    cout << "Hello World" << endl;

    return 0;
}
```

---

## `#include <iostream>`

```cpp
#include <iostream>
```

This is a **preprocessor directive**.

It includes the `iostream` library so the program can use console input/output tools such as:

- `cout`
- `cin`
- `endl`

---

## `using namespace std;`

```cpp
using namespace std;
```

This lets you use things from the standard namespace without writing `std::` every time.

Without it:

```cpp
std::cout << "Hello";
```

With it:

```cpp
cout << "Hello";
```

---

## `int main()`

```cpp
int main()
{
}
```

`main()` is where program execution begins.

---

## Braces `{ }`

Braces mark a block of code.

```cpp
{
    // statements
}
```

---

## Semicolon `;`

A semicolon normally marks the end of a statement.

```cpp
cout << "Hello";
```

Forgetting a semicolon is a common syntax error.

---

# 6. Console Output with `cout`

```cpp
cout << "Hello World";
```

`cout` displays output in the terminal.

---

## Stream insertion operator

```cpp
<<
```

The `<<` symbol is the **stream insertion operator**.

Example:

```cpp
cout << "Hello";
```

Think:

```text
send "Hello" to cout
```

---

## `endl`

```cpp
cout << "Hello" << endl;
```

`endl` moves output to a new line.

Example:

```cpp
cout << "Object Oriented Programming" << endl;
cout << "Programming is Fun!" << endl;
cout << "C++ Programming" << endl;
```

Output:

```text
Object Oriented Programming
Programming is Fun!
C++ Programming
```

---

# 7. Namespaces

Namespaces organize code and help avoid naming conflicts.

Example:

```cpp
std::cout
```

Parts:

```text
std   → namespace
::    → scope resolution operator
cout  → item inside the namespace
```

The operator:

```cpp
::
```

is called the **scope resolution operator**.

Namespaces can group:

- Variables
- Functions
- Classes

They help prevent name collisions in larger programs.

---

# 8. Important Special Characters

| Symbol | Meaning |
|---|---|
| `#` | Used for preprocessor directives |
| `< >` | Used around library names |
| `( )` | Used with functions |
| `{ }` | Marks a code block |
| `//` | Single-line comment |
| `<<` | Output / stream insertion |
| `>>` | Input / stream extraction |
| `" "` | String |
| `;` | Ends a statement |
| `::` | Scope resolution |

---

# 9. Comments

Comments help document your code.

```cpp
// This is a comment
```

Example:

```cpp
// Calculate the area
double area = radius * radius * 3.14159;
```

Good programming style includes:

- Comments
- Proper indentation
- Consistent spacing
- Readable variable names

---

# 10. Identifiers

An **identifier** is the name of something you create in a program.

Examples:

- Variable
- Function
- Class
- Object

Valid:

```cpp
score
player1
total_score
Area
```

Rules:

- Can contain letters
- Can contain digits
- Can contain underscores
- Cannot begin with a digit
- Cannot be a reserved C++ keyword

Invalid:

```cpp
1score
```

C++ is **case-sensitive**.

These are different:

```cpp
area
Area
AREA
```

---

# 11. Variables

Variables store values that may change.

Example:

```cpp
int count;
```

You can also initialize a variable immediately:

```cpp
double radius = 11.2;
```

Alternative C++ syntax:

```cpp
int i(1);
int j(2);
```

Equivalent to:

```cpp
int i = 1;
int j = 2;
```

---

# 12. Common Data Types

## Integer

```cpp
int age = 20;
```

Used for whole numbers.

Examples:

```text
42
-7
0
```

---

## Double

```cpp
double price = 19.99;
```

Used for decimal numbers.

---

## Character

```cpp
char letter = 'A';
```

A `char` stores one character.

Use **single quotes**:

```cpp
'A'
```

---

## String

```cpp
string name = "Kristian";
```

A string stores multiple characters.

Use **double quotes**:

```cpp
"Kristian"
```

You may need:

```cpp
#include <string>
```

---

## Boolean

```cpp
bool passed = true;
```

A `bool` stores:

```cpp
true
false
```

---

# 13. `char` vs. `string`

Character:

```cpp
char grade = 'A';
```

String:

```cpp
string gradeMessage = "A";
```

Remember:

```text
'A'       → char
"Hello"   → string
```

---

# 14. Arithmetic and Operator Precedence

C++ evaluates mathematical expressions using normal arithmetic precedence.

Example:

```cpp
(4 - (6 / 2 + 4) * 3 + 5 / 1)
```

Parentheses are evaluated first.

---

# 15. Integer Division

This is extremely important.

```cpp
7 / 2
```

Result:

```text
3
```

Because both values are integers.

But:

```cpp
7.0 / 2
```

Result:

```text
3.5
```

because one operand is floating-point.

Another example:

```cpp
double result = 7 / 2;
```

The integer division happens first, so `result` becomes approximately:

```text
3.0
```

To get `3.5`:

```cpp
double result = 7.0 / 2;
```

---

# 16. Numeric Type Conversion

C++ can convert between numeric types.

Example:

```cpp
int i = 34.7;
```

`i` becomes:

```text
34
```

The decimal portion is removed.

Example:

```cpp
double f = 34;
```

`f` stores the value as a floating-point number.

Conceptually:

```text
34.0
```

---

# 17. Console Input with `cin`

Use `cin` to read input from the keyboard.

```cpp
int age;
cin >> age;
```

The operator:

```cpp
>>
```

is the **stream extraction operator**.

Think:

```text
keyboard
   ↓
 cin
   ↓
variable
```

---

## Multiple inputs

```cpp
double width;
double height;

cin >> width >> height;
```

---

# 18. Input → Process → Output

Many basic programs follow this pattern.

## Input

```cpp
cin >> radius;
```

## Process

```cpp
double area = radius * radius * 3.14159;
```

## Output

```cpp
cout << area << endl;
```

Full example:

```cpp
#include <iostream>
using namespace std;

int main()
{
    double radius;

    cout << "Enter a radius: ";
    cin >> radius;

    double area = radius * radius * 3.14159;

    cout << "The area is " << area << endl;

    return 0;
}
```

---

# 19. Strings

Example:

```cpp
#include <iostream>
#include <string>
using namespace std;

int main()
{
    string message = "Programming is fun";

    cout << message << endl;

    return 0;
}
```

---

## String length

```cpp
string message = "ABCD";

cout << message.length();
```

Output:

```text
4
```

You can also use:

```cpp
message.size()
```

---

## Access a character

```cpp
message.at(0)
```

If:

```cpp
string message = "ABCD";
```

then:

```cpp
message.at(0)
```

returns:

```text
A
```

Indexes start at:

```text
0
```

So:

```text
A B C D
0 1 2 3
```

---

# 20. Reading Strings with `getline()`

`getline()` can read a full line of text.

```cpp
string city;

cout << "Enter a city: ";
getline(cin, city);
```

This is useful when the input contains spaces.

Example input:

```text
New York City
```

---

# 21. String Concatenation

C++ uses `+` to combine strings.

```cpp
string first = "Hello ";
string second = "World";

string result = first + second;
```

Result:

```text
Hello World
```

---

# 22. Comparing Strings

Strings can be compared using:

```cpp
==
!=
<
<=
>
>=
```

Example:

```cpp
string s1 = "ABC";
string s2 = "ABE";

cout << (s1 == s2) << endl;
cout << (s1 < s2) << endl;
```

Strings are compared character-by-character from left to right.

---

# 23. Character Comparison

Characters can also be compared.

Example:

```cpp
'a' < 'b'
```

This is true because their character codes are compared.

Similarly:

```cpp
'A' < 'a'
```

because uppercase and lowercase characters have different character codes.

---

# 24. Programming Errors

There are three major error categories from Week 1.

---

## Syntax / Compile Errors

The compiler detects these.

Examples:

- Missing semicolon
- Missing brace
- Missing quotation mark
- Misspelled keyword or name

Example:

```cpp
cout << "Hello"
```

Problem:

```text
missing ;
```

---

## Runtime Errors

The program compiles but fails while running.

Examples:

- Invalid input
- Division by zero

---

## Logic Errors

The program runs, but produces the wrong result.

Example:

```cpp
double area = length + width;
```

when you intended:

```cpp
double area = length * width;
```

These can be harder to find because the program may not crash.

---

# 25. Common Errors to Watch For

From lecture:

- Undeclared variables
- Uninitialized variables
- Unused variables
- Integer overflow
- Round-off errors
- Unintended integer division
- Forgetting header files

---

# 26. Very Important Week 1 Cheat Sheet

Memorize these:

```text
cout <<       output
cin >>        input
<<            stream insertion
>>            stream extraction
::            scope resolution
;             ends a statement
//            comment
.cpp          C++ file
g++ file.cpp  compile
./a.out       run
```

---

# 27. Basic Template to Remember

```cpp
#include <iostream>
using namespace std;

int main()
{
    // Declare variables

    // Get input
    cin >> variable;

    // Process / calculate

    // Display output
    cout << variable << endl;

    return 0;
}
```

---

# 28. Quick Self-Test

Try answering these without looking above.

### Question 1
What command creates a directory?

<details>
<summary>Answer</summary>

```bash
mkdir
```

</details>

### Question 2
What command changes directories?

<details>
<summary>Answer</summary>

```bash
cd
```

</details>

### Question 3
What command shows the current directory?

<details>
<summary>Answer</summary>

```bash
pwd
```

</details>

### Question 4
What command lists the files in the current directory?

<details>
<summary>Answer</summary>

```bash
ls
```

</details>

### Question 5
How do you compile `main.cpp`?

<details>
<summary>Answer</summary>

```bash
g++ main.cpp
```

</details>

### Question 6
How do you run the default compiled program?

<details>
<summary>Answer</summary>

```bash
./a.out
```

</details>

### Question 7
What does `cout` do?

<details>
<summary>Answer</summary>

Outputs information to the console.

</details>

### Question 8
What does `cin` do?

<details>
<summary>Answer</summary>

Reads input from the keyboard.

</details>

### Question 9
What is the result of this?

```cpp
7 / 2
```

<details>
<summary>Answer</summary>

```text
3
```

</details>

### Question 10
What is the result of this?

```cpp
7.0 / 2
```

<details>
<summary>Answer</summary>

```text
3.5
```

</details>

### Question 11
What type stores a single character?

<details>
<summary>Answer</summary>

```cpp
char
```

</details>

### Question 12
What type stores text?

<details>
<summary>Answer</summary>

```cpp
string
```

</details>

### Question 13
What are the three main programming error types?

<details>
<summary>Answer</summary>

1. Syntax / compile error
2. Runtime error
3. Logic error

</details>

---

# 29. Practice Program

Try writing this yourself before looking at the answer:

> Ask the user for their name and age, then print both.

Example:

```text
Enter your name: Kristian
Enter your age: 20

Hello Kristian!
You are 20 years old.
```

Possible solution:

```cpp
#include <iostream>
#include <string>
using namespace std;

int main()
{
    string name;
    int age;

    cout << "Enter your name: ";
    getline(cin, name);

    cout << "Enter your age: ";
    cin >> age;

    cout << endl;
    cout << "Hello " << name << "!" << endl;
    cout << "You are " << age << " years old." << endl;

    return 0;
}
```

---

# Week 1 Summary

The biggest ideas to remember are:

1. C++ code is stored in `.cpp` files.
2. `g++` compiles your program.
3. `./a.out` runs it.
4. `cout` outputs information.
5. `cin` reads information.
6. Variables have specific data types.
7. `int` and `double` behave differently during division.
8. Strings store text and chars store single characters.
9. Namespaces prevent naming conflicts.
10. Errors can be syntax, runtime, or logic errors.

If those concepts feel comfortable, you have the foundation needed to move into Week 2.
