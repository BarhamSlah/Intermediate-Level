# Java Stream API — Beginner-Friendly Notes

**Your level:** Beginner → Intermediate  
**Goal:** Understand the basic idea before learning advanced Stream methods.

You do not need to memorize many methods. Start with the simple ideas in this file.

## 1. Why do we need Streams?

Imagine you have a list of numbers:

```java
List<Integer> numbers = List.of(5, 10, 15, 20);
```

You want to get only numbers greater than 10.

You can use a normal loop. Java Streams give you another way to do this.

**A Stream helps you work with items in a collection.**

A Stream does not store the items. The original list is still your list.

## 2. Start a Stream with `stream()`

```java
numbers.stream()
```

Read it as:

"Start working with the items in the numbers list."

This does not give you a new list yet. It starts a Stream process.

## 3. Choose items with `filter()`

```java
numbers.stream()
       .filter(number -> number > 10)
       .toList();
```

**Result:**

```text
[15, 20]
```

Understand it one part at a time:

- `filter()` means: keep only the items that pass a condition.
- `number` represents one item from the list.
- `number > 10` is the condition.
- If the condition is true, the item stays.
- If the condition is false, the item is ignored.

So, 5 and 10 are ignored. 15 and 20 stay.

## 4. What does `->` mean?

This symbol is used in a **lambda expression**.

For now, understand it like this:

```java
number -> number > 10
```

Read it as:

"For each number, check if it is greater than 10."

- `number` is just a name we choose for the current item.
- You could call it `n` instead.
- The part after `->` says what to check or do.

You do not need to study lambda expressions deeply yet.

## 5. Get the result with `toList()`

```java
List<Integer> result = numbers.stream()
        .filter(number -> number > 10)
        .toList();
```

- `stream()` starts working with the list.
- `filter()` chooses the numbers we want.
- `toList()` gives us the matching numbers in a new list.

Now `result` contains `[15, 20]`.

## 6. Learn `map()` after you understand filter

`map()` is different from `filter()`.

- `filter()` chooses which items stay.
- `map()` changes each item into something else.

Example:

```java
List<Integer> numbers = List.of(1, 2, 3);

List<Integer> doubled = numbers.stream()
        .map(number -> number * 2)
        .toList();
```

**Result:**

```text
[2, 4, 6]
```

Each number is multiplied by 2.

Remember:
- `filter()` = choose items.
- `map()` = change items.

## 7. Two more useful methods

### `count()`

Counts how many items pass through the Stream.

```java
long total = numbers.stream()
        .filter(number -> number > 10)
        .count();
```

For our first list, the result is `2`.

### `forEach()`

Does something with each item. For example, print each number:

```java
numbers.stream()
       .forEach(number -> System.out.println(number));
```

It prints every number. It does not create a new list.

## 8. The basic Stream pattern

Remember this simple pattern:

```java
collection.stream()
          .someOperation()
          .toList();
```

For example:

```java
numbers.stream()
       .filter(number -> number > 10)
       .toList();
```

You start with a collection, process its items, and get a result.

## 9. Important rules

1. A Stream processes items; it does not store them.
2. A Stream usually does not change the original collection.
3. You cannot use the same Stream again after a terminal operation such as `toList()` or `count()`.
4. Streams are not always faster than normal loops.
5. You can still use normal loops. Streams are another tool, not a replacement for every loop.

## 10. What should you learn at your level?

| Learn first | Learn later |
|---|---|
| `stream()` | `sorted()` |
| `filter()` | `findFirst()` |
| `toList()` | `anyMatch()` |
| `map()` | `Optional` |
| `count()` | `reduce()` |
| `forEach()` | `Collectors` and parallel streams |

**My recommendation:** Understand `stream()`, `filter()`, and `toList()` first. Then learn `map()`. Do not rush into advanced methods.

**One sentence to remember:** A Stream lets you process the items in a collection in a clear sequence.
