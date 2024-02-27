Conditional Statements in Python

<br>
</br>

Python offers a special type of instruction called conditional statements or conditional instructions. These statements allow you to execute different code blocks based on certain conditions. Let’s break it down:

<br>
</br>

Basic Conditional Statement: The most straightforward form is the if statement: 
<br>
</br>

Python
 if true_or_not: 
 do_this_if_true

<br>
</br>

Note that an indented instruction or a set of instructions is required after the colon.

<br>
</br>

Indentation Rules:
Python uses indentation to define code blocks. You can achieve indentation in two ways:

<br>
</br>

Insert a consistent number of spaces (usually four spaces).
Use the tab character.
Ensure that all lines within the same indentation level look exactly the same. Avoid mixing tabs and spaces.
Python 3 does not allow mixing spaces and tabs for indentation.

Elif (Else If):
The elif command is used to check multiple conditions. It stops when the first true statement is found.
It’s an alternative to the traditional else if construct.

Loop Concepts
Loop Body: An instruction or a set of instructions executed inside a loop is called the loop’s body. For example, in a while loop, the code inside the loop is the body.
<br>
</br>

Infinite Loops: An infinite loop (or endless loop) is a sequence of instructions that repeats indefinitely. Be cautious when writing loops to avoid unintended infinite loops.

<br>
</br>

Continue Statement: The continue statement allows you to skip the current block and move to the next iteration of the loop without executing the remaining statements inside the loop.

<br>
</br>

Operators in Python
Abbreviation Operators: Python provides shorthand operators known as op=. For example, x += 5 is equivalent to x = x + 5.
<br>
</br>

Bitwise Operators: These operators manipulate single bits of data:
<br>
</br>

& (bitwise AND)
<br>
</br>

(bitwise OR)

<br>
</br>

^ (bitwise XOR)

<br>
</br>

~ (bitwise NOT)

<br>
</br>

<< (left shift)

<br>
</br>



Bit Mask
A bit mask is data used for bitwise operations, particularly in bit fields.
It involves manipulating multiple bits within a byte, nibble, word, etc.
A bit can be set either on (1) or off (0) using a mask.
You can also invert a bit from on to off (or vice versa) in a single bitwise operation.

<br>
</br>

Variables and Scalars
Some variables are sometimes called scalars, drawing an analogy with mathematics.
Scalars represent single values (such as integers, floats, or characters) rather than collections (like lists or arrays).

<br>
</br>
len Command in Python
The len command takes a list name as an argument and returns the number of elements stored inside the list.
The name “len” comes from the concept of length used in lists.

<br>
</br>

API (Application Programming Interface)
An API stands for Application Interface.
It defines how different software components should interact with each other.
APIs allow programs to communicate and exchange data, enabling integration between different systems.

<br>
</br>

Sorting Methods
Sorting is a fundamental operation in computer science.
One common sorting method is the bubble sort, where adjacent elements are compared and swapped if they are in the wrong order.
There are more efficient sorting algorithms like quicksort, mergesort, and heapsort.

<br>
</br>

Slicing in Python
The slice command allows you to create either a brand new copy of a list or extract specific parts of a list.
You can use slicing to:
Create a new list with a subset of elements from an existing list.
Extract a portion of a list (a slice) based on indices.
Modify specific elements within a slice.

<br>
</br>

Deleting Elements
The del instruction in Python is not limited to deleting just one element at a time; it can also delete slices.
You can remove multiple elements or a range of elements using del.


<br>
</br>

Checking Existence in a List
To find out if something exists in a list, use the keywords in and not in. For example:
if item in my_list:
if value not in my_list:
Two-Dimensional Arrays (Board Variable)
The board variable is a concept used in Python.
It refers to a two-dimensional array, often called a matrix.
By analogy to algebraic terms, a board variable represents a grid of values with rows and columns.


<br>
</br>
List Comprehension
A list comprehension is a concise and elegant way to create new lists from existing ones.
It allows you to generate a new list by applying an expression to each element of an existing list.
Syntax: [expression for item in original list if condition]



