In Java, a constructor is declared using the same name as the class. It does not have any return type—not even void.
1. Constructor Syntax
class ClassName {

    ClassName() {
        // Constructor body
    }
}

2. Example from Your Maze Project
Your project has a Player class:
public class Player {
    int row, col;

    Player(int row, int col) {
        this.row = row;
        this.col = col;
    }
}

Explanation:
- Player → Constructor name (same as class name).
- int row, int col → Parameters.
- this.row → Current object's row variable.
- this.col → Current object's column variable.
- this.row = row → Assigns the parameter value to the object's variable.
3. Types of Constructors
A. Default constructor (provided automatically by Java if you don't declare any constructor).
class Student {
    int age;
}

B. No-argument constructor
class Student {
    Student() {
        System.out.println("Student created");
    }
}

C. Parameterized constructor
class Student {
    int age;

    Student(int a) {
        age = a;
    }
}

4. How to Create an Object?
Student s1 = new Student(20);



<img width="448" height="485" alt="image" src="https://github.com/user-attachments/assets/326ccaa4-f767-459e-9650-a5a9e745beba" />

