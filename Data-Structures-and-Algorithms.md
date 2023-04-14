## What is one of the more important things you should consider when deciding which data structure is best suited to solve a particular problem?

One of the more important things to consider when deciding which data structure is best suited to solve a particular problem is the efficiency of the operations that will be performed on the data structure. Different data structures have different time complexities for various operations, such as insertion, deletion, search, and traversal. It's important to analyze the requirements of the problem and choose a data structure that will provide the necessary efficiency for those operations.

Other factors that could be considered include the space complexity of the data structure, the type of data being stored, the frequency and type of operations being performed, and the ease of implementation and maintenance.

## How can we ensure that we’ll avoid an infinite recursive call stack?

To avoid an infinite recursive call stack, we can:

Make sure that the base case of the recursion is defined correctly and is reachable. This will ensure that the recursion terminates when it is supposed to.
Limit the depth of the recursion by setting a maximum recursion depth or using a loop instead of recursion for large inputs.
Tailor the recursion to take advantage of tail-call optimization, which allows the recursive function to be transformed into a loop and eliminates the need for a call stack.
Use an iterative solution instead of a recursive one. Iterative solutions typically use a loop to repeatedly execute a set of instructions, which avoids the problem of stack overflow.
It's important to test the recursion with different inputs to ensure that it works correctly and doesn't cause a stack overflow.

##Recourses:

### Videos:

[Basic Recursion](https://www.youtube.com/watch?v=vPEJSJMg4jY)

[Data Structures in 15 Minutes](https://www.youtube.com/watch?v=sVxBVvlnJsM)

[Big O Explained](https://www.youtube.com/watch?v=v4cd1O4zkGw)

### Read

[Basic Data Structures](https://towardsdatascience.com/8-common-data-structures-every-programmer-must-know-171acf6a1a42)

[Why Big O](https://triplebyte.com/blog/why-you-should-learn-big-o-and-stop-hacking-your-way-through-algorithms)
