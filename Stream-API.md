# Java Stream API — Intermediate Notes

**Level:** Beginner → Intermediate

## 1. What is Stream API?

The **Stream API** is a Java feature that helps you process data from collections such as `List` and `Set`.

You can use it to:

- Filter data.
- Transform data.
- Sort data.
- Calculate totals.
- Find specific elements.
- Group data.

Think of it as a pipeline:

```text
Source
  List of Accounts
       |
       v
Intermediate operations
  filter → map → sorted
       |
       v
Terminal operation
  toList → Final result
```

**Remember:**

- A Stream is not a collection.
- It does not store data.
- It does not normally change the original collection.

## 2. Why does Java have it?

Imagine you want to find all bank accounts with a balance above $1,000.

Without streams, you need a loop, an `if` statement, and a new list.

With streams, you can write this in a short, readable chain.

Streams make collection processing easier to read and organize.

## 3. How does it work?

A Stream pipeline has three parts.

| Part | Meaning | Examples |
|---|---|---|
| Source | Where data comes from | `accounts.stream()` |
| Intermediate | Processes the data | `filter()`, `map()`, `sorted()` |
| Terminal | Produces the final result | `toList()`, `count()` |

Two important concepts:

- **Lazy evaluation:** Intermediate operations wait until a terminal operation starts processing.
- **One-use rule:** After a terminal operation, you cannot reuse that stream.

## 4. Syntax and practical examples

First, imagine we have these accounts:

```java
List<Account> accounts = List.of(
    new Account("Barham", 1500),
    new Account("Aso", 300),
    new Account("Lana", 2200),
    new Account("Dilan", 900)
);
```

### A. `stream()` — Create a stream

```java
accounts.stream()
```

This creates a stream from your accounts list.

### B. `filter()` — Keep matching elements

```java
List<Account> richAccounts = accounts.stream()
        .filter(acc -> acc.getBalance() > 1000)
        .toList();
```

**Result:** Barham and Lana.

Remember: `filter()` decides which elements stay. Its condition returns `true` or `false`.

### C. `map()` — Transform elements

```java
List<String> owners = accounts.stream()
        .map(Account::getOwner)
        .toList();
```

**Result:**

```text
[Barham, Aso, Lana, Dilan]
```

Here:

- Before `map()`: `Account`
- After `map()`: `String`

Remember: `map()` changes what each element represents.

### D. `sorted()` — Sort elements

```java
List<Account> sorted = accounts.stream()
        .sorted(Comparator.comparingDouble(Account::getBalance))
        .toList();
```

Sorts accounts from lowest balance to highest.

For highest to lowest, use:

```java
.sorted(Comparator.comparingDouble(Account::getBalance).reversed())
```

### E. `count()` — Count elements

```java
long total = accounts.stream()
        .filter(acc -> acc.getBalance() > 1000)
        .count();
```

**Result:** `2`

### F. `findFirst()` — Find the first matching element

```java
Optional<Account> account = accounts.stream()
        .filter(acc -> acc.getOwner().equals("Lana"))
        .findFirst();
```

It returns an `Optional<Account>` because the account might not exist.

### G. `anyMatch()` and `allMatch()`

```java
boolean hasRichAccount = accounts.stream()
        .anyMatch(acc -> acc.getBalance() > 2000);
```

Returns `true` if at least one element matches.

```java
boolean allPositive = accounts.stream()
        .allMatch(acc -> acc.getBalance() > 0);
```

Returns `true` if every element matches.

### H. Numeric operations

For numerical calculations, Java provides `mapToDouble()` and `mapToInt()`.

```java
double totalBalance = accounts.stream()
        .mapToDouble(Account::getBalance)
        .sum();
```

Other useful operations:

| Method | Purpose |
|---|---|
| `sum()` | Calculate total |
| `average()` | Calculate average |
| `max()` | Find maximum |
| `min()` | Find minimum |
| `count()` | Count elements |

`average()`, `max()`, and `min()` return `OptionalDouble`, because there might be no values.

## 5. Intermediate topic: `groupingBy()`

This is particularly useful in backend development.

Imagine you want to separate accounts by account type.

```java
Map<AccountType, List<Account>> accountsByType =
        accounts.stream()
        .collect(Collectors.groupingBy(Account::getType));
```

**Result conceptually:**

```text
SAVINGS → [Barham, Lana]
CURRENT → [Aso, Dilan]
```

You can also calculate the total balance for each account type:

```java
Map<AccountType, Double> totalByType =
        accounts.stream()
        .collect(Collectors.groupingBy(
                Account::getType,
                Collectors.summingDouble(Account::getBalance)
        ));
```

Remember: `groupingBy()` creates a `Map` where each key represents a group.

## 6. Important differences

### Intermediate vs Terminal operations

| Intermediate | Terminal |
|---|---|
| `filter()` | `toList()` |
| `map()` | `count()` |
| `sorted()` | `forEach()` |
| `distinct()` | `collect()` |
| `limit()` | `findFirst()` |

Intermediate operations return another Stream.

Terminal operations finish the pipeline and produce a result or perform an action.

### `filter()` vs `map()` vs `forEach()`

| Method | Purpose |
|---|---|
| `filter()` | Keep matching elements |
| `map()` | Transform elements |
| `forEach()` | Perform an action for each element |

### Stream vs Collection

| Collection | Stream |
|---|---|
| Stores data | Processes data |
| Can be reused | Can be used only once |
| Can add/remove elements (depending on type) | Does not provide collection modification |
| Represents data | Represents processing operations |

## 7. Common mistakes

1. **Using a stream twice:** A stream cannot be reused after a terminal operation.
2. **Forgetting the terminal operation:** Without it, the pipeline does not start processing.
3. **Confusing `map()` and `filter()`:** One transforms; the other keeps or removes.
4. **Using `==` for String comparison:** Use `.equals()`.
5. **Assuming `toList()` is modifiable:** Java 16+ `Stream.toList()` returns an unmodifiable list.
6. **Duplicate keys in `toMap()`:** This can cause `IllegalStateException` unless you provide a merge function.
7. **Using `Optional.get()` without checking:** The value might not exist.
8. **Using `parallelStream()` unnecessarily:** Parallel processing is not automatically faster.

## 8. What happens without Stream API?

You can use normal loops.

```java
List<String> richOwners = new ArrayList<>();

for (Account acc : accounts) {
    if (acc.getBalance() > 1000) {
        richOwners.add(acc.getOwner());
    }
}
```

Both approaches work.

Streams simply give you another way to process collections, often with cleaner code.

**Important:** Streams are about readable data processing, not automatically better performance.

## 9. What should I remember?

These are the most important points:

1. Stream = processing data from a source.
2. Pipeline = Source → Intermediate → Terminal.
3. `filter()` keeps elements.
4. `map()` transforms elements.
5. Terminal operations start processing.
6. A Stream can be used only once.

## 10. Your current learning priority

| Priority | Topics |
|---|---|
| **MUST KNOW** | `stream()`, `filter()`, `map()`, `sorted()`, `toList()`, `count()`, `findFirst()`, `anyMatch()`, `allMatch()` |
| **SHOULD KNOW** | `mapToInt()`, `mapToDouble()`, `sum()`, `average()`, `groupingBy()`, `toMap()` |
| **LATER** | `flatMap()`, advanced `reduce()`, custom Collectors, parallel streams, `Collectors.teeing()` |
