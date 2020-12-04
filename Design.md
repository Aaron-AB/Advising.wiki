# UML Class Diagram 
![](https://i.imgur.com/WPD28Z2.jpg)
[class diagram](https://i.imgur.com/WPD28Z2.jpg)



# Conformance to SOLID Principles
The team made an to ensure the code conformed to SOLID principles as much as possible. Conformance to solid principles can be seen in the following ways.

**Single Responsibility Principle (SRP).** 
All the classes within this solution have a single responsibility.
![](https://i.imgur.com/XA7hJUA.jpg)

**Open/Closed Principle:**
The solution is open for extension and closed for modification as other advising strategies can be added to the interface. If DCIT chooses to add another degree program to the system, they can do so by creating a new concrete strategy and have it implement the Academic Advising interface.

**Interface Segregation Principle:**
Interfaces in the solution were well defined so that the classes that implement them required the functionality of all the methods they defined. This is seen in the Academic Advising interface as the subtypes CSAdvising and ITAdvising required implementations for the methods defined in the interface to successfully advise a student. 
 
**Dependency Inversion Principle:** 
All the high-level abstraction in the solution were separated from the lower level abstractions. The GUI interacted with the Academic System and a Student to obtain a recommended list of courses for the student. The level of abstractions used hid the process of validation and comparisons on a Course object in the concrete strategy classes to produce the recommended list of courses. The reading of data files was also hidden from the rest of the system.  


# Design Patterns:
1) **Facade Design Pattern:** This took the form of the AdvisingAgent that hides the other system elements from the user. This was used to allow extensibility to the project. This also plays a part in the second design pattern used, the Strategy Design Pattern. The AdvisingAgent Facade implementation adds substitutability and promotes loose coupling. This is a simple implementation of the Facade to prevent speculative generality while still allow it to be open for modification. 

2) **Strategy Design Pattern:** This is implemented where the AcademicAdvising Interface provides the abstraction for the ITAdvising and CSAdvising. Additionally, the AdvisingContext is also part of this strategy design pattern. The benefit of this is that most degree throughout the university can implement the methods to their preferences. This allows for great extensibility and limits the need for many if or switch statements since the entire class ie ( ITAdvising and CSAdvising) is dedicated to a specific degree. This also assists in enforcing the SOLID principles. 