If Python is interpreted, what are .pyc files?
https://stackoverflow.com/questions/2998215/if-python-is-interpreted-what-are-pyc-files

There is no such thing as an interpreted language. Whether an interpreter or a compiler is used is purely a trait of the implementation and has absolutely nothing whatsoever to do with the language.
Every language can be implemented by either an interpreter or a compiler. The vast majority of languages have at least one implementation of each type. (For example, there are interpreters for C and C++ and there are compilers for JavaScript, PHP, Perl, Python and Ruby.) Besides, the majority of modern language implementations actually combine both an interpreter and a compiler (or even multiple compilers).
A language is just a set of abstract mathematical rules. An interpreter is one of several concrete implementation strategies for a language. Those two live on completely different abstraction levels. If English were a typed language, the term "interpreted language" would be a type error. The statement "Python is an interpreted language" is not just false (because being false would imply that the statement even makes sense, even if it is wrong), it just plain doesn't make sense, because a language can never be defined as "interpreted."
In particular, if you look at the currently existing Python implementations, these are the implementation strategies they are using:
IronPython: compiles to DLR trees which the DLR then compiles to CIL bytecode. What happens to the CIL bytecode depends upon which CLI VES you are running on, but Microsoft .NET, GNU Portable.NET and Novell Mono will eventually compile it to native machine code.
Jython: interprets Python sourcecode until it identifies the hot code paths, which it then compiles to JVML bytecode. What happens to the JVML bytecode depends upon which JVM you are running on. Maxine will directly compile it to un-optimized native code until it identifies the hot code paths, which it then recompiles to optimized native code. HotSpot will first interpret the JVML bytecode and then eventually compile the hot code paths to optimized machine code.
PyPy: compiles to PyPy bytecode, which then gets interpreted by the PyPy VM until it identifies the hot code paths which it then compiles into native code, JVML bytecode or CIL bytecode depending on which platform you are running on.
CPython: compiles to CPython bytecode which it then interprets.
Stackless Python: compiles to CPython bytecode which it then interprets.
Unladen Swallow: compiles to CPython bytecode which it then interprets until it identifies the hot code paths which it then compiles to LLVM IR which the LLVM compiler then compiles to native machine code.
Cython: compiles Python code to portable C code, which is then compiled with a standard C compiler
Nuitka: compiles Python code to machine-dependent C++ code, which is then compiled with a standard C compiler
You might notice that every single one of the implementations in that list (plus some others I didn't mention, like tinypy, Shedskin or Psyco) has a compiler. In fact, as far as I know, there is currently no Python implementation which is purely interpreted, there is no such implementation planned and there never has been such an implementation.
Not only does the term "interpreted language" not make sense, even if you interpret it as meaning "language with interpreted implementation", it is clearly not true. Whoever told you that, obviously doesn't know what he is talking about.
In particular, the .pyc files you are seeing are cached bytecode files produced by CPython, Stackless Python or Unladen Swallow.


Everything is object in Python

Main function:
if __name__ == '__main__':

Blocks like (if else) doesn’t define scope of variable in python. Functions define scope of variable


#call by value : where object id changes if you assign another value (String, Integer object are immutable)
#call by reference: where object id remain same even if you assign another value but object reference don't change
# list object are mutable

#if __name__ == "__main__": #use it if you run python file from command line

The above is also true for mutable types (like list, dict, etc.) just as it is true for immutable types (like int, string, tuple, etc.)

An array is a data structure that stores values of same data type. In Python, this is the main difference between arrays and lists.

arrayIdentifierName = array(typecode, [Initializers])

# second method overriden the first method. This does not work like Java in Python
class Solution:
   def permutation(self, s):
       l = []
       return self.permuation(s, "", l)
 
   def permutation(self, s, prefix=None, l=None):
       if not s:
           return l.append(prefix)  # n! times this runs
 
       else:
           for i in range(len(s)):
               rem = s[0:i] + s[i + 1:]
               self.permuation(rem, prefix+s[i], l)
 
 
sol = Solution()
s = "ACE"
print(sol.permutation(s))
 
 


What is the difference between array and list in python?
Answer: list can store values of different data types, but array can only store values of same data types
What does & mean in python [Leetcode 1217. Play with Chips]
Answer : https://stackoverflow.com/questions/8556206/what-does-mean-in-python
How you will create a 2D list in python and then change the first element of first row? [Leetcode 1252. Cells with Odd Values in a Matrix]
Answer: https://www.geeksforgeeks.org/python-using-2d-arrays-lists-the-right-way/

Array:

Array/List slicing: (Leetcode 1260. Shift 2D Grid)
arr=[1,2,3,4,5,6,7,8,9]
For k=2 number of slicing
>>arr[:k]
>>[1,2]
>>arr[k:]
>>[3,4,5,6,7,8,9]
>>arr[-k:]
>>[9]
>>arr[:-k]
>>[1,2,3,4,5,6,7,8]
>>arr[::-k]
>>[9,7,5,3,1]

Array/List joining( Dynamic Array): (Leetcode 1260. Shift 2D Grid)

>>grid = [[1,2,3],[4,5,6],[7,8,9]]
>>nested=[]
>>for row in grid:
..	nested = nested + row
>>nested
>>[1,2,3,4,5,6,7,8,9]

Python scopes and the LEGB Rule:
The so-called LEGB Rule talks about the Python scopes. Its name is based on the different scopes, ordered by the
correspondent priorities:
Local → Enclosed → Global → Built-in.
Local: Variables not declared global or assigned in a function.
Enclosing: Variables defined in a function that is wrapped inside another function.
Global: Variables declared global, or assigned at the top-level of a file.
Built-in: Variables preassigned in the built-in names module.


Don't use tabs. It is discouraged by PEP8, the style guide for Python.
1. Set your editor to use 4 spaces for indentation.
2. Make a search and replace to replace all tabs with 4 spaces.
3. Make sure your editor is set to display tabs as 8 spaces, so that you can realize easily that error and fix it.
See this question if you want to learn more.

Is Python Platform Independent?

https://www.geeksforgeeks.org/difference-various-implementations-python/
https://wiki.python.org/moin/PythonImplementations
https://code-maven.com/slides/python-programming/platform-independent-code
https://www.quora.com/Is-python-platform-independent

Evaluating code

https://towardsdatascience.com/python-eval-built-in-function-601f87db191


Python two-dimensional array - changing an element

https://stackoverflow.com/questions/21036140/python-two-dimensional-array-changing-an-element?newreg=2624502ae0e143b095444247a77d739c

Any & All in Python
https://www.geeksforgeeks.org/any-all-in-python/

Inheritance and Polymorphism in Python
Lament difference: Both are same. If you do not change, just only use attributes and methods of parent class then it is Inheritance. If you customize and change the parent class attributes and methods, then it is Polymorphism

https://overiq.com/python-101/inheritance-and-polymorphism-in-python/

Operator Overloading in Python
https://overiq.com/python-101/operator-overloading-in-python/

filter() in python
https://www.geeksforgeeks.org/filter-in-python/

reduce() in Python
https://www.geeksforgeeks.org/reduce-in-python/


The modulo operation on negative numbers in Python
Leetcode 1010. Pairs of Songs With Total Durations Divisible by 60

https://stackoverflow.com/questions/3883004/the-modulo-operation-on-negative-numbers-in-python

class method vs static method in Python
https://www.geeksforgeeks.org/class-method-vs-static-method-python/

Counter, Greatest Common Divisor (GCD)
    	from math import gcd
    	from collections import Counter



Sorting a dictionary by value:
https://stackoverflow.com/questions/613183/how-do-i-sort-a-dictionary-by-value

Finding only words in a paragraph: Regular expression
https://www.guru99.com/python-regular-expressions-complete-tutorial.html



Efficient String Concatenation in Python
https://waymoot.org/home/python_string/

Difference between Function and Method:

By representation both are same.
If a function is defined inside a module only not in any class, then we name that function as function.

Class can also define functions of their own use and purposes. In that case, when a function is being defined inside a class, then to name it differently, that function is termed as method.

Module.py

Class Function_Inside_Class:
    Def __init__(self):
        Pass
    
    Def  method_defination(self,parameter):
        print(“I am also a function, but rename as method as I am inside a class”)

Def fuction_defination(parameter):
    print(“I am also a function, but I do not go by method as I am not inside any class”)


The use of __name__ == “__main__”
https://stackoverflow.com/questions/419163/what-does-if-name-main-do


Division:

Floor Division: The // operator (double slash) in Python can be used only
in the binary form, which also means division, but returning an integral result
of the standard arithmetic quotient of its operands: left operand divided by
right operand.

Prototype Example
// (int,int) -> int 3 // 5 returns the result 0
// (float,float) -> float 3.0 // 5.0 returns the result 0.0

In fact, writing x//y is a simpler way to write the equivalent math.floor(x/y),
which calls the math.floor function on the actual quotient of x divided by
Y.
See the example below. // operator calls math.floor() not int()
>>> -3//2
-2
>>> -3/2
-1.5
>>> int(-3//2)
-2
>>> int(-1.5)
-1

Modulo: The % operator in Python can be used only in the binary form, which
means remainder after the left operand divided by the right operand.

Prototype Example
% (int,int) -> int 8 % 3 returns the result 2
% (float,float) -> float 8.0 % 3.0 returns the result 2.0

In Python, the sign of the returned result is the same as the sign of the divisor
and the magnitude of the resulted result is always less than the divisor: so 17%5
returns a result of 2 because when 17 is divided by 5 the quotient is 3 and the
remainder is 2; but 17%-5 returns a result of -2 because the divisor is negative.
Mathematically a%b = a - b*(a//b) for both int and float operands. Most
uses of the % operator in programming have two positive operands.

Conversions: Implicit and Explicit:

Python arithmetic operators implicitly convert values of the type bool to int,
int to float, float to complex when necessary. Think about these types as
a hierarchy with complex at the top and bool at the bottom: any value from
a lower type can be converted to an equivalent value from an upper type: e.g,
True converts to 1 converts to 1.0 converts to (1+0j). Note that conversion
the other way might not be equivalent: e.g., there is no way to convert 1.5 to
an equivalent integer.

Arithmetic on Boolean Values: To perform any arithmetic operators on
boolean values, first they are promoted (up the hierarchy) to integers: False
is promoted to 0 and True is promoted to 1: so, in True * False Python
promotes the boolean values to 1 * 0, which returns the result 0. The term
\promotion" implies movement up the numeric type hierarchy.

Arithmetic on Mixed Types: To perform any arithmetic operator on two
operands that do not have the same type, the lower type operand is promoted
to the type of the higher type operand: so, in True * 1.5 the boolean value
True is promoted to the integer value 1, which is promoted to the floating{point
value 1.0, which is then |satisfying one of the prototypes for *| multiplied
by 1.5, which returns the result 1.5.

We have seen that when converting upward in the numeric type hierarchy, no
information is lost. But, when converting downward, information can be lost:
converting from complex to float the imaginary part is lost; converting from
float to int the decimal part is lost; converting from int to bool zero (or the
empty string) converts to False and any non{zero value (or any non{empty
string) converts to True.
A surprising result of these semantics is that bool(’False’) returns a result
of True; check it.

String Operators

Two of Python’s arithmetic operators (+ and *) are also overloaded further,
allowing string operands and producing string results.

Concatenation: The + operator has the prototype + (str,str) -> str and
it returns a result that is a string containning all the character in its left operand
followed by all the character in its right operand: e.g., ’acg’ + ’tta’ returns
the result ’acgtta’. Note that as with all operators, neither operand changes,
but a new value object (of type str, and all characters in both operands) is
returned.Sometimes we call this just \catenation".

Shallow Copy: The * operator has the two prototypes * (int,str) -> str
and * (str,int) -> str, which are symmetic; it returns a result that is a
string containing all the characters in its string operand replicated the number
of times specifed by its integer operand: e.g., both ’acg’ * 3 and 3 * ’acg’
return the result ’acgacgacg’. If the integer operand is zero or negative, the
returned result is ’’ (the empty string).

Equality and Identity: The equality operators (== !=) are the easiest to
understand: they have prototypes for each type in Python and return a result
based on the whether the two operands store references to objects storing
the same value. The identity operator (is) is similar but more restrictive: it
also has prototypes for each type, but returns a result based on whether the
two operands store references to the same object.

There are a few cases where Python creates two different objects that both store
the same value: input of strings from the console; writing integers literals with
many digits; writing floating{point and complex literals.

Don’t memorize the ASCII table, but know that the digit characters are less
than the upper{case characters, which are less than the lower{case characters;
and within each of these character groupings, decimal values increase:

Ordered Comparison:

String Comparison in Python:

Given this information, the algorithm for comparing strings is follows. This is
called dictionary or \lexicographic" ordering.

Step 1 Start at the leftmost character of each string; skip all characters that
are pairwise the same, trying to find a character that is different.

Step 2 Based on the outcome, compare the strings as follows:

Step 2A Found a different character: the strings compare according
to how the different characters compare.

Step 2B Found no different characters (e.g., all characters in one
string appear in the other): the strings compare according to
their number of characters.

For example, to compare ’anteaters’ to ’ants’ Python finds the first three characters (’ant’) are the same but the fourth characters are different: because e (from ’anteaters’) is less than s (rom ’ants’) Python determines ’anteaters’ is less than ’ants’. Similarly, to compare ’anteater’ to ’ant’ Python finds that all the characters in ’ant’ are in ’anteater’): because ’anteater’ has 8 characters and ’ant’ has 3 characters, Python determines ’anteater’ is greater than ’ant’. Finally, notice that to compare ’ant’ to ’ant’ Python finds that all the characters in ’ant’ are in ’ant’: because both ’ant’ strings have 3, Python determines ’ant’ is equal to ’ant’.

The in operator determines if all the characters in its left operand appear in the same order, adjacent, in it right operand. In the simplest case, the left operand has just one character. So, assuming s is bound to a str object, ’a’ in s returns whether or not the character a appears anywhere in s. Likewise, ’acg’ in s returns whether or not the character sequence cgt appears anywhere in s: it returns True if s is bound to ’acgtta’, but returns False if s is bound to ’attgca’.

Also, according to this definition, for every string bound to s, ’’ in s returns True: because there is no character in the empty string that is not in s, because the empty string has no characters for which this test can fail.

The in operator is related to the builtins.str.find function discussed in Section 4.2, which returns the index of a substring in a string, or 0 if the substring is not in the string. The function call str.find(a,b) returns a positive value exactly when a in b returns True.


Polymorphism 
>>> min(1, False)
False
>>> min(1, .5)
0.5
>>>

A function that works correctly on many different types is called polymorphic.
The term poly+morphous means many+forms, so these function work on many forms
(programmers would say, "many types of data"). We have used the term overloaded
to refer to the same phenomenon.

Python supports operator overloading but not method overloading



