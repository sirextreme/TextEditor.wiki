Especially at the beginning, many rookie programmers, do the same questions, what is the best way to concatenate a String on Java?, what is the right way?, what is the wrong way?; sometimes, the internet will not help either. There are some key concepts that you must understand before trying to concate any type of String.  

The first is that Java uses more than one separate memory. The first one is the heap memory, which is used to store objects; the second is the non-heap memory, used to store meta-data and loaded classes; there is also a third type of memory, used to store the Java virtual machine and the internal code for it, however, this cannot be affected by our code directly. 

![](https://www.yourkit.com/docs/kb/jvm_memory_structure.gif)

The way that the first two are used, can significantly impact the performance of our program.
The String is considered an object, and it cannot be deleted manually, only the Garbage collector can do it, but without the direct control of the programmer, and here is the catch, depending on what you are doing, the amount of trash that you will generate on the heap memory will be enormous that it can run out of space, throwing an exception, the `java.lang.OutOfMemoryError`. So, be careful, about what you do with objects in Java.

Nonetheless, now that we have passed through the more theoretical part of it, I am going to show, which are, in order, the worst to the best way of concating a String.


1. The worst way

This one is very common on the internet and is common for rookies to do because it is the most logic.

```
String x = "add";
String y = " to this";
String z;
z = x + y;
```
In the way above, there are three objects being created by the JVM to concate a String, creating two useless objects, in a total of five objects, one for each string x,y, and z; one for the sum of x and y, and the other for the equals to z. the code is not clear either, it creates unnecessary Strings and garbage on the screen.

2. The not so bad way

Now, it is time for improving a little, we are going to use the method `concat()` to join two strings.

```
String x = "add";
String y = " to this";
x = x.concat(y);
```
This method of doing the concatenation is good in smaller scenarios, where there is only the need to add few, maximum two or three, and the code does not include any type of concurrent thread. The memory management is greatly improved, there is no need to create a new String just to add the other two.

3. The best method 

This is the best method that I know, it can be used with n strings, can accept concurrency, it creates the least amount of garbage.

If you do not need the concurrency protection:
```
String x = "add";
String y = " to this";
StringBuilder sb = new StringBuilder();
sb.append(x);
sb.append(y);
``` 
Using the `StringBuilder` method to create a memory efficient way to concat multiple strings.

If you need to be thread safe:
```
String x = "add";
String y = " to this";
StringBuffer sb = new StringBuffer();
sb.append(x);
sb.append(y);
```
Using the `StringBuffer` method, will gave you similar results compared to the `StringBuilder`, besides a tiny bit lost of performance, it enable you to be thread safe, to work with multiple threads.

The way that you will choose will highly depend on your needs, I just do not recommend choosing the first, for the reasons that I have aformentioned. I bet that someone, somewhere, has a better way to do this, and if you have or if have any other kind of knowledge to share, please **follow me on twitter: @sirextreme15**


