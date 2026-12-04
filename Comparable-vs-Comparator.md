# Comparable vs Comparator

Both are used to compare objects and sort them.

The main difference:

- **Comparable:** The class defines its own default sorting order.
- **Comparator:** We create a separate sorting rule when we want a custom order.

## 1. Comparable — Sort students by age

Here, `Student` implements `Comparable<Student>` and defines `compareTo()` inside the class.

```java
import java.util.*;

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
// compareTo(Student other) :  Receives another Student object to compare with
// Integer.compare() : Compares the two ages and returns a result.
    }
}

public class Main {
    public static void main(String[] args) {

        List<Student> students = new ArrayList<>();

        students.add(new Student("Barham", 19));
        students.add(new Student("Balen", 18));
        students.add(new Student("Ahmed", 20));

   
        Collections.sort(students);
`Collections.sort()`  i will sort the data but how based on this `compareTo()`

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

**Remember:** `Collections.sort(students)` uses the `compareTo()` method defined inside `Student`.

## 2. Comparator — Sort students by age

Here, `Student` does NOT implement `Comparator`. We create a separate Comparator sorting rule.

```java
import java.util.*;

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

        // Create a Comparator: compare two students by age
        Comparator<Student> byAge = new Comparator<Student>() {
            @Override
            public int compare(Student s1, Student s2) {
                return Integer.compare(s1.age, s2.age);
            }
        };

        // Java uses compare() to sort the students
        students.sort(byAge);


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

**Remember:** `students.sort(byAge)` uses the `compare()` method inside the separate Comparator.

## 3. Main difference

| | Comparable | Comparator |
|---|---|---|
| Where is it implemented? | Inside the class being sorted | Separately from the class being sorted |
| Method | `compareTo(Student other)` | `compare(Student s1, Student s2)` |
| Number of arguments | 1 | 2 |
| Sorting call | `Collections.sort(students)` | `students.sort(byAge)` |
| Purpose | Default/natural sorting order | Custom sorting rules |

## 4. What do comparison results mean?

Both methods return an integer:

| Result | Meaning |
|---|---|
| Negative | First object comes before the second |
| Zero | Equal for this sorting rule |
| Positive | First object comes after the second |

The result does not have to be exactly -1, 0, or 1. Any negative or positive integer is valid.

## 5. When should you use them?

- Use **Comparable** when your class has one clear default sorting order.
- Use **Comparator** when you want different sorting options, such as sorting students by age, name, or mark.
- In a Bank Account project, Comparator can sort accounts by balance, account number, or account holder name.

## 6. Remember

- **Comparable:** The object has its own default sorting rule.
- **Comparator:** An external rule compares two objects.
- `compareTo()` belongs to Comparable.
- `compare()` belongs to Comparator.
- You can use Comparator even if you only need to sort once.

**Important:** These are two separate examples. Do not put both implementations into the same `Student` class just to learn the difference.
