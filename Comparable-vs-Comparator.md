# Comparable vs Comparator

Both are used to compare objects and sort them.

The main difference:

- **Comparable:** The class defines its own natural sorting order.
- **Comparator:** We define a separate sorting rule when we want a custom order.

## 1. Comparable — Sort students by age

Here, `Student` implements `Comparable<Student>` and defines `compareTo()` inside the class.

```java
import java.util.ArrayList;
import java.util.List;

class Student implements Comparable<Student> {

    String name;
    int age;

    Student(String name, int age) {
        this.name = name;
        this.age = age;
    }

    @Override
    public int compareTo(Student other) {
        return Integer.compare(this.age, other.age);
    }
}

public class Main {
    public static void main(String[] args) {

        List<Student> students = new ArrayList<>();

        students.add(new Student("Barham", 19));
        students.add(new Student("Balen", 18));
        students.add(new Student("Ahmed", 20));

        students.sort(null); // Uses compareTo() from Student

        for (Student s : students) {
            System.out.println(s.name + " - " + s.age);
        }
    }
}
```

**Output:**
```text
Balen - 18
Barham - 19
Ahmed - 20
```

**Remember:** `students.sort(null)` uses the natural order defined by `compareTo()`. You can also write `Collections.sort(students)` for the same result.

## 2. Comparator — Sort students by age

Here, `Student` does NOT implement `Comparator`. We create the sorting rule separately using the modern `Comparator.comparingInt()` method.

```java
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;

class Student {

    String name;
    int age;

    Student(String name, int age) {
        this.name = name;
        this.age = age;
    }
}

public class Main {
    public static void main(String[] args) {

        List<Student> students = new ArrayList<>();

        students.add(new Student("Barham", 19));
        students.add(new Student("Balen", 18));
        students.add(new Student("Ahmed", 20));

        students.sort(Comparator.comparingInt(s -> s.age));

        for (Student s : students) {
            System.out.println(s.name + " - " + s.age);
        }
    }
}
```

**Output:**
```text
Balen - 18
Barham - 19
Ahmed - 20
```

**Remember:** `Comparator.comparingInt(s -> s.age)` creates a sorting rule based on each student's age.

## 3. Main difference

| | Comparable | Comparator |
|---|---|---|
| Where is it implemented? | Inside the class being sorted | Separately from the class being sorted |
| Method | `compareTo(Student other)` | `compare(Student s1, Student s2)` |
| Number of arguments | 1 | 2 |
| Sorting call | `students.sort(null)` or `Collections.sort(students)` | `students.sort(Comparator.comparingInt(s -> s.age))` |
| Purpose | Natural/default sorting order | Custom sorting rules |

## 4. What do comparison results mean?

Both methods return an integer:

| Result | Meaning |
|---|---|
| Negative | First object comes before the second |
| Zero | Equal for this sorting rule |
| Positive | First object comes after the second |

The result does not have to be exactly -1, 0, or 1. Any negative or positive integer is valid.

## 5. When should you use them?

- Use **Comparable** when your class has one clear natural sorting order.
- Use **Comparator** when you want different sorting options, such as sorting students by age, name, or mark.
- In a Bank Account project, Comparator can sort accounts by balance, account number, or account holder name.

## 6. Remember

- **Comparable:** The object has its own natural sorting rule.
- **Comparator:** A separate rule compares objects.
- `compareTo()` belongs to Comparable.
- `compare()` belongs to Comparator.
- You can use Comparator even if you only need to sort once.

**Important:** These are two separate examples. Do not put both implementations into the same `Student` class just to learn the difference.

```

THE MAIN DIFFERENCE IN THE SYNTAX : 

1. Comparable
// Inside Student class
public int compareTo(Student other) {
    return Integer.compare(this.age, other.age);
}

// Sorting
students.sort(null);


2. Comparator
// Sorting directly
students.sort(Comparator.comparingInt(student -> student.age));


Remember the difference
- Comparable: compareTo() inside the class + sort(null).
- Comparator: Comparator.comparingInt() directly inside sort().

```
