
1. What do you mean by Arrays?

Definition:
An array is a collection of variables of the same data type stored in contiguous memory locations.
It allows you to store multiple values under a single variable name.

Example & Declaration:

#include <stdio.h>

int main() {
    int marks[5] = {85, 90, 78, 92, 88}; // declaration and initialization of array
    printf("First element = %d", marks[0]);
    return 0;
}

👉 Here, marks is an array of 5 integers.


---

2. What do you mean by Functions?

Definition:
A function is a block of code that performs a specific task and can be reused in the program.

Types of Functions:

1. Library functions – Predefined in C (like printf(), scanf(), etc.)


2. User-defined functions – Created by the user.



Examples:

👉 Library Function Example:

#include <stdio.h>

int main() {
    printf("Hello, World!"); // library function
    return 0;
}

👉 User-defined Function Example:

#include <stdio.h>

void greet() {  // user-defined function
    printf("Hello from user-defined function!");
}

int main() {
    greet();
    return 0;
}


---

3. What do you mean by Pointers?

Definition:
A pointer is a variable that stores the memory address of another variable.

Example of Pointer Initialization:

#include <stdio.h>

int main() {
    int a = 10;
    int *ptr;     // declaration of pointer
    ptr = &a;     // initialization with address of variable 'a'
    
    printf("Value of a = %d\n", a);
    printf("Address of a = %p\n", ptr);
    printf("Value at pointer ptr = %d", *ptr);
    return 0;
}


---

4. What are the Types of Arrays?

Types:

1. One-Dimensional (1D) Array


2. Two-Dimensional (2D) Array



Example of 1D Array:

#include <stdio.h>

int main() {
    int numbers[5] = {1, 2, 3, 4, 5};
    printf("Third element = %d", numbers[2]);
    return 0;
}

Example of 2D Array:

#include <stdio.h>

int main() {
    int matrix[2][3] = {{1, 2, 3}, {4, 5, 6}};
    printf("Element at [1][2] = %d", matrix[1][2]);
    return 0;
}


---

5. Explain the Types of Operators in Code

Types of Operators in C:

1. Arithmetic Operators – + - * / %


2. Relational Operators – == != > < >= <=


3. Logical Operators – && || !


4. Assignment Operators – = += -= *= /=


5. Increment/Decrement Operators – ++ --


6. Conditional (Ternary) Operator – ? :



Example Code:

#include <stdio.h>

int main() {
    int a = 10, b = 5;

    // Arithmetic
    printf("Addition: %d\n", a + b);

    // Relational
    printf("a > b: %d\n", a > b);

    // Logical
    printf("Logical AND: %d\n", (a > 5) && (b < 10));

    // Assignment
    a += 2;
    printf("After assignment: %d\n", a);

    // Increment
    a++;
    printf("After increment: %d\n", a);

    // Ternary
    int max = (a > b) ? a : b;
    printf("Max value: %d\n", max);

    return 0;
}


---# C-Programming-Assignment-.
