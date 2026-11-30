# Java Stream API — Complete Intermediate Notes

**Recommended level:** Beginner → Intermediate  
**Recommended Java version:** Java 17+  
**Goal:** Process collection data clearly and confidently in Java projects.

> **Main idea:** A Stream lets you describe what should happen to data through a processing pipeline. It does not store data like a Collection, and it normally does not change the original source.

## 1. What is the Stream API?

The **Stream API** (`java.util.stream`) was introduced in Java 8. It helps process data from sources such as:

- `List` and `Set`
- Arrays
- Files and other data sources

You can use streams to filter, transform, sort, count, search, group, and combine data.

**Important:** A Java Stream is not the same as an I/O stream such as `InputStream` or `OutputStream`.

## 2. The Stream pipeline

A typical pipeline has three parts:

```text
Source → Intermediate operations → Terminal operation
List      filter → map → sorted       toList()
```

Example:

```java
List<Integer> numbers = List.of(5, 10, 15, 20);

List<Integer> result = numbers.stream()
        .filter(n -> n > 10)
        .map(n -> n * 2)
        .toList();
```

**Result:** `[30, 40]`

Read it in order:

1. `stream()` starts a Stream from the List.
2. `filter()` keeps numbers greater than 10.
3. `map()` doubles each remaining number.
4. `toList()` collects the result into a List.

A pipeline can also use objects. The examples below assume an `Account` class with methods such as `getOwner()` and `getBalance()`.

```java
List<Account> accounts = List.of(
        new Account("Barham", 1500),
        new Account("Aso", 300),
        new Account("Lana", 2200),
        new Account("Dilan", 900)
);
```

## 3. Intermediate vs terminal operations

This is one of the most important Stream API differences.

| Intermediate operations | Terminal operations |
|---|---|
| Return another Stream | Produce a final result or action |
| Can be chained | End the pipeline |
| Describe processing steps | Trigger processing |
| Examples: `filter()`, `map()`, `sorted()` | Examples: `toList()`, `count()`, `reduce()`, `forEach()` |

### Common intermediate operations

| Method | Meaning |
|---|---|
| `filter()` | Keep elements that pass a condition |
| `map()` | Transform each element |
| `flatMap()` | Turn each element into a Stream and flatten the results |
| `distinct()` | Remove duplicate elements |
| `sorted()` | Sort elements |
| `limit(n)` | Keep at most the first n elements |
| `skip(n)` | Skip the first n elements |

### Common terminal operations

| Method | Meaning |
|---|---|
| `toList()` | Collect elements into a List |
| `collect()` | Collect elements using a Collector |
| `forEach()` | Perform an action for each element |
| `count()` | Count elements |
| `reduce()` | Combine elements into one result |
| `min()` / `max()` | Find the smallest or largest element |
| `findFirst()` / `findAny()` | Find an element |
| `anyMatch()` / `allMatch()` / `noneMatch()` | Test conditions |

## 4. Lazy evaluation — when does a Stream run?

Intermediate operations are **lazy**. Java does not process the elements just because you wrote `filter()` or `map()`.

Processing starts when a terminal operation is called.

```java
Stream<Integer> stream = numbers.stream()
        .filter(n -> n > 10)
        .map(n -> n * 2);

// Nothing has been processed yet.

List<Integer> result = stream.toList(); // Processing happens here
```

**Remember:** The terminal operation triggers the pipeline. This can make Streams efficient because Java can combine pipeline steps instead of creating a separate collection after every operation.

A Stream can be consumed only once. After a terminal operation, create a new Stream from the source if you need another pipeline.

## 5. Stateless and stateful operations

Some intermediate operations can process an element without needing information about other elements. Others need to consider the wider Stream.

| Type | Meaning | Examples |
|---|---|---|
| Stateless | An element can generally be processed independently | `filter()`, `map()` |
| Stateful | Processing may need information about other elements or the whole Stream | `sorted()`, `distinct()` |

For example, `sorted()` needs to consider the elements to determine their order. Stateful operations can require more work and memory, especially with large or parallel Streams.

## 6. Important intermediate operations

Intermediate operations return another Stream, so you can connect them in a pipeline.

### `filter()` — keep matching elements

Use it when you want only elements that satisfy a condition.

```java
List<Account> richAccounts = accounts.stream()
        .filter(account -> account.getBalance() > 1000)
        .toList();
```

**Result:** Barham and Lana.

Think: **filter = choose / keep elements.**

### `map()` — transform each element

Use it when you want to convert each element into another value or type.

```java
List<String> owners = accounts.stream()
        .map(Account::getOwner)
        .toList();
```

Before `map()`: `Account`  
After `map()`: `String`

Think: **map = transform elements.**

### `sorted()` — sort elements

For numbers or Strings, natural ordering can be used:

```java
List<String> sortedNames = accounts.stream()
        .map(Account::getOwner)
        .sorted()
        .toList();
```

For objects, provide a Comparator:

```java
List<Account> sortedAccounts = accounts.stream()
        .sorted(Comparator.comparingDouble(Account::getBalance))
        .toList();

// Highest balance first
List<Account> highestFirst = accounts.stream()
        .sorted(Comparator.comparingDouble(Account::getBalance).reversed())
        .toList();
```

Think: **sorted = put elements in order.**

### `distinct()` — remove duplicates

```java
List<Integer> uniqueNumbers = numbersWithDuplicates.stream()
        .distinct()
        .toList();
```

For objects, duplicates are determined using `equals()` and `hashCode()`, not simply by comparing visible field values.

### `limit()` and `skip()`

```java
List<Integer> firstTwo = numbers.stream()
        .limit(2)
        .toList();

List<Integer> afterFirstTwo = numbers.stream()
        .skip(2)
        .toList();
```

- `limit(2)`: take at most two elements.
- `skip(2)`: ignore the first two elements.

These can help with simple pagination-like processing. For large datasets, database pagination should normally happen in the database.

### `flatMap()` — flatten nested data

`flatMap()` turns each element into a Stream and combines the results into one Stream. It is useful when each item contains another collection.

```java
List<List<String>> groups = List.of(
        List.of("Ali", "Sara"),
        List.of("Barham", "Lana")
);

List<String> allNames = groups.stream()
        .flatMap(List::stream)
        .toList();
```

Result: `[Ali, Sara, Barham, Lana]`.

## 7. Important terminal operations

### `toList()` — collect results into a List

```java
List<String> owners = accounts.stream()
        .map(Account::getOwner)
        .toList();
```

**Version note:** `Stream.toList()` was added in Java 16 and returns an unmodifiable List.

If you specifically need a mutable `ArrayList`, use:

```java
List<String> mutableOwners = accounts.stream()
        .map(Account::getOwner)
        .collect(Collectors.toCollection(ArrayList::new));
```

### `count()` — count matching elements

```java
long total = accounts.stream()
        .filter(account -> account.getBalance() > 1000)
        .count();
```

**Result:** `2`.

### `forEach()` — perform an action for every element

```java
accounts.stream()
        .forEach(account -> System.out.println(account.getOwner()));
```

Use it when you want to perform an action for each element. If you only need to print or process a collection, you can also call `forEach()` directly on the collection without creating a Stream.

### `findFirst()` and `findAny()`

They find an element and return an `Optional`, because a matching element might not exist.

```java
Optional<Account> account = accounts.stream()
        .filter(a -> a.getOwner().equals("Lana"))
        .findFirst();
```

### `anyMatch()`, `allMatch()`, and `noneMatch()`

```java
boolean hasRichAccount = accounts.stream()
        .anyMatch(a -> a.getBalance() > 2000);

boolean allHavePositiveBalance = accounts.stream()
        .allMatch(a -> a.getBalance() > 0);

boolean noEmptyOwner = accounts.stream()
        .noneMatch(a -> a.getOwner().isEmpty());
```

- `anyMatch()`: true if at least one element matches.
- `allMatch()`: true if every element matches.
- `noneMatch()`: true if no element matches.

## 8. `reduce()` — combine elements into one result

Use `reduce()` when you want to combine Stream elements into a single value.

```java
int total = numbers.stream()
        .reduce(0, (a, b) -> a + b);
```

Understand the two arguments:

1. `0` is the starting value (identity).
2. `(a, b) -> a + b` combines the current result with the next element.

For a Bank Account example:

```java
double totalBalance = accounts.stream()
        .map(Account::getBalance)
        .reduce(0.0, Double::sum);
```

For simple numeric calculations, prefer numeric Stream methods when possible:

```java
double totalBalance = accounts.stream()
        .mapToDouble(Account::getBalance)
        .sum();
```

**Important:** `reduce()` is a terminal operation. Its result is one value, not another Stream. The combining operation should be associative (for example, addition) so the result remains correct if processing happens in a different order.

## 9. Numeric Streams

A normal `Stream<T>` works with object references, such as `Stream<Integer>`. Java also provides primitive numeric Streams:

- `IntStream`
- `LongStream`
- `DoubleStream`

Use `mapToInt()` or `mapToDouble()` when you want to work with primitive numbers.

```java
double total = accounts.stream()
        .mapToDouble(Account::getBalance)
        .sum();

OptionalDouble average = accounts.stream()
        .mapToDouble(Account::getBalance)
        .average();
```

Useful methods include:

- `sum()`
- `average()`
- `max()`
- `min()`
- `count()`

`average()`, `max()`, and `min()` return an `OptionalDouble` because the Stream might be empty. Primitive Streams can also avoid some boxing and unboxing overhead.

## 10. `min()`, `max()`, and Optional

`min()` and `max()` return an `Optional`, because the Stream might be empty.

```java
Optional<Integer> smallest = numbers.stream()
        .min(Integer::compareTo);

Optional<Integer> largest = numbers.stream()
        .max(Integer::compareTo);
```

A safe way to read the result:

```java
smallest.ifPresent(System.out::println);
```

You can also use `orElse()` when a suitable default value makes sense:

```java
int smallestNumber = smallest.orElse(0);
```

**Important:** Do not call `get()` without checking that a value exists. Prefer `ifPresent()`, `orElse()`, or another suitable Optional method.

## 11. Grouping with `groupingBy()`

Use `groupingBy()` when you want to organize elements into groups based on a property.

For example, group accounts by account type:

```java
Map<AccountType, List<Account>> accountsByType =
        accounts.stream()
                .collect(Collectors.groupingBy(Account::getType));
```

The result is a Map:

- Each key is an account type.
- Each value is a List of accounts with that type.

`groupingBy()` is a Collector used with the terminal operation `collect()`.

## 12. Practical example — Bank Account project

Imagine your project has:

```java
List<Account> accounts;
```

You want to display the names of accounts whose balance is greater than 1,000.

Assume `Account` has `getBalance()` and `getName()` methods, and its balance is a `BigDecimal`.

```java
List<String> accountNames = accounts.stream()
        .filter(account -> account.getBalance()
                .compareTo(new BigDecimal("1000")) > 0)
        .map(Account::getName)
        .toList();
```

What happens?

1. `accounts.stream()`: starts processing accounts.
2. `filter()`: keeps accounts with a balance greater than 1,000.
3. `map()`: changes each Account into its name.
4. `toList()`: returns the names in a new List.

Other realistic uses:

- Count active accounts.
- Find the account with the highest balance.
- Display accounts sorted by name.
- Calculate the total balance.
- Find accounts that match a search condition.

**When not to use a Stream:** If the logic is complex, needs many side effects, or is easier to understand with a normal loop, use a loop. Streams are a tool—not a replacement for every loop.

## 13. Collection vs Stream

| Collection | Stream |
|---|---|
| Stores data | Processes data |
| Can usually be reused | Can be used only once |
| Provides methods to add or remove elements (depending on type) | Does not provide methods to add or remove source elements |

## 14. Common mistakes and important rules

1. **A Stream is not a Collection.** It does not store elements.
2. **The source is normally not modified.** Stream operations do not automatically update the original Collection.
3. **Reusing a Stream:** after a terminal operation, create a new Stream from the source.
4. **Forgetting a terminal operation:** intermediate operations alone do not start processing.
5. **Confusing `filter()` and `map()`:** filter selects; map transforms.
6. **Using side effects unnecessarily:** avoid changing external variables or modifying shared objects inside Stream operations.
7. **Assuming Streams are faster than loops:** they are not automatically faster. Measure performance when it matters.
8. **Assuming `Stream.toList()` is mutable:** it returns an unmodifiable List. Use a suitable Collector or a new `ArrayList` if you need to modify the result.
9. **Using `toMap()` with duplicate keys:** this can throw an `IllegalStateException` unless you provide a merge function.
10. **Calling `Optional.get()` without checking:** handle the possibility that no value exists.
11. **Using `parallelStream()` without a reason:** parallel processing is not automatically faster.
12. **Comparing Strings with `==`:** use `.equals()` to compare String content.

## 15. Sequential vs parallel Streams

A normal Stream runs sequentially:

```java
accounts.stream()
```

A parallel Stream can process work using multiple threads:

```java
accounts.parallelStream()
```

Parallel Streams may help with large, CPU-heavy tasks that can be safely split. They are not automatically faster. Parallel processing introduces concerns such as thread-safety, ordering, and overhead.

For now, understand what they are, but prefer normal Streams.

## 16. Stream vs normal loop

You can solve the same problem with a loop:

```java
List<String> richOwners = new ArrayList<>();

for (Account account : accounts) {
    if (account.getBalance() > 1000) {
        richOwners.add(account.getOwner());
    }
}
```

Or with a Stream:

```java
List<String> richOwners = accounts.stream()
        .filter(account -> account.getBalance() > 1000)
        .map(Account::getOwner)
        .toList();
```

Both approaches work. Streams can make data-processing steps easier to read, but they are not automatically faster. Choose the approach that makes the code clearest.

## 17. What should you learn at your level?

| Priority | Methods / concepts |
|---|---|
| **MUST KNOW** | Pipeline, source, intermediate vs terminal operations, laziness, one-use rule, `filter()`, `map()`, `sorted()`, `toList()`, `count()`, `forEach()` |
| **SHOULD KNOW** | `distinct()`, `limit()`, `skip()`, `reduce()`, `findFirst()`, `anyMatch()`, `allMatch()`, `min()`, `max()`, `Optional`, primitive Streams, `groupingBy()` |
| **LATER** | Advanced Collectors, complex `flatMap()` use cases, custom Collectors, parallel-Stream performance details |

## 18. Remember

- A Stream processes data from a source; it does not store the data.
- A pipeline is: **source → intermediate operations → terminal operation**.
- Intermediate operations are lazy.
- `filter()` keeps elements.
- `map()` transforms elements.
- `sorted()` orders elements.
- `reduce()` combines elements into one result.
- A Stream can be used only once.
- A Stream normally does not change the original Collection.
- Streams do not replace every loop.

**One sentence:** The Stream API lets you process data through a readable pipeline of operations.

---

**Version notes:** The Stream API was introduced in Java 8. `Stream.toList()` was added in Java 16.

**Video lesson:** [#98 Stream API in Java — Telusko](https://www.youtube.com/watch?v=ak3BxYzSqsQ)

**Further reading:** [Java Stream package documentation](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/stream/package-summary.html) · [Stream interface](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/stream/Stream.html) · [Optional documentation](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Optional.html)
