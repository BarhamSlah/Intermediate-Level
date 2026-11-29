# Java `forEach()` Method — Beginner-Friendly Notes

**Your level:** Beginner → Intermediate  
**Goal:** Understand how `forEach()` works and when to use it instead of a normal `for` loop.

## 1. What is `forEach()`?

`forEach()` is a method that performs an action for every item in a collection, such as a `List` or a `Set`.

For example, if you have a list of names, you can use `forEach()` to print every name.

**Main idea:** Go through every item and do something with it.

## 2. Why do we use it?

Without `forEach()`, you can use a traditional `for` loop:

```java
List<String> names = List.of("Sara", "Ali", "Barham");

for (String name : names) {
    System.out.println(name);
}
```

You can do the same thing with `forEach()`:

```java
names.forEach(name -> System.out.println(name));
```

Both print the names.

`forEach()` can make simple actions shorter and easier to read.

## 3. Understand the syntax

```java
collection.forEach(item -> action);
```

- `collection`: the List or Set you want to go through.
- `forEach()`: visits each item.
- `item`: represents the current item.
- `->`: separates the item name from the action.
- `action`: what Java should do with that item.

For example:

```java
names.forEach(name -> System.out.println(name));
```

Read it as:

"For each name in the list, print that name."

You can choose another name instead of `name`, such as `n`:

```java
names.forEach(n -> System.out.println(n));
```

The result is the same.

## 4. What does `->` mean?

The `->` symbol is used in a **lambda expression**.

For now, remember this simple pattern:

```java
item -> doSomethingWith(item)
```

Read it as:

"For this item, do this action."

You do not need to study all lambda-expression details yet. Just understand that the lambda tells `forEach()` what action to perform.

## 5. Using more than one line

If the action needs more than one statement, use curly braces:

```java
names.forEach(name -> {
    System.out.println("Student:");
    System.out.println(name);
});
```

The statements inside the braces run for each name.

## 6. Using `forEach()` in a Bank Account project

Imagine you have:

```java
List<Account> accounts = new ArrayList<>();
```

To display every account:

```java
accounts.forEach(account -> {
    System.out.println(account.getAccountNumber());
    System.out.println(account.getBalance());
});
```

Java performs the action once for each account.

**Project use:** Displaying accounts, printing names, or performing a simple action for every item.

## 7. `forEach()` vs. a normal `for` loop

| Situation | Better choice |
|---|---|
| Print every item | Either one |
| Perform a simple action on every item | `forEach()` is convenient |
| Need to use `break` or `continue` | Normal loop |
| Need the item position (index) | Normal indexed `for` loop |
| Need more control over the loop | Normal loop |

Important: `forEach()` does not provide a normal `break` or `continue` to stop or skip items. Use a normal loop when you need that control.

## 8. Is Stream `forEach()` the same?

You may also see:

```java
names.stream()
     .forEach(name -> System.out.println(name));
```

This is `forEach()` used at the end of a Stream pipeline.

For now, know the difference:

- `names.forEach(...)`: calls `forEach()` directly on the collection.
- `names.stream().forEach(...)`: starts a Stream, then performs an action for each item.

Both can print every name. You do not need to use a Stream just to print a list.

## 9. Common mistakes

1. **Thinking `forEach()` creates a new list.** It does not. It performs an action for each item.
2. **Thinking it is always better than a normal loop.** It is not. Choose the clearest option.
3. **Trying to use `break` or `continue` inside it.** Use a normal loop if you need to stop or skip iterations.
4. **Changing the collection while going through it.** Adding or removing items from the same collection during `forEach()` can cause errors. Use a suitable alternative when you need to remove items.

## 10. What should you remember?

- `forEach()` performs an action for every item.
- It works directly with collections such as Lists and Sets.
- The lambda expression describes the action.
- It does not create a new collection.
- A normal loop is still useful when you need more control.

## 11. Learning priority

| Priority | What to learn |
|---|---|
| 🔴 MUST KNOW | Collection `forEach()`, basic lambda syntax, reading the `->` symbol |
| 🟡 SHOULD KNOW | Using curly braces for multiple statements; difference from Stream `forEach()` |
| 🟢 LATER | The `Consumer` functional interface, method references, and parallel Stream behavior |

**Recommendation:** Learn to read and use simple `forEach()` expressions. You do not need to memorize the functional-interface details yet.

**One sentence to remember:** `forEach()` visits every item and performs the action you provide.
