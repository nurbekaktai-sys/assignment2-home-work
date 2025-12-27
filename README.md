   Transport Control System — Assignment 2

   A. Project Summary
 This Java application is designed to simulate a transport management environment. It focuses on implementing core
Object-Oriented Programming (OOP) concepts, such as data abstraction, inheritance hierarchies, and class associations.

   B. Architecture and Data Protection
Abstract Vehicle Class:* Serves as the fundamental root for all transport types, containing common properties like brand
and year. Subclasses (Car, Motorcycle, Truck):* These specialized classes extend the parent Vehicle class to provide
unique engine functionalities. Encapsulation Strategy:* To ensure data integrity, I implemented private access for 
unique subclass variables and protected access for shared attributes, preventing unauthorized external modification.



   C. Setup and Execution Guide
1. Launch your command-line interface (Terminal/CMD).
2. Navigate to the project root directory.
3. To compile the source code, enter:
   ```bash
   javac src/*.java
To execute the application, use:

Bash

java -cp src Main
D. Execution Results
![Program Output](./docs/screenshots/scrin As2/scrin As2.png)
![Program Output](./docs/uml-diagram/a.png)
Below is the visual output of the system processing different vehicle types:

E. Self-Reflection
By utilizing inheritance, I managed to centralize the logic, which significantly reduced redundancy in the codebase.
The use of abstract methods provided a strict template, ensuring every vehicle type follows the same operational
standards. Finally, storing objects in a single array showcased how polymorphism allows for flexible and scalable code
management        