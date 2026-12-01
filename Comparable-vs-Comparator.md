# Comparable vs Comparator

Both are used to **sort objects**. Java needs a rule to know which object should come first.

## 1. One practical example

We have three students. We will sort the same list by **age** and then by **name**.

```java

import java.util.*;

class Student implements Comparable<Student> {

    String name;
    double mark;

    public Student(String name, double mark) {
        this.name = name;
        this.mark = mark;
    }

    // Comparable: Default sorting by mark
    @Override
    public int compareTo(Student other) {
        return Double.compare(this.mark, other.mark);
    }

    @Override
    public String toString() {
        return name + " - " + mark;
    }
}

public class Main {

    public static void main(String[] args) {

        // Create a list of students
        List<Student> students = new ArrayList<>();

        students.add(new Student("Barham", 90));
        students.add(new Student("Ahmed", 75));
        students.add(new Student("Aland", 85));

        // 1. Comparable
        Collections.sort(students);

        System.out.println("Comparable (by mark):");
        students.forEach(System.out::println);

        // 2. Comparator: Custom sorting by name
        Comparator<Student> byName =
            (s1, s2) -> s1.name.compareTo(s2.name);

        students.sort(byName);

        System.out.println("\nComparator (by name):");
        students.forEach(System.out::println);
    }
}

```

**Expected order:**

| Sorting rule | Result |
|---|---|
| Comparable: age, low to high | Barham → Ali → Ahmed |
| Comparator: name, A to Z | Ahmed → Ali → Barham |

## 2. Main difference

| Comparable | Comparator |
|---|---|
| Defines the natural/default order | Defines a custom order |
| Implemented inside the class | Created outside the class |
| Uses `compareTo(other)` | Uses `compare(first, second)` |
| Usually one default order | Can create many sorting rules |

** When we say inside or outside the class, we mean the class whose objects you want to sort.

- **Comparable:** “How should this object normally be sorted?”
- **Comparator:** “How do I want to sort these objects this time?”

## 3. How comparison results work

Both comparison methods return an integer:

| Result | Meaning |
|---|---|
| Negative | First object comes before the second |
| Zero | Equal for this sorting rule |
| Positive | First object comes after the second |

The result does **not** have to be exactly -1, 0, or 1. Any negative or positive integer is valid.

## 4. Useful Comparator shortcuts

You do not need to write the full comparison logic every time:

```java
// Age: lowest to highest
students.sort(Comparator.comparingInt(Student::getAge));

// Name: A to Z
students.sort(Comparator.comparing(Student::getName));

// Age: highest to lowest
students.sort(Comparator.comparingInt(Student::getAge).reversed());

// Age first, then name when ages are equal
students.sort(
    Comparator.comparingInt(Student::getAge)
              .thenComparing(Student::getName)
);
```

- `Comparator.comparing()` / `comparingInt()` create a Comparator from a property.
- `reversed()` reverses the sorting order.
- `thenComparing()` adds a second sorting rule for ties.

## 5. When to use them

- Use **Comparable** when your class has one clear, natural default order.
- Use **Comparator** when you need different sorting choices.
- Bank Account example: use a Comparator to sort accounts by balance, account number, or account holder name.
- If you do not need to sort your objects, you do not need either one.

## 6. Common mistakes

- `compareTo()` belongs to Comparable; `compare()` belongs to Comparator.
- Prefer `Integer.compare(a, b)` over `a - b` because subtraction can overflow.
- Returning zero means equal **for that sorting rule**; it does not automatically mean the objects are equal according to `equals()`.
- Sorting changes the order of elements in the list; it does not remove elements.
- `Collections.sort(list)` needs the elements to have a Comparable natural order. For a custom order, pass a Comparator or use `list.sort(comparator)`.

## 7. Remember

- **Comparable = one natural/default sorting rule.**
- **Comparator = custom sorting rules.**
- Negative = before, zero = same for sorting, positive = after.
- `Comparator.comparing()` is a convenient way to create a Comparator; it does not replace Comparable.

## Learning priority

- 🔴 **MUST KNOW:** Comparable, Comparator, `compareTo()`, `compare()`, and the meaning of comparison results.
- 🟡 **SHOULD KNOW:** `comparing()`, `comparingInt()`, `reversed()`, and `thenComparing()`.
- 🟢 **LATER:** Complex custom comparison logic.

## Summarize 

- If you want to sort data in different ways, for example, sometimes by Balance, sometimes by Account Number, and sometimes by Name → use **Comparator**. ✅
- If you want only one sorting rule → you can use **Comparable**, if that sorting rule represents the class's natural (default) ordering.

**Important:** Even if you only need to sort once, you can still use `Comparator`.

### **1. What do we mean by different sorting ways?**

We don't mean sorting data in different projects.

We mean having **multiple sorting options in the same project and on the same List**.

For example, in your Bank Account project:

**Account List**

The same accounts, but three different sorting options:

**1. Sort by Account Number**

1001 → 1002 → 1003

**2. Sort by Balance**

$100 → $500 → $1,000

**3. Sort by Account Holder Name**

Ahmed → Ali → Barham

In all these cases, we have the same accounts, but we change the sorting rule.

That's why we use `Comparator`:

```
// Sort by account holder name
accounts.sort(Comparator.comparing(Account::getName));

// Sort by balance
accounts.sort(Comparator.comparing(Account::getBalance));

// Sort by account number
accounts.sort(Comparator.comparingInt(Account::getAccountNumber));
```
```
	                       Comparable	                        Comparator
Method definition	compareTo(Student other)	    compare(Student s1, Student s2)
Method calling	      student1.compareTo(student2)  	comparator.compare(student1, student2)
Arguments	                   1	                                 2
```
