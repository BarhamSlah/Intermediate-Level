# Java Stream API — Intermediate Notes

**Level:** Beginner → Intermediate  
**Recommended Java version:** Java 17+  
**Purpose:** Learn how to process collection data using clear, chained operations.

> **Main idea:** A Stream lets you describe what should happen to data, rather than writing every loop step yourself. It is a processing pipeline, not a collection or a place to store data.

## 1. What is the Stream API?

The **Stream API** (`java.util.stream`) was introduced in Java 8. It helps process data from sources such as:

- `List` and `Set`
- Arrays
- Files and other data sources

You can use streams to filter, transform, sort, count, search, and combine data.

A stream does **not** store the elements. It processes elements from a source and normally leaves the original collection unchanged.

**Important:** A Java Stream is not the same thing as an I/O stream such as `InputStream` or `OutputStream`.

## 2. The Stream pipeline

A pipeline has three main parts:

```text
Source → Intermediate operations → Terminal operation
 List       filter → map → sorted       toList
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

1. `stream()` starts a stream from the list.
2. `filter()` keeps numbers greater than 10.
3. `map()` doubles each remaining number.
4. `toList()` collects the final elements into a list.

## 3. Intermediate operations vs terminal operations

This is one of the most important Stream API differences.

| Intermediate operations | Terminal operations |
|---|---|
| Return another Stream | Produce a final result or action |
| Can be chained | End the pipeline |
| Usually describe processing steps | Trigger the processing |
| Examples: `filter`, `map`, `sorted` | Examples: `toList`, `count`, `reduce`, `forEach` |

### Intermediate operations

They prepare or transform the data. They do not finish the pipeline.

Common methods:

| Method | Meaning |
|---|---|
| `filter()` | Keep elements that pass a condition |
| `map()` | Transform each element |
| `flatMap()` | Turn each element into a stream and flatten the results |
| `distinct()` | Remove duplicate elements |
| `sorted()` | Sort elements |
| `limit(n)` | Keep at most the first n elements |
| `skip(n)` | Skip the first n elements |

### Terminal operations

They finish the pipeline and produce a result or perform an action.

| Method | Meaning |
|---|---|
| `toList()` | Collect elements into a list |
| `collect()` | Collect elements using a collector |
| `forEach()` | Perform an action for each element |
| `count()` | Count elements |
| `reduce()` | Combine elements into one result |
| `min()` / `max()` | Find the smallest or largest element |
| `findFirst()` / `findAny()` | Find an element |
| `anyMatch()` / `allMatch()` / `noneMatch()` | Test conditions |

## 4. Lazy evaluation — when does a Stream run?

Intermediate operations are **lazy**. This means Java does not process the elements just because you wrote `filter()` or `map()`.

Processing starts when a terminal operation is called.

```java
Stream<Integer> stream = numbers.stream()
        .filter(n -> n > 10)
        .map(n -> n * 2);

// Nothing has been processed yet.

List<Integer> result = stream.toList(); // Processing happens here
```

**Remember:** The terminal operation triggers the pipeline.

This can make streams efficient because Java can combine pipeline steps instead of creating a separate collection after every operation.

## 5. Stateless and stateful operations

Some intermediate operations can process an element without needing information about other elements. Others need to consider the wider stream.

| Type | Meaning | Examples |
|---|---|---|
| Stateless | An element can generally be processed independently | `filter()`, `map()` |
| Stateful | Processing may need information about other elements or the whole stream | `sorted()`, `distinct()` |

For example, `sorted()` needs to consider the elements to determine their order.

You do not need to memorize implementation details. Just understand that stateful operations can require more work and memory, especially with large or parallel streams.

## 6. Important methods with examples

### A. `filter()` — select elements

Use it when you want to keep only elements that satisfy a condition.

```java
List<Integer> evenNumbers = numbers.stream()
        .filter(n -> n % 2 == 0)
        .toList();
```

Result: `[10, 20]`

### B. `map()` — transform elements

Use it when you want to convert each element into another value.

```java
List<Integer> squares = numbers.stream()
        .map(n -> n * n)
        .toList();
```

Result: `[25, 100, 225, 400]`

### C. `reduce()` — combine elements into one result

Use it when you want to combine all elements into one value, such as a sum or product.

```java
int total = numbers.stream()
        .reduce(0, (a, b) -> a + b);
```

Result: `50`

Understand the two arguments:

- `0` is the starting value (identity).
- `(a, b) -> a + b` combines the current result with the next element.

For simple numeric totals, `mapToInt(...).sum()` or `mapToDouble(...).sum()` is often clearer than `reduce()`.

### D. `sorted()` — sort elements

```java
List<Integer> sortedNumbers = numbers.stream()
        .sorted()
        .toList();
```

For objects, provide a comparator when Java cannot determine the order:

```java
accounts.stream()
        .sorted(Comparator.comparing(Account::getName))
        .toList();
```

This example assumes `Account` has a `getName()` method. The `::` syntax is a method reference.

### E. `distinct()` — remove duplicates

```java
List<Integer> uniqueNumbers = numbersWithDuplicates.stream()
        .distinct()
        .toList();
```

For objects, duplicates are determined using `equals()` and `hashCode()`, not simply by comparing visible field values.

### F. `limit()` and `skip()`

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

These are useful for simple pagination-like processing, although database pagination should normally happen in the database for large datasets.

## 7. `min()`, `max()`, and Optional

`min()` and `max()` return an `Optional`, because the stream might be empty.

```java
Optional<Integer> smallest = numbers.stream()
        .min(Integer::compareTo);

Optional<Integer> largest = numbers.stream()
        .max(Integer::compareTo);
```

Why `Optional`?

If the stream is empty, there is no smallest or largest element. Java uses `Optional` to represent that a result may be absent.

A safe way to read the result:

```java
smallest.ifPresent(System.out::println);
```

You can also use `orElse()` when a suitable default value makes sense:

```java
int smallestNumber = smallest.orElse(0);
```

**Important:** Do not call `get()` without checking that a value exists. Prefer `ifPresent()`, `orElse()`, or another suitable Optional method.

## 8. Primitive streams

A normal `Stream<T>` works with object references, such as `Stream<Integer>`.

For primitive numeric processing, Java provides:

- `IntStream`
- `LongStream`
- `DoubleStream`

Example:

```java
int total = numbers.stream()
        .mapToInt(Integer::intValue)
        .sum();
```

This converts the values into an `IntStream` and calculates the total.

Primitive streams provide numeric operations such as `sum()`, `average()`, `min()`, and `max()`. They can also avoid some boxing and unboxing overhead.

## 9. Practical example — Bank Account project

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
4. `toList()`: returns the names in a new list.

Other realistic uses:

- Count active accounts.
- Find the account with the highest balance.
- Display accounts sorted by name.
- Calculate the total balance.
- Find accounts that match a search condition.

**When not to use a Stream:** If the logic is complex, needs many side effects, or is easier to understand with a normal loop, use a loop. Streams are a tool—not a replacement for every loop.

## 10. Important rules and common mistakes

1. **A Stream is not a collection.** It does not store elements.
2. **The source is normally not modified.** Operations produce a processing result; they do not automatically update the original list.
3. **A Stream can be consumed only once.** After a terminal operation, create a new Stream from the source if you need another pipeline.
4. **Intermediate operations are lazy.** A terminal operation is needed to trigger processing.
5. **Do not confuse `filter()` and `map()`.** Filter selects; map transforms.
6. **Do not use side effects unnecessarily.** Avoid changing external variables or modifying shared objects inside stream operations.
7. **Do not assume streams are faster than loops.** Measure performance when it matters.
8. **Do not assume `toList()` returns a modifiable list.** The list returned by Stream's `toList()` is unmodifiable. Use a suitable collector or a new `ArrayList` if you need to modify the result.

## 11. Sequential vs parallel streams

A normal stream runs sequentially:

```java
accounts.stream()
```

A parallel stream can process work using multiple threads:

```java
accounts.parallelStream()
```

Parallel streams may help with large, CPU-heavy tasks that can be safely split. They are not automatically faster.

For now, understand what they are, but prefer normal streams. Parallel processing introduces concerns such as thread-safety, ordering, and overhead.

## 12. What should you learn now?

| Priority | Topics |
|---|---|
| 🔴 MUST KNOW | Pipeline, source, intermediate vs terminal operations, laziness, one-use rule, `filter()`, `map()`, `toList()`, `count()`, `forEach()` |
| 🟡 SHOULD KNOW | `sorted()`, `distinct()`, `limit()`, `skip()`, `reduce()`, `min()`, `max()`, `Optional`, primitive streams |
| 🟢 LATER | Advanced collectors, complex `flatMap()` use cases, custom collectors, parallel-stream performance details |

## 13. What should you remember?

1. A Stream is a pipeline for processing data, not a data structure.
2. Intermediate operations return another Stream; terminal operations finish the pipeline.
3. Intermediate operations are lazy. Processing starts at the terminal operation.
4. `filter()` selects elements; `map()` transforms them; `reduce()` combines them.
5. A Stream cannot be reused after a terminal operation.
6. Streams do not automatically make code faster or replace every loop.

**One sentence:** The Stream API lets you process data through a readable pipeline of operations.

---

**Video lesson:** [#98 Stream API in Java — Telusko](https://www.youtube.com/watch?v=ak3BxYzSqsQ)

**Further reading:** [Java Stream package documentation](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/stream/package-summary.html) · [Stream interface](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/stream/Stream.html) · [Optional documentation](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Optional.html)
