
```markdown
# Multiplication Table Generator

A simple Java console application that generates and prints the multiplication table for a number entered by the user.

## Description

This program prompts the user to enter an integer and then prints the multiplication table for that number from **1 to 10**.

It demonstrates basic Java concepts including:
- User input using `Scanner`
- Loops (`for` loop)
- Basic arithmetic operations
- Console output formatting

## How It Works

1. The program asks the user to enter a number.
2. It reads the number using the `Scanner` class.
3. A `for` loop runs from 1 to 10.
4. Each iteration multiplies the input number by the loop counter.
5. The formatted multiplication result is printed to the console.

Example output format:

```

Enter a number to print its multiplication table
5
Multiplication Table for 5:
5 x 1 = 5
5 x 2 = 10
5 x 3 = 15
5 x 4 = 20
5 x 5 = 25
5 x 6 = 30
5 x 7 = 35
5 x 8 = 40
5 x 9 = 45
5 x 10 = 50

```

## Technologies Used

- Java
- `java.util.Scanner`

## Project Structure

```

day5/
└── MultiplicationTableGenerator.java

````

## How to Run

### 1. Compile the Program
```bash
javac day5/MultiplicationTableGenerator.java
````

### 2. Run the Program

```bash
java day5.MultiplicationTableGenerator
```

### 3. Enter a Number

The program will prompt you to input a number and then display its multiplication table.

## Example

Input:

```
7
```

Output:

```
Multiplication Table for 7:
7 x 1 = 7
7 x 2 = 14
...
7 x 10 = 70
```

## Learning Purpose

This project is useful for beginners learning:

* Java syntax
* Input handling
* Loop control structures
* Simple program structure


```
