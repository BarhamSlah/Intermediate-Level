# Java Stream API — Intermediate Notes

**Recommended level:** Beginner → Intermediate  
**Goal:** Process collection data clearly and confidently in Java projects.

## 1. What is the Stream API?

The **Stream API** helps you process data from collections such as `List` and `Set`.

You can use it to:
- Select items that match a condition.
- Transform items into another form.
- Sort items.
- Calculate totals.
- Find items.
- Group items.

A Stream is a processing pipeline. It does not store the data, and it normally does not change the original collection.

## 2. The Stream pipeline

A typical pipeline has three parts:

```text
Source → Intermediate operations → Terminal operation
List      filter → map → sorted       toList()
```

Example:

```java
List<String> names = accounts.stream()
        .filter(account -> account.getBalance() > 1000)
        .map(Account::getOwner)
        .sorted()
        .toList();
```

- **Source:** `accounts` is the collection.
- **Intermediate operations:** `filter()`, `map()`, and `sorted()` process the data.
- **Terminal operation:** `toList()` finishes the pipeline and produces a result.

Intermediate operations are lazy: they do not process the elements until a terminal operation starts the pipeline.

A Stream can be used only once. After a terminal operation, create a new Stream if you need to process the collection again.

## 3. Example data

The examples below assume an `Account` class with `getOwner()` and `getBalance()` methods.

```java
List<Account> accounts = List.of(
        new Account("Barham", 1500),
        new Account("Aso", 300),
        new Account("Lana", 2200),
        new Account("Dilan", 900)
);
```

## 4. Important intermediate operations

Intermediate operations return another Stream, so you can connect them in a pipeline.

### `filter()` — Keep matching items

Use `filter()` when you want only items that pass a condition.

```java
List<Account> richAccounts = accounts.stream()
        .filter(account -> account.getBalance() > 1000)
        .toList();
```

**Result:** Barham and Lana.

Think: **filter = choose / keep items.**

### `map()` — Transform each item

Use `map()` when you want to convert each item into another value or type.

```java
List<String> owners = accounts.stream()
        .map(Account::getOwner)
        .toList();
```

Before `map()`: `Account`  
After `map()`: `String`

Think: **map = transform items.**

### `sorted()` — Sort items

Use `sorted()` to order items.

For numbers or strings, natural ordering can be used:

```java
List<String> sortedNames = accounts.stream()
        .map(Account::getOwner)
        .sorted()
        .toList();
```

For objects, provide a Comparator. For example, sort accounts by balance from lowest to highest:

```java
List<Account> sortedAccounts = accounts.stream()
        .sorted(Comparator.comparingDouble(Account::getBalance))
        .toList();
```

For highest to lowest, reverse the Comparator:

```java
List<Account> highestFirst = accounts.stream()
        .sorted(Comparator.comparingDouble(Account::getBalance).reversed())
        .toList();
```

Think: **sorted = put items in order.**

## 5. Important terminal operations

Terminal operations finish the pipeline and produce a result or perform an action.

### `toList()` — Collect results into a List

```java
List<String> owners = accounts.stream()
        .map(Account::getOwner)
        .toList();
```

Note: `Stream.toList()` was added in Java 16 and returns an unmodifiable List. If you specifically need a mutable ArrayList, use:

```java
List<String> mutableOwners = accounts.stream()
        .map(Account::getOwner)
        .collect(Collectors.toCollection(ArrayList::new));
```

### `count()` — Count matching items

```java
long total = accounts.stream()
        .filter(account -> account.getBalance() > 1000)
        .count();
```

**Result:** `2`.

### `findFirst()` — Find the first matching item

```java
Optional<Account> account = accounts.stream()
        .filter(a -> a.getOwner().equals("Lana"))
        .findFirst();
```

It returns an `Optional<Account>` because a matching account might not exist.

### `anyMatch()` and `allMatch()` — Check conditions

```java
boolean hasRichAccount = accounts.stream()
        .anyMatch(a -> a.getBalance() > 2000);

boolean allHavePositiveBalance = accounts.stream()
        .allMatch(a -> a.getBalance() > 0);
```

- `anyMatch()`: true if at least one item matches.
- `allMatch()`: true if every item matches.

## 6. `reduce()` — Combine items into one result

Use `reduce()` when you want to combine Stream elements into a single value.

For example, calculate the total balance:

```java
double totalBalance = accounts.stream()
        .map(Account::getBalance)
        .reduce(0.0, Double::sum);
```

How it works:
1. `0.0` is the starting value (identity).
2. `Double::sum` adds the next balance to the current result.
3. The final result is one `double` value.

You can also write the combining operation as a lambda:

```java
double total = accounts.stream()
        .map(Account::getBalance)
        .reduce(0.0, (currentTotal, balance) -> currentTotal + balance);
```

For simple numeric calculations, prefer the numeric Stream methods when possible:

```java
double totalBalance = accounts.stream()
        .mapToDouble(Account::getBalance)
        .sum();
```

**Important:** `reduce()` is a terminal operation. Its result is one value, not another Stream. The combining operation should be associative (for example, addition) so the result remains correct if processing is performed in a different order.

## 7. Numeric Stream operations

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

`average()`, `max()`, and `min()` return `OptionalDouble` because the Stream might be empty.

## 8. Grouping with `groupingBy()`

Use `groupingBy()` when you want to organize items into groups based on a property.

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

## 9. Important differences

### Intermediate vs terminal operations

| Intermediate | Terminal |
|---|---|
| `filter()` | `toList()` |
| `map()` | `count()` |
| `sorted()` | `findFirst()` |
| `distinct()` | `forEach()` |
| `limit()` | `reduce()` |
| Returns another Stream | Finishes the pipeline |

### `filter()` vs `map()` vs `forEach()`

| Method | Meaning |
|---|---|
| `filter()` | Keeps matching items |
| `map()` | Transforms each item |
| `forEach()` | Performs an action for each item |

### Collection vs Stream

| Collection | Stream |
|---|---|
| Stores data | Processes data |
| Can usually be reused | Can be used only once |
| Provides methods to add or remove items (depending on type) | Does not provide methods to add or remove source items |

## 10. Common mistakes

1. **Reusing a Stream:** after a terminal operation, create a new Stream.
2. **Forgetting a terminal operation:** intermediate operations alone do not start processing.
3. **Confusing `filter()` and `map()`:** filter keeps items; map transforms them.
4. **Comparing Strings with `==`:** use `.equals()` to compare String content.
5. **Assuming `Stream.toList()` is mutable:** it returns an unmodifiable List. Use `Collectors.toCollection(ArrayList::new)` when you need a mutable ArrayList.
6. **Using `toMap()` with duplicate keys:** this can throw an `IllegalStateException` unless you provide a merge function.
7. **Calling `Optional.get()` without checking:** handle the possibility that no value exists.
8. **Using `parallelStream()` without a reason:** parallel processing is not automatically faster.

## 11. Stream vs normal loop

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

## 12. What should you learn at your level?

| Priority | Methods / concepts |
|---|---|
| **MUST KNOW** | `stream()`, `filter()`, `map()`, `sorted()`, `toList()`, `count()`, `findFirst()`, `anyMatch()`, `allMatch()` |
| **SHOULD KNOW** | `reduce()`, `mapToInt()`, `mapToDouble()`, `sum()`, `average()`, `groupingBy()`, `toMap()` |
| **LATER** | `flatMap()`, advanced `reduce()`, custom Collectors, parallel streams, `Collectors.teeing()` |

## 13. Remember

- A Stream processes data from a collection.
- A pipeline is: **source → intermediate operations → terminal operation**.
- `filter()` keeps items.
- `map()` transforms items.
- `sorted()` orders items.
- `reduce()` combines items into one result.
- Intermediate operations are lazy.
- A Stream is used only once.
- A Stream normally does not change the original collection.

**Recommended next step:** Become comfortable with `filter()`, `map()`, `sorted()`, and terminal operations before moving to advanced Collectors or parallel streams.

**Version note:** The Stream API was introduced in Java 8. `Stream.toList()` was added in Java 16.
