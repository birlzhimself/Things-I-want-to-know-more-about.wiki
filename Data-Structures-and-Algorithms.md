## What is one of the more important things you should consider when deciding which data structure is best suited to solve a particular problem?

When choosing the most appropriate data structure to solve a problem, one of the most important factors to consider is the efficiency of the operations that will be executed on it. The time complexities of various operations, such as insertion, deletion, search, and traversal, differ between different data structures. Therefore, it is essential to evaluate the problem requirements and select a data structure that provides the necessary efficiency for those operations. Other factors that can be taken into account include the space complexity of the data structure, the type of data stored, the frequency and nature of operations, as well as the ease of implementation and maintenance.

## How can we ensure that we’ll avoid an infinite recursive call stack?

To avoid an infinite recursive call stack, we can:

To avoid infinite recursive call stack, there are several measures that can be taken. Firstly, ensure that the base case of the recursion is defined correctly and can be reached to terminate the recursion as intended. Secondly, for large inputs, set a maximum recursion depth or use a loop instead of recursion to limit the depth of the recursion. Thirdly, tailor the recursion to take advantage of tail-call optimization, which can transform the recursive function into a loop and eliminate the need for a call stack. Fourthly, consider using an iterative solution instead of a recursive one as it executes a set of instructions repeatedly within a loop, avoiding the problem of stack overflow. Lastly, testing the recursion with various inputs is essential to ensure it works correctly and does not result in a stack overflow.

##Recourses:

### Videos:

[Basic Recursion](https://www.youtube.com/watch?v=vPEJSJMg4jY)

[Data Structures in 15 Minutes](https://www.youtube.com/watch?v=sVxBVvlnJsM)

[Big O Explained](https://www.youtube.com/watch?v=v4cd1O4zkGw)

### Read

[Basic Data Structures](https://towardsdatascience.com/8-common-data-structures-every-programmer-must-know-171acf6a1a42)

[Why Big O](https://triplebyte.com/blog/why-you-should-learn-big-o-and-stop-hacking-your-way-through-algorithms)
