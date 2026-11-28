### Association, Aggregation and Composition

Consider an e-commerce application:
- A customer places an order.
- An order contains multiple products.
- Each order has multiple order items.
- A product can exist without an order.
- An order item belongs to a particular order.
These relationships are called Association, Aggregation and Composition.

### 1. First understand the difference
Concept	Meaning	Example

Association - 	One object is related to another	A teacher teaches a student

Aggregation - 	One object has another, but both can exist independently	A department has professors


Composition - 	One object owns another, and the part's lifecycle depends on the owner	An order contains order items

### Part 1 — Association
### 2. What is association?
Association is a relationship between two independent objects.

For example:
- A teacher teaches students.
- A doctor treats patients.
- A customer places orders.
Neither object necessarily owns the lifecycle of the other.

### example 
```
class Teacher {

    private String name;

    public Teacher(String name) {
        this.name = name;
    }

    public void teach(Student student) {
        System.out.println(
            name + " is teaching " + student.getName()
        );
    }
}
```

```
class Student {

    private String name;

    public Student(String name) {
        this.name = name;
    }

    public String getName() {
        return name;
    }
}
```

### Usage:

```
public class Main {

    public static void main(String[] args) {

        Teacher teacher = new Teacher("Rahul");

        Student student = new Student("Amit");

        teacher.teach(student);
    }
}
```

`Remember:` Association can be one-way or bidirectional. In this example, the teacher knows about the student during the method call, but the student doesn't store a teacher reference.

---

### Part 2 — Aggregation
### 3. What is aggregation?

