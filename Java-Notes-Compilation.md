## What's Java?
1. Programming Language(DataType, Arrays,etc)
2. Runtime Environment(JRE / Java SE)

## Class
A blueprint defining the characteristics and behaviors of an object of that class type. Class names should be written in CamelCase, starting with a capital letter.

## Class Constructor
Creates an instance of a class (i.e.: calling the Dog constructor creates an instance of Dog). A class can have one or more constructors that build different versions of the same type of object. A constructor with no parameters is called a default constructor;

## Method
A sort of named procedure associated with a class that performs a predefined action.
Most classes will have methods called getters and setters that get (return) or set the values of its instance variables. 

## Data Structures
A way of organizing data that enables efficient storage, retrieval, and use.

## Arrays
A type of data structure that stores elements of the same type (generally). It's important to note that you'll often see arrays referred to as A in documentation, but the variable names you use when coding should be descriptive and begin with lowercase letters.
You can think of an array, A , of size n as a contiguous block of cells sequentially indexed from 0 to n-1 which serve as containers for elements of the array's declared data type. To store an element, A , A[i] in some index  of array , use the syntax A[i] and treat it as you would any other variable (i.e., A[i] = value;).

## Maps
Map is an interface that provides a blueprint for data structures that take  pairs and map keys to their associated values (it's important to note that both the  and the  must be Objects and not primitives). The implementation is done by implementing classes such as HashMap or LinkedHashMap. Consider the following code:

## Recursion
This is an algorithmic concept that involves splitting a problem into two parts: a base case and a recursive case. The problem is divided into smaller subproblems which are then solved recursively until such time as they are small enough and meet some base case; once the base case is met, the solutions for each subproblem are combined and their result is the answer to the entire problem.
If the base case is not met, the function's recursive case calls the function again with modified values. The code must be structured in such a way that the base case is reachable after some number of iterations, meaning that each subsequent modified value should bring you closer and closer to the base case; otherwise, you'll be stuck in the dreaded infinite loop!

## Radix (Base)

The number of digits that can be used to represent a number in a positional number system. The decimal number system (base-10) has 10 digits (0,1,2,3,4,5,6,7,8,9); the binary (base-2) number system has 2 digits (0, 1).
We think in terms of base-10, because the decimal number system is the only one many people need in everyday life. For situations where there is a need to specify a number's radix, number `n` having radix `r` should be written as (n)r.

Binary to Decimal Conversion


## Input and OutPut with Streams and Files

Streams is an ordered sequence of data.
* They provide a common I/O model
* Abstracts details of underlying source destination
* Streams types are unidirectional

### Streams Overview - Streams are broken in two categories
* Byte streams
    * Interact as binary data
* Text Streams
    * Interact as Unicode characters

### Reading from Stream
* Reading from InputStream class
* REading from Reader class




> From Sources as: Hacker Rank, PluralSight, StackOverflow , etc.