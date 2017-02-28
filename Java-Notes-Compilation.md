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