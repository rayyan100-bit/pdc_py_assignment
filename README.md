# Chapter 2: Lists

This chapter demonstrates Python's built-in `list` type. A list is an ordered,
mutable sequence: each item has a position, items can be repeated, and methods
can change the list after it is created. The interactive examples in
[`lists.txt`](lists.txt) cover list creation, common methods, sequence
operations, and sorting. The runnable grocery example applies several of those
ideas to one list.

## Grocery list example

Run the standalone example from the repository root:

```bash
python ch02/grocery_list_example.py
```

The program starts with:

```python
shopping_list = ["apples", "bread", "coffee"]
```

It then builds the list step by step:

1. `append("yogurt")` adds one item at the end.
2. `extend(["carrots", "bread"])` adds each item from another iterable. This
	 keeps both occurrences of `"bread"`; lists do not enforce uniqueness.
3. `insert(1, "bananas")` puts bananas at index 1, shifting the existing items
	 at that index and later positions to the right.

At this point the list is `['apples', 'bananas', 'bread', 'coffee', 'yogurt',
'carrots', 'bread']`. The program inspects it with `count("bread")`, which
returns `2`, and `index("carrots")`, which returns `5`. Positions are
zero-based, so the first item is at index 0. Both methods search from the
beginning; `index()` returns the first matching position.

Next, `pop()` removes and returns the last item, which is `"bread"` here.
`remove("coffee")` then removes the first matching value, regardless of its
position. Finally, `sort()` rearranges the existing list in ascending
lexicographic order, and `len()` reports how many items remain.

The output is:

```text
Shopping list: ['apples', 'bananas', 'bread', 'coffee', 'yogurt', 'carrots', 'bread']
Bread appears 2 times
Carrots are at position 5
Removed the last item: bread
Sorted shopping list: ['apples', 'bananas', 'bread', 'carrots', 'yogurt']
Items remaining: 5
```

## Method and algorithm

There is no custom grocery-list algorithm in this example. Its methodology is
to maintain one ordered collection and apply built-in list operations in a
deliberate sequence: add items, inspect their values and positions, remove
items, then sort and count the remaining items. Each mutation affects the same
`shopping_list` object, so the order of the statements matters. For example,
the item removed by `pop()` depends on which item is last at that point.

The main operations have these typical costs for a list of `n` items (and an
extension containing `k` items):

| Operation | Purpose | Typical cost |
| --- | --- | --- |
| `append(item)` | Add one item at the end | Amortized O(1) |
| `extend(items)` | Add all items from an iterable | O(k) |
| `insert(index, item)` | Insert at a position, shifting later items | O(n) |
| `count(value)` / `index(value)` | Scan for matching values | O(n) |
| `pop()` | Remove and return the final item | O(1) |
| `remove(value)` | Find and remove the first matching value | O(n) |
| `sort()` | Sort the list in place | O(n log n) typical |
| `len(list)` | Get the number of items | O(1) |

These are standard dynamic-array list behaviors. `sort()` changes the list and
returns `None`; use `sorted(shopping_list)` when a separately sorted list is
needed while preserving the original order. `index()` and `remove()` raise
`ValueError` if the requested value is absent, and `pop()` raises `IndexError`
when the list is empty.

## Concepts covered

- **Ordering and indexing:** Lists preserve item order and use zero-based
	positions.
- **Mutation:** Methods such as `append`, `insert`, `pop`, `remove`, and
	`sort` modify the existing list.
- **Duplicates:** A list can hold the same value multiple times; `count()` can
	report repetitions.
- **Value versus position:** `remove(value)` searches by value, while
	`pop(index)` removes by position. Calling `pop()` with no index removes the
	last item.
- **In-place sorting:** `sort()` orders the current list rather than creating a
	new one.

For more examples of list creation, extension, aggregation, concatenation, and
sorting with a key, see [`lists.txt`](lists.txt).
