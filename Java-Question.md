1. Why is Java called the “Platform Independent Programming Language”?
* Java Virtual Machine ( JVM ) is running on the operating system that works as a layer between class and operating system. So Java program can run any operating system if JVM is installed on that.
2. What is the difference between JDK and JRE?
* Java Runtime Environment (JRE) is basically the Java Virtual Machine where your Java programs run on but Java Development Kit (JDK) is the full featured for Java, including , JavaDoc, and the compilers and tools to create and compile programs.
3. What are the primitive data types supported by Java? What is “Autoboxing and Unboxing”?
* There are 8 types of the primitive data types such as Byte, Short, Int, Long, Char, Float, Double and Boolean.
* Autoboxing is the automatic conversion that the Java compiler makes between the primitive types and their corresponding object wrapper classes. If the conversion goes the other way, this is called unboxing.
4. What does the “static” keyword as seen in “public static void main(String[] args)” mean?
* We can use this variable but they don’t have to declare a new object from another class or method.
5. Why can’t you access “non-static variables” in the “static” context?
* They can’t access “non-static  variables ” because Java can only access the variable inside method.  They will not know that variable.
6. What is a constructor? What does a “default constructor” look like?
* A constructor in Java is called when an instance of an object is created.
* The default constructor is  constructor with no parameters. For example, public AA () {}.
7. What is the difference between String s1 = new String(“CSC105”); and String s2 = “CSC105”;?
* String s1 = new String(“CSC105”); is use to create a new method.
* String s2 = “CSC105” is use to create variable.
8. What is the difference between the “==” operator and the “equals” method?
* The equals() method compares the "value" inside String instances 
but "==" operator compares the value of two object references. 
9. What is the difference between the “String”, “StringBuilder”, and “StringBuffer” classes? 
* Objects of the StringBuffer and StringBuilder can be changed but the string object can’t be change.
10. What is the difference between the “final” keyword and the “finally” keyword?
* The “final” keyword used to declare the variable and that variable can’t be changed, but “finally” keyword is used  in try-catch.
11. What are Java’s “enum” classes? 
* An enum type is a special data type that enables for a variable to be a set of predefined constants. The data that should declare in this class, such as day,sex or colour. 
12. What are the basic “Interfaces” of the Java Collections Framework (JCF)? 
* The “Interfaces” of the Java Collections Framework (JCF)  can hold many types of collections in the same variable but different data types.
