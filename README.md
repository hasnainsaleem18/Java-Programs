# Java Programs

Java exercises on object-oriented design, Swing interfaces, unit testing and documentation.

## Contents
| Folder | Topic | Example |
|---|---|---|
| `Abstract class and Interface/q1` | Interfaces | `MyFlyingBoat` implements `FlyingBoat` and both swims and flies (Maven, Java 21) |
| `aggregation` | Aggregation | `Employee` receives existing birth and hire `Date` objects |
| `composition` | Composition | `Employee` creates and owns its birth `Date` |
| `polymorphism` | Abstract classes, overriding | Payroll hierarchy: salaried, hourly (1.5× over 40 hours), commission, base plus commission |
| `GUI using SWING/GUI-B` | Swing (IntelliJ GUI Designer) | Student registration form that fills the university email from the roll number |
| `GUI using SWING/Pharmacy Form` | Swing (NetBeans, Java 21) | Pharmacy billing: add items, running total, receipt dialog |
| `JunitTesting` | JUnit 5 (Maven, Java 11) | Tests for a fixed-capacity integer `ArrayList` |
| `javadoc` | JavaDoc | Documented `Inventory` class with generated HTML in `jdocs/` |

## Run
Plain Java folders:
```bash
cd composition && javac *.java && java EmployeeTest      # same for aggregation
javac polymorphism/*.java && java polymorphism.PayRollSystemTest   # from the repository root
```
Maven projects:
```bash
cd JunitTesting && mvn test
cd "Abstract class and Interface/q1" && mvn compile exec:java
```
Open the registration form (`Registration` class) in IntelliJ IDEA and the pharmacy form (`pharmacy` class) in NetBeans.

## Notes
- `PayRollSystemTest` prints the salaried employee only; the other objects are created and left as an exercise.
- The custom `ArrayList` stores at most one element fewer than the capacity given.
