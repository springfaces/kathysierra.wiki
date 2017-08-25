### Certification Objective
* Identifier and keywords
    * javac, java, main() and imports
    * Declare Classes and interfaces
    * Declare Class Members
    * Declare Constructors and Arrays
    * Create static Class Memvers
    * Use enums

       🥇 Two-Minute Drill 
   
     **Q&A Self Test**


Java Refresher 
 * A Java program is mostly a collection of objects talking to other objects by invoking each other method's. Every object is of a certain type, and that type is defined by a class or an interface. Mostly java program use a collection of objects of many different types. Following is a list of few useful.

  * Class:  A template that describes the kind of state and behavior that object of its type support.
  * Object: At runtime, when the java Virtual Machine encounter new keyword, it will use the appropriate class to make an object that is an instance of the class. That object will have its state and access to tall of the behaviors define by its class.
  * State: Each Object will have its own unique set of instance variables as defined in the class. Collectively the values assigned to an Object's instance variables make up the object state.

  * Behavior: When a programmer creates a class, she creates methods for that class. Methods are where the class logic is stored and where the real work gets done. They are where algorithms get executed and data gets manipulated.


### Identifiers and keywords 
 
 All the java components we just talked about- classes, variables and methods need names, In java these names are called java identifiers, and, as you might expect there are rules for what's legal though, java programmers have crated conventions for naming methods, variables and classes.

Like all programming languages, java has set of build in keywords. These keywords must not be used as identifiers. Later in this chapter we'll review the details of these naming rules, conventions, and the java keywords.


**Inheritance** 
 Center to java and other OO language is the concept of inheritance, which allows code defined in one class to be reused in other classes. In Java, you can define in general super class and then extend it with more specific subclasses. The superclass knows nothing of the classes that inherit from it, but all the subclasses that inherit form supercalss is automatically given accessible instance variables and methods define in the superclass. Subclass is also free to override the superclass methods.

**Interfaces**
One of the spectacular concept of inheritance is Interfaces, which are like 100% abstract superclasss that defines the method a subclass must support. In other words the defined method need to be implemented by the inherited class. In generally speaking the interface defines an empty method with no implementation and the inherited class need to define the implementation. A lot more to discuss in detail about it in coming chapters... be ready!

**Find Other Classes**
 As we'll see later in the book, it's a good idea to make your classes cohesive. That means every class should have a focused set of responsibility, Need to have clear idea of what you want to do and related to that classes should define a meaning, goal and a purpose. 

### **Certification Objective**

    1.2 Define the structure of a java class
    2.1 Declare and initialize a variable 

Java Identifiers, The two aspects of java identifiers that we cover here are 

 * Legal Identifiers: The rules the compiler uses to determine whether a name is legal 
 * Oracle java code Conventions : Oracle recommendation for naming classes, variables and methods. We typically adhere to these standards through out the book, except when we're trying to show you how a tricky exam question might be coded. You won't be asked question about java Code Conventions, but we strongly recommend that you see them.


### Legal Identifers

Technically legal identifier must be composed of only unicode character, number, currency and connecting character (underscore). Below are the set of rules that makeup a legal Identifier.


    * Identifier must start with a letter, a currency character$ or a connecting character such as underscore _. Identifier cannot start with digit.

    * After the first character, identifier can contain any number of currency, number and connecting charactes.

    * In practice, there is no limit to the number of character an identifier can contain.
   
    * You can't just use a keyword as an identifier. 

    * Identifiers in java are case sensitive. 


**Complete list of Java Keywords**

  *   Datatypes: byte, short, int, long, float, double, char, boolean   8

  *   flow-control: if, else, for, switch, case, default, break, continue, while, do  10

  * class-level: class, abstract, package, import, extends, implements, enum, final, interface 9 

  * exceptions: try, catch, finally, throw, throws, assert  6 

  * access specifiers: public, private, protected, native, synchronized, volatile, transient, strictfp, native 9
 
  *  return type: void, return   1
   
  * Object: this, super, new, instanceof 3 

  * reserved keyword: goto, const 2

   

 **Classes and interfaces** The first letter should be capitalized, and if several words are linked together to form the name, The first letter of the inner words should be upper case(a format that's sometimes called "CamelCase"). For classes, the names should typically be nouns. Here's are some examples 
       Car, Animal, Report, Organization.

* For interfaces, the names should typically be adjectives, like these:
           Runnable, Serialization

* Methods: First letter should be lowercase and the camelcase standards
         getBalance(), totalAmount()

* Variables: The first letter should be lowercase, and then normal Camelcase standards, a meaningful names.

* Constants: Java constants are created by marking variables static and final. They should be named with Uppercase and Underscore
           MAX_LENGTH, MAX_HEIGHT, 



## Source file declaration Rules
 
* There can be only one public class per source code file

* Comments can appear at the beginning or end any where if you requrie

* If a public class is in a file, then the name of the file should match the name of the public class. 

* If a class is a part of the package then the package should appear in the first line of the source code.

* If there are any imports the import statements should go in between class declaration and package statement. If there is no package in the source code then the import statement will be the first section of the source code

* import and package statements apply to all classes with in the source code file in other words there's no way to declare classes in  file and have them in different package or use different imports

* A source code file can have more than one non public classes

* Files with no public classes can have a name that does not match any of the classes in the file. 


### Using public static void main(String []args)  
   The use of main() method is simple dont expect the question on it .
Other version of main() with other signature is perfectly valid and legal, but they're treated as normal method. The following are legal declaration for special main()


For OCA exam the only other thing that's important is that main() can be overlaoded we will cover in overloading concept

### Import statements and JAVA API

 
### Static Imports 

* Let's look at whats happening in the code that's using that static import feature:

* Even thought the feature is commonly static import the syntax must be import static followed by the fully qualified name of the static member you wan to import, or a wildcard. In this case, we're doing a static import on the System class out object.

* java.lang.Integer class. The static import statement use the wildcard to say I wan to do static imports of ALL the static members in the class. 


  
 🥇  ### Exam watch 

As you've seen, when using import and import static statement, sometimes you can use the wildcard characters * to do some simple searching for you. As you saw earlier, If you want to "Search through the java.util.package for class names" you can say this..
   import java.util.*;  // search the util package
   
  import static java.lang.Integer.*;

  import java.*; //legal but will not search across packages 



