# Java Stream API — Simple Notes

**Recommended level:** Beginner → Intermediate

These notes cover the Stream API basics you should understand first. You do not need to learn every Stream method now.

## 1. What is a Stream?

A **Stream** is a way to process data from a collection, such as a `List`.

For example, imagine you have a list of bank accounts. You want to find accounts with more than $1,000.

A Stream helps you do that without writing a long loop.

**Remember:**
- A Stream processes data; it does not store data.
- A Stream does not normally change the original list.
- You can use a Stream only once.

## 2. The three parts of a Stream

Think of a Stream like a simple process:

```text
List of accounts
       |
       v
     filter()
       |
       v
     toList()
       |
       v
List of matching accounts
```

| Part | Meaning |
|---|---|
| Source | Where the data comes from |
| Intermediate operation | Processes the data |
| Terminal operation | Finishes the process and gives a result |

Example:

- `accounts.stream()` — get a Stream from the list.
- `filter(...)` — choose the accounts you want.
- `toList()` — put the results into a new list.

## 3. First example: `filter()`

Imagine this list:

```java
List<Account> accounts = List.of(
    new Account("Barham", 1500),
    new Account("Aso", 300),
    new Account("Lana", 2200),
    new Account("Dilan", 900)
);
```

Find accounts with a balance above $1,000:

```java
List<Account> richAccounts = accounts.stream()
        .filter(acc -> acc.getBalance() > 1000)
        .toList();
```

**Result:** Barham and Lana.

### Understand the important line

```java
.filter(acc -> acc.getBalance() > 1000)
```

- `acc` means one account at a time.
- `getBalance()` gets that account's balance.
- `> 1000` checks whether the balance is above 1,000.
- If the condition is `true`, the account stays.
- If the condition is `false`, the account is skipped.

**Remember:** `filter()` keeps or removes elements. It does not change them.

## 4. The most important methods

### A. `stream()` — Start

```java
accounts.stream()
```

Creates a Stream from the list.

### B. `filter()` — Choose

```java
accounts.stream()
        .filter(acc -> acc.getBalance() > 1000)
```

Keeps only accounts that match the condition.

### C. `map()` — Get or transform something

For example, get only the account owners' names:

```java
List<String> owners = accounts.stream()
        .map(acc -> acc.getOwner())
        .toList();
```

**Result:**

```text
[Barham, Aso, Lana, Dilan]
```

Before `map()`, each element is an `Account`.

After `map()`, each element is a `String` (the owner's name).

**Remember:** `map()` changes what you get from each element.

### D. `toList()` — Get the result as a list

```java
List<Account> result = accounts.stream()
        .filter(acc -> acc.getBalance() > 1000)
        .toList();
```

Finishes the Stream process and returns a list.

### E. `count()` — Count the results

```java
long total = accounts.stream()
        .filter(acc -> acc.getBalance() > 1000)
        .count();
```

**Result:** `2`

### F. `forEach()` — Do something with each element

For example, print every account owner's name:

```java
accounts.stream()
        .map(acc -> acc.getOwner())
        .forEach(name -> System.out.println(name));
```

`forEach()` performs an action for every element. It does not return a new list.

## 5. Understand the difference

| Method | Simple meaning |
|---|---|
| `filter()` | Which elements should stay? |
| `map()` | What do I want to get from each element? |
| `toList()` | Give me the results in a list. |
| `count()` | How many results are there? |
| `forEach()` | Do something with every result. |

This is the main difference to remember:

- **filter = choose**
- **map = transform**
- **forEach = do something**

## 6. What is this `->` symbol?

It is called a **lambda expression**.

You can read this:

```java
acc -> acc.getBalance() > 1000
```

As:

"For each account, check whether its balance is above 1,000."

You do not need to study lambda expressions deeply right now. Just understand that they let you write a small action or condition.

## 7. Stream vs normal loop

Both examples do the same job.

**Using a Stream:**

```java
List<Account> richAccounts = accounts.stream()
        .filter(acc -> acc.getBalance() > 1000)
        .toList();
```

**Using a normal loop:**

```java
List<Account> richAccounts = new ArrayList<>();

for (Account acc : accounts) {
    if (acc.getBalance() > 1000) {
        richAccounts.add(acc);
    }
}
```

Both are correct. Streams give you another way to process data and can make some operations easier to read.

## 8. Important things to remember

1. `stream()` starts processing a collection.
2. `filter()` keeps elements that match a condition.
3. `map()` gets or transforms something from each element.
4. `toList()` returns the results as a list.
5. A terminal operation, such as `toList()` or `count()`, starts the processing.
6. You cannot reuse a Stream after its terminal operation.
7. Streams do not automatically make code faster.

## 9. What should I learn now?

| Priority | Topics |
|---|---|
| **Learn now** | `stream()`, `filter()`, `map()`, `toList()`, `count()`, `forEach()` |
| **Learn later** | `sorted()`, `findFirst()`, `anyMatch()`, `allMatch()`, `Optional` |
| **Not necessary now** | `groupingBy()`, `flatMap()`, `reduce()`, parallel streams, custom Collectors |

**My recommendation:** First understand the difference between `filter()` and `map()`. They are the most important ideas to understand before learning more Stream methods.
