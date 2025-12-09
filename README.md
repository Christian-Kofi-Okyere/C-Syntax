# CS333 - Project 3 - README
### Christian Okyere
### 10/17/2024

***Google Sites Report: https://sites.google.com/colby.edu/christiancs333/home ***

## Directory Layout:
```
Project3_cokyer26/
|__/main_tasks/
|  |
|  ├── cstk.c
|  ├── cstk.h
|  ├── cstk2.c
|  ├── cstk2.h
|  ├── cstktest.c
|  ├── cstktest2.c
|  ├── task1.cs
|  ├── task2.cs
|  ├── task3.cs
|  ├── task4.cs
|  ├── task5.cs
|  ├── toDraw.c
|  ├── toDraw2.c

|__/extensions/
|  |
|  ├── cstkextension.c
|  ├── cstkextension.h
|  ├── cstkextensiontest.c
|  ├── extension1.cs
|  ├── extension2.cs
|  ├── extension3.cs
|  ├── extension4.cs
|  ├── extension5.cs

|__/images/
|  |
|  ├── cstktest.png
|  ├── Drawing for toDraw.jpeg
|  ├── Drawing for toDraw2.jpeg
|  ├── Memory for toDraw.png
|  ├── Memory for toDraw2.png
|  ├── task1.png
|  ├── task2.png
|  ├── task3.png
|  ├── task4.png
|  ├── task5.png
|  ├── extension1.png
|  ├── extension2.png
|  ├── extension3.png
|  ├── extension4.png
|  ├── extension5.png

|__/recording/
|  |
|  ├── stk_destroy.mov

├── README.md
```

## OS and C compiler
OS: macOS Sequoia version 15.0.1
C compiler: Apple clang version 16.0.0 (clang-1600.0.26.3)



<!-- include how to compile your program, 
how to run your program, 
the program output (a screenshot).  -->

## Part I : C Syntax

### Task 1
**Task:** Created a cstk.h file. The .h file should contain the necessary structures and the declarations of the basic functions of a stack.


### Task 2
**Task:**  Created a cstk.c file. This file contains the implementation of the basic functions declared in the cstk.h file.

 
### Task 3
**Compile:** gcc -o cstktest cstktest.c cstk.c
**Run:** ./cstktest
**Output:** ![images/cstktest.png](images/cstktest.png)


### Task 4
<!-- NB: Run this after uncommenting code in the test file -->
**Compile:** gcc -o cstktest cstktest.c cstk.c
**Run:** ./cstktest
**Output:** [recording/stk_destroy.mov](recording/stk_destroy.mov)


### Task 5
**Compile:** gcc -o toDraw toDraw.c cstk.c
**Run:** ./toDraw
**Output 1 - After compilation:** ![images/Memory for toDraw.png](<images/Memory for toDraw.png>)
**Output 2 - Drawing:** ![images/Drawing for toDraw.jpeg](<images/Drawing for toDraw.jpeg>)


### Task 6
**Compile:** gcc -o toDraw2 toDraw2.c cstk2.c
**Run:** ./toDraw2
**Output 1 - After compilation:** ![images/Memory for toDraw2.png](<images/Memory for toDraw2.png>)
**Output 2 - Drawing:** ![images/Drawing for toDraw2.jpeg](<images/Drawing for toDraw2.jpeg>)



## Part II - Syntax of C#
 
### Task 1
**Compile:** csc task1.cs
**Run:** mono task1.exe
**Output:** ![images/task1.png](images/task1.png)

 
### Task 2
**Compile:** csc task2.cs
**Run:** mono task2.exe
**Output:** ![images/task2.png](images/task2.png)

 
### Task 3
**Compile:** csc task3.cs
**Run:** mono task3.exe
**Output:** ![images/task3.png](images/task3.png)

 
### Task 4
**Compile:** csc task4.cs
**Run:** mono task4.exe
**Output:** ![images/task4.png](images/task4.png)

 
### Task 5
**Compile:** csc task5.cs
**Run:** mono task5.exe
**Output:** ![images/task5.png](images/task5.png)



## Extensions

### Extension 1
**Description** Example of built-in binary search in C#, and how it's used (Suggested Extension #4)
**Compile:** csc extension1.cs
**Run:** mono extension1.exe
**Output:** ![images/extension1.png](images/extension1.png)


### Extension 2
**Description** Implemented the get and set in C# in order to add logic to property access. Additionally, auto-implemented properties to simplify declaration of properties(Suggested Extension #2)
**Compile:** csc extension2.cs
**Run:** mono extension2.exe
**Output:** ![images/extension2.png](images/extension2.png)

### Extension 3
**Description** Made a compileble and runnable Haiku in C# (Suggested Extension #6)
**Compile:** csc extension3.cs
**Run:** mono extension3.exe
**Output:** ![images/extension3.png](images/extension3.png)


### Extension 4
**Description** Demonstated whether functions are of basic type in C# (Suggested Extension #7)
**Compile:** csc extension4.cs
**Run:** mono extension4.exe
**Output:** ![images/extension4.png](images/extension4.png)


### Extension 5
**Description** Determined varibale lifetime in C# (Suggested Extension #8)
**Compile:** csc extension5.cs
**Run:** mono extension5.exe
**Output:** ![images/extension5.png](images/extension5.png)


### Extension 6
**Description** Made the stack more robust so that it can handle overflow errors, or expand automatically as needed (Suggested Extension #9)
**Compile:** gcc -o cstkextension cstkextension.c cstkextensiontest.c 
**Run:** ./cstkextension
**Output:** ![images/extension6.png](images/extension6.png)



**PS: I Worked alone on these projects**