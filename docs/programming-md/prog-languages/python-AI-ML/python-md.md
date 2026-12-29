# Python Notes

## Python Basics

Current reading:

Run `python3` in the terminal to run python in the terminal. Use `<C-d>` or type `exit()` to leave the Python prompt and return to a terminal prompt.

Use `"""` or three backticks to create multi-line comments in Python.  
The same `"""` syntax is also used to create multi-line string literals.

## Built-in Data Types

In Python, an `int` is an object. Unlike languages like `Java` or `C++`, Python does **NOT** have the concept of `primitive types`. Every value you interact with—whether it is an integer, a boolean, or even a function—is a full-blown object.

There are three distinct **Numeric Types**: integers, floating-point numbers, and complex numbers (`int`, `float`, `complex`).

In addition to `int` and `float`, Python supports other types of numbers, such as `Decimal` and `Fraction`. Python also has built-in support for `complex numbers`.

Division (`/`) always returns a `float`. To do `floor division` and get an integer result you can use the `//` operator; to calculate the remainder you can use `%`.

In Python, like in C, any non-zero integer value is true; zero is false.

---

Strings (`str`) can be _indexed_ (subscripted), with the first character having index 0. There is no separate character type; a character is simply a string of size one.

---

There are 4 built-in data types in Python used to store **collections** of data: `Tuple`, `Dictionary`, `List`, `Set`.

```python
# Using literals for instantiation
list_obj = [1, 2, 3] # list literal

tuple_obj = (404, "Connection Error") # tuple literal

dict_obj = {"one": 1, "two": 2}

set_obj = {1, 2, 3}
```

---

In Python, the `None` keyword represents the absence of a value or a null value. It’s an object that serves as a placeholder when you need to specify that a variable doesn’t hold any valid data or when a function doesn’t return any value.

### Mutation

Consider this example:

```python
foo = ['hi']
print(foo)
# Output: ['hi']

bar = foo
bar += ['bye']
print(foo)
# Output: ['hi', 'bye']
```

What just happened? We were not expecting that! We were expecting something like this:

```python
foo = ['hi']
print(foo)
# Output: ['hi']

bar = foo
bar += ['bye']

print(foo)
# Expected Output: ['hi']
# Output: ['hi', 'bye']

print(bar)
# Output: ['hi', 'bye']
```

It’s not a bug. It’s mutability in action. Whenever you assign a variable to another variable of mutable datatype, any changes to the data are reflected by both variables. The new variable is just an alias for the old variable. This is only true for mutable datatypes. Here is a gotcha involving functions and mutable data types:

```python
def add_to(num, target=[]):
    target.append(num)
    return target

add_to(1)
# Output: [1]

add_to(2)
# Output: [1, 2]

add_to(3)
# Output: [1, 2, 3]
```

You might have expected it to behave differently. You might be expecting that a fresh list would be created when you call `add_to` like this:

```python
def add_to(num, target=[]):
    target.append(num)
    return target

add_to(1)
# Output: [1]

add_to(2)
# Output: [2]

add_to(3)
# Output: [3]
```

Well again it is the mutability of lists which causes this pain. In Python the default arguments are evaluated once when the function is defined, not each time the function is called. You should never define default arguments of mutable type unless you know what you are doing. You should do something like this:

```python
def add_to(element, target=None):
    if target is None:
        target = []
    target.append(element)
    return target
```

Now whenever you call the function without the `target` argument, a new list is created. For instance:

```python
add_to(42)
# Output: [42]

add_to(42)
# Output: [42]

add_to(42)
# Output: [42]
```

## Dictionary & Set

`Dictionaries` (written with curly brackets `{}`) are used to store data values in `key:value` pairs. A dictionary is a collection which is ordered, changeable (mutable) and do _not_ allow duplicated keys.

What makes `dict` different from `list`, `tuple`, and `set` is the fact that it contains key-value pairs instead of individual objects.

- Dictionaries are changeable, meaning that we can change, add or remove items after the dictionary has been created.
- As of Python version 3.7, dictionaries are ordered. In Python 3.6 and earlier, dictionaries are unordered.
- Duplicate keys will overwrite existing values (because of the hashing table mechanism). A key of `1.0` float will overwrite the key of `1` integer.

`dict.keys(), dict.values(), dict.items()` do not return `list` objects. They’re `dict_ keys`, `dict_values`, and dict_items, respectively. What’s most special about these data types is the fact that they’re all `dynamic dictionary view objects`. When the `dict` is updated, the view objects are updated too.  
This dynamic provides great convenience when we access a dictionary’s data because the data is in perfect sync with the dict object.

Always use view objects to access a dict’s data because these view objects are dynamic; they will update when the dictionary’s data is updated.

- `dictionary.get(keyname, value)`
  - `keyname`: Required. The keyname of the item you want to return the value from
  - `value`: Optional. A value to return if the specified key does not exist.

---

`urgencies["Laundry"] == 3` => This syntax to access dict values is called `Subscript notation`.

When you’re accessing a key that doesn’t exist in the dictionary, you encounter the `KeyError` exception

The `dict.get()` method takes input the key and a default value when the key doesn’t exist. When the default argument is omitted, Python uses `None` as the default value. The following code snippet shows some examples:

The get method has the advantage of not raising `KeyError` when the key isn’t in the dictionary. More importantly, it allows you to set a proper default value as the fallback value. You can use get whenever you retrieve values from dictionaries, but I prefer subscript notation, which I find to be more readable.

---

what makes `dict.setdefault()` differ from `get` is that when you call `setdefault`, an extra operation (`dict[key] = default_value`) occurs when the key isn’t in the dictionary:

Avoid using the setdefault method, as it can set the missing key’s value in an unexpected way. Use a more explicit approach, such as the `get` method

---

`dictionaries` have a significant advantage: superior lookup efficiency for retrieving specific items (`O(1)`). Because `sets` have the same underlying storage mechanism (a hash table) as dictionaries, they have the same characteristics—efficient item lookup.

No matter how large the set grows, item lookup takes about the same time. By contrast, the magnitude of lookup time increases linearly as a function of the list’s size.

Unlike sets, which use hash tables to index objects with hash values (section 3.5.2), lists require traverses to examine whether an item is contained, and the time for such traversing depends directly on the number of the list’s items. This contrast in time complexity highlights the benefit of using sets instead of lists when your business need is item lookup.

Each key in a `dict` object and each item in a `set` object has a corresponding hash value.

### Set

k

### Hashable object

When objects are unhashable, they can’t serve as `dict` keys or `set` items.

```python
failed_dict = {[0, 2]: "even"}
# ERROR: TypeError: unhashable type: 'list'
 
failed_set = {{"a": 0}}
# ERROR: TypeError: unhashable type: 'dict'
```

The `TypeError` exception is raised because we’re trying to use unhashable objects as dictionary keys or set items.

- `A hash function should be so computationally robust that it produces different hash values for different objects`. In rare cases, a hash function can produce the same hash value for different objects—a phenomenon termed `hash collision`, which must be handled according to a specified protocol.
- `A hash function should be so consistent that the same objects always have the same hash values`. When you set a password in an application, the password is hashed by the hasher and stored in a database. When you try to log in again, the entered password string would be hashed and compared with the stored hash value. In these two cases, the same password should produce an identical hash value.
- `For more complicated hashers, hashing is one-way traffic`. By design (such as using a random number), it’s almost impossible to reverse-calculate the raw data based on a hash value. This irreversibility is required where cybersecurity is concerned. Even if hackers get a password’s hash value, they can’t figure out the password from the hash value (at least, not easily).

String & integer are `hashable` while `list`, dict, set are `unhashable`. The reason is simple: these unhashable data types are mutable. By design, the hash function generates a hash value based on the content of an object.

The content of mutable data can change after creation. If we magically make a list hashable, when we update the list with the changed content, we expect to have a different hash value. But a hash function should consistently produce the same hash value for the same object, and in this case, we expect the hash value to stay the same for the list object. Apparently, the list’s content change, resulting in a hash-value change, is irreconcilable with the expected consistent hash value for the same list object

> all immutable data types are hashable.

- hashable, immutable: int, float, str, tuple, bool, NoneType
- unhashable, mutable: dict, list, set

strings are also immutable in Python. The indication is that it’s impossible to change a character or a substring in a string.

```python
text = "Hello, World."
 
text[-1] = "!"
# ERROR: TypeError: 'str' object does not support item assignment
```

If you need to replace a substring, don’t forget strings’ `replace` method, which creates a new string, as shown in the following code:

```python
text.replace(".", "!")
# output: 'Hello, World!'
```

---

Like their math counterparts, set objects in Python have a series of convenient methods for checking relationships between set objects.

Thường mình sẽ convert `list` => `set` rồi dùng những methods này.

### Membership Checking

We often need to check whether the data container has the specific item under examination, a functionality that is termed **membership checking**.

Although `lists` support membership testing, you should consider using sets if your application is concerned with membership. Python requires all the items in a set to be unique because under the hood, sets are implemented by means of a hash table, which offers a significant benefit of constant item lookup time, known as O(1) time complexity. By contrast, membership testing lookup time is linear with the length of the list because Python needs to traverse the sequence to find a potential match. The more items a list has, the more time the traverse costs. Thus, you should use sets when your application is concerned with membership testing.

## List & Tuple

- Similarity:
  - Ordered items; objects are accessible through indexing
  - Allow duplicate values

- `Tuple`:
  - is immutable; cannot change, add or remove items after the tuple has been created; cannot reassign item
  - Tuples are written with square brackets `()`
  - `tuple[int, str, str]` is valid syntax each position gets its own type: index `0` must be `int`, index `1` must be `str`, and index `2` must be `str`.

- `List`:
  - is mutable; we can append new items to the end of a list, insert items into the middle, change the items, and remove items.
  - Lists are written with square brackets `[]`
  - Only accept a single type parameter (e.g., `list[str]` or `list[int]`). Passing multiple types like `list[int, str, str]` raises `TypeError: Too many arguments for list; actual 3, expected 1` at runtime.

Lists might contain items of different types, but usually the items all have the same type.

- List is slower than tuple, consumes more memory (due to overhead for change management).
- Tuples are more memory-efficient than lists. When a list and a tuple hold the same data, the list has a larger size than the tuple.

---

Tuples’ immutability doesn’t prevent you from changing their items’ data. If a tuple contains lists, such as `numbers = ([1, 2], [1, 2])`, it’s valid to change the inner lists, such as adding an item to the first list (`numbers[0] .append(3)`). This operation is valid because although we change the content of the inner object, the reference to the object stays the same.

---

In Python, `==` performs value comparison (element-by-element equality and length check), not reference comparison!

```python
["a", "b"] == ["a", "b"]  # True (same contents and order)
["a", "b"] == ["b", "a"]  # False (different order)

a = ["a", "b"]
b = ["a", "b"]
a == b  # True
a is b  # False (different list objects in memory)
```

### Sorting

The items of a `list` is ordered, nên mình sẽ có thể sort. Nếu list chứa items như string, number thì dễ sort. Nếu list chứa `dict` thì more complicated.

The default sorting order is _ascending_. If you specify the `reverse` parameter as `True`, you’ll get the list in descending order.

The `list.sort()` method sorts a `list` object _in place_, which means that sort changes the original list object. And `list.sort()` returns `None`. \
`sorted()` returns a new sorted list without changing the original data. Additionally, `sort()` works exclusively on `lists`, whereas `sorted()` accepts any iterable (tuples, sets, dicts). You can specify a custom sorting function `key` for sorted, too.

---

Using a built-in function as the sorting key

Besides `reverse`, the `sort` method has a `key` parameter. As indicated by its name, this parameter provides a key to the sorting problem. Specifically, you should set `key` with **a function**, which produces a value from each item in the list. These derived values are used for comparison, and the derived order determines the order of the list’s items.

Not only the `sort` method has the `key` parameter. Some other functions, such as `max` and `min`, have the key parameter too. What you learn here can be applied to these functions.

**Each item of the list** is sent to the `key` function. It’s important to note that this `key` function must take exactly one parameter, which corresponds to each item of the list object.

Remember that the function to be set to the key argument should take exactly one parameter.

### Named Tuple

By design, namedtuple is intended to be a lightweight alternative to a full class.

Unlike custom classes, whose instances have per-instance `dict` representations through `__dict__`, named tuples don’t have the underlying dict representations, which makes named tuples a lightweight data model with negligible memory costs. Named tuples can save significant amounts of memory when you need to create thousands of instances.

Each instance of a custom class consumes more memory than an instance of named tuples. When our project evolves, we want our data model to do more things; we’ll move the lightweight data model (named tuple) to a fully equipped custom class.

Compared with built-in types (such as lists, tuples, and dictionaries) and custom classes, named tuples are a more proper, lightweight data model if your business concern is a model to hold data with mostly read-only access requirements. The popular data science Python library pandas, for example, allows you to access each row of its `DataFrame` data model as a named tuple.

---

Named tuple's items have names associated with them. Unlike regular tuples, whose items are accessible by indices, named tuples support dot notation, accessing items just like accessing attributes of a custom class instance.

```python
from collections import namedtuple
 
Task = namedtuple('Task', 'title desc urgency')
task_nt = Task('Laundry', 'Wash clothes', 3)
 
assert task_nt.title == 'Laundry'
assert task_nt.desc == 'Wash clothes'
```

The `namedtuple` is a factory function in the `collections` module. Because it’s a factory function, calling it returns a new class or a new instance object. In this case, we got the `Task` class.

In the `namedtuple` function, we specified the class name and its attributes for the class. Notably, the data model’s attributes can be set as either a single string (with spaces or commas as separators) or a list object

```python
Task = namedtuple('Task', 'title, desc, urgency')

Task = namedtuple('Task', ['title', 'desc', 'urgency'])
```

Note: A named tuple is a tuple object, so it’s immutable, and changing its stored data directly is not allowed.

## Map, Filter and Reduce

`Map` applies a function to all the items in an input_list. Here is the blueprint:

```python
map(function_to_apply, list_of_inputs)
```

Most of the times we want to pass all the list elements to a function one-by-one and then collect the output. For instance:

```python
items = [1, 2, 3, 4, 5]
squared = []
for i in items:
    squared.append(i**2)
```

`Map` allows us to implement this in a much simpler and nicer way. Here you go:

```python
items = [1, 2, 3, 4, 5]
squared = list(map(lambda x: x**2, items))
```

Most of the times we use lambdas with `map` so I did the same. Instead of a list of inputs we can even have a list of functions!

```python
def multiply(x):
    return (x*x)
def add(x):
    return (x+x)

funcs = [multiply, add]
for i in range(5):
    value = list(map(lambda x: x(i), funcs))
    print(value)

# Output:
# [0, 0]
# [1, 2]
# [4, 4]
# [9, 6]
# [16, 8]
```

---

As the name suggests, `filter` creates a list of elements for which a function returns true. Here is a short and concise example:

```python
number_list = range(-5, 5)
less_than_zero = list(filter(lambda x: x < 0, number_list))
print(less_than_zero)

# Output: [-5, -4, -3, -2, -1]
```

The filter resembles a for loop but it is a builtin function and faster.

**Note:** If map & filter do not appear beautiful to you then you can read about `list/dict/tuple` comprehensions.

---

`Reduce` is a really useful function for performing some computation on a list and returning the result. It applies a rolling computation to sequential pairs of values in a list. For example, if you wanted to compute the product of a list of integers.

So the normal way you might go about doing this task in python is using a basic for loop:

```python
product = 1
list = [1, 2, 3, 4]
for num in list:
    product = product * num

# product = 24
```

Now let’s try it with reduce:

```python
from functools import reduce
product = reduce((lambda x, y: x * y), [1, 2, 3, 4])

# Output: 24
```

## Copy Data

Simple assignment in Python never copies data. When you assign a list to a variable, the variable refers to the _existing list_. Any changes you make to the list through one variable will be seen through all other variables that refer to it.:

```python
>>> rgb = ["Red", "Green", "Blue"]
>>> rgba = rgb
>>> id(rgb) == id(rgba)  # they reference the same object
True
>>> rgba.append("Alph")
>>> rgb
["Red", "Green", "Blue", "Alph"]
```

All slice operations return a new list containing the requested elements. This means that the following slice returns a `shallow copy` of the list:

```python
>>> correct_rgba = rgba[:]
>>> correct_rgba[-1] = "Alpha"
>>> correct_rgba
["Red", "Green", "Blue", "Alpha"]
>>> rgba
["Red", "Green", "Blue", "Alph"]
```

## Control Flow: Loops & If Condition

In Python, like in C, any non-zero integer value is true; zero is false.

### for statements

The [`for`](https://docs.python.org/3/reference/compound_stmts.html#for) statement in Python differs a bit from what you may be used to in C or Pascal. Rather than always iterating over an arithmetic progression of numbers (like in Pascal), or giving the user the ability to define both the iteration step and halting condition (as C), Python’s `for` statement iterates over the items of any sequence (a list or a string), in the order that they appear in the sequence. For example (no pun intended):

```python
# Measure some strings:
words = ['cat', 'window', 'defenestrate']
for w in words:
    print(w, len(w))

cat 3
window 6
defenestrate 12
```

Code that modifies a collection while iterating over that same collection can be tricky to get right. Instead, it is usually more straight-forward to loop over a copy of the collection or to create a new collection:

```python
# Create a sample collection
users = {'Hans': 'active', 'Éléonore': 'inactive', '景太郎': 'active'}

# Strategy:  Iterate over a copy
for user, status in users.copy().items():
    if status == 'inactive':
        del users[user]

# Strategy:  Create a new collection
active_users = {}
for user, status in users.items():
    if status == 'active':
        active_users[user] = status
```

### The 	range() Function

If you do need to iterate over a sequence of numbers, the built-in function [`range()`](https://docs.python.org/3/builtins/stdtypes.html#range "range") comes in handy. It generates arithmetic progressions:

```python
>> for i in range(5):
    print(i)
0
1
2
3
4
```

The given end point is never part of the generated sequence; `range(10)` generates 10 values, the legal indices for items of a sequence of length 10. It is possible to let the range start at another number, or to specify a different increment (even negative; sometimes this is called the ‘step’)

## Iterables, Iterator and Iterations

- An `iterable` is any object in Python which has an `__iter__` or a `__getitem__` method defined which can provide us with an `iterator`. Example: `str`, `list`, `set`, `dict`, `tuple`, all sequence data types.
  - All iterable can be used inside a `for` loop.
- An `iterator` is any object in Python which has a `next` (Python2) or `__next__` method defined.
- In simple words `iteration` is the process of taking an item from something e.g a `list`. When we use a loop to loop over something it is called iteration. It is the name given to the process itself.

When you loop over an iterable Python gets an iterator and uses that iterator to do the actual looping.

From Python's perspective, an iterable is anything that you can pass to the built-in `iter` function without a `TypeError` being raised. When you pass an iterable to the built-in `iter` function, an `iterator` will be returned.

```python
# numbers and booleans are not iterables:
>>> iter(4)
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: 'int' object is not iterable

>>> iter(True)
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: 'bool' object is not iterable

# strings and lists are iterables
>>> iter("hello")
<str_iterator object at 0x7f0ecaaa0dc0>

>>> iter([1, 2, 3])
<list_iterator object at 0x7f0ecaa74a00>

>>> iter({1, 2, 3})
<set_iterator object at 0x7f0ecaa19a40>

>>> iter((1, 2, 3))
<tuple_iterator object at 0x7f0ecaa74a00>
```

Once you have an iterator, you can call `next` on it to repeatedly get the next item from it. Iterators are _consumed_ as you ask them for items. Once there are no more items left in an iterator, calling `next` on it will raise a `StopIteration` exception. Iterators that have been fully consumed are sometimes called _exhausted_.\
Not all iterators can be exhausted (they can keep giving next values forever if they want)

```python
>>> s = "Hi!"
>>> i = iter(s)
>>> next(i)
'H'
>>> next(i)
'i'
>>> next(i)
'!'
>>> next(i)
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
StopIteration
```

`Iterability` refers to the characteristic of an object being an iterable, such that it can be converted to an iterator for iteration.

---

The strangest fact about iterators is that they are _also_ iterables. Remember that from Python's perspective an iterable is something that you can pass to the `iter` function to get an iterator from it. When you pass an iterator to the `iter` function it'll return itself back:

```python
>>> s = "Hi!"
>>> i = iter(s)
>>> i
<str_iterator object at 0x7f0ecaaa0dc0>
>>> j = iter(i)
>>> j
<str_iterator object at 0x7f0ecaaa0dc0>
>>> i is j
True
>>> next(i)
'H'
>>> next(j)
'i'
>>> next(i)
'!'
>>> next(j)
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
StopIteration
```

- Every iterator IS an iterable. It implements both `__iter__()` (which returns `self`) and `__next__()`. Once it runs out of items, it is exhausted and cannot be looped over again.
- NOT every iterable is an iterator. Iterable is anything you can loop over (lists, tuples, dicts, strings, sets). It implements `__iter__()`, which returns a fresh iterator. You can loop over it as many times as you want.

```python
nums = [1, 2, 3]          # Iterable (NOT an iterator)
next(nums)                # TypeError: 'list' object is not an iterator

it = iter(nums)           # Iterator (IS also an iterable)
next(it)                  # -> 1
next(it)                  # -> 2
for x in it:              # Works because every iterator is an iterable
    print(x)              # -> 3
```

Because `nums` is an iterable, calling `iter(nums)` hands you a brand-new iterator each time. Because `it` is already an iterator, it works with `next()` _and_ with `for` loops—until it's empty.

---

Example: Turning a `list` (iterable) into an iterator

```python
nums = [10, 20, 30]      # Iterable (has __iter__, no __next__)
it = iter(nums)          # Iterator (created by calling nums.__iter__())

print(next(it))          # 10
print(next(it))          # 20
print(next(it))          # 30
print(next(it))          # Raises StopIteration!
```

Example: What a for loop does under the hood

```python
# When you write
for x in [10, 20, 30]:
    print(x)

# Python silently does this:
it = iter([10, 20, 30])
while True:
    try:
        x = next(it)
        print(x)
    except StopIteration:
        break
```

Example: Building your own custom Iterator

```python
class CountUpTo:
    def __init__(self, max_num):
        self.current = 1
        self.max_num = max_num

    def __iter__(self):
        return self

    def __next__(self):
        if self.current > self.max_num:
            raise StopIteration
        val = self.current
        self.current += 1
        return val

counter = CountUpTo(3)
print(next(counter))  # 1
print(next(counter))  # 2
print(next(counter))  # 3
# next(counter) -> StopIteration
```

(Note: Python **generators**—functions that use `yield`—are just a much shorter way to write iterators like `CountUpTo` without writing `__iter__` and `__next__` manually.)

---

Instead of using literal instantiation, `list`, `tuple`, `dict`, and `set` constructors can take an `iterable` to create a corresponding object.

```python
integers_list = list(range(10))
assert integers_list == [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
 
integers_tuple = tuple(integers_list)
assert integers_tuple == (0, 1, 2, 3, 4, 5, 6, 7, 8, 9)
 
dict_items = [("zero", 0), ("one", 1), ("two", 2)]
integers_dict = dict(dict_items)
assert integers_dict == {'zero': 0, 'one': 1, 'two': 2}
 
even_numbers = (-2, 4, 0, 2, 4, 2)
unique_evens = set(even_numbers)
assert unique_evens == {0, 2, 4, -2}
```

In the below code example, the map function applies the built-in float function (it’s the float constructor, to be precise) to each string, and the list constructor takes the created map iterator to create a list object of floating-point numbers.

```python
numbers_str = ["1.23", "4.56", "7.89"]
 
numbers_float = list(map(float, numbers_str))
 
assert numbers_float == [1.23, 4.56, 7.89]
```

### How for loop work

Python's `for` loops _do not_ rely on indexes. They rely on iterators.

We can use the rules of the iterator protocol to re-implement a `for` loop using a `while` loop, essentially recreating the work that Python does whenever it evaluates a `for` loop.

```python
def print_each(iterable):
    for item in iterable:
        print(item)

# Equivalent to
def print_each(iterable):
    iterator = iter(iterable)
    while True:
        try:
            item = next(iterator)
        except StopIteration:
            break  # Iterator exhausted: stop the loop
        else:
            print(item)
```

You can see that the `while` loop will go on forever unless the iterator we got from the input iterable has ended (and `StopIteration` is raised). It is possible to make infinitely long iterables, so it's possible this loop will go forever.

### Generator

When a generator function is called, it returns an iterator. The code inside the function is not executed yet, it is only compiled. The function only executes when you iterate over the generator.

`Generators` are `iterators`, but you can only iterate over them once. It’s because they do not store all the values in memory, they generate the values on the fly. You use them by iterating over them, either with a ‘for’ loop or by passing them to any function or construct that iterates. Most of the time `generators` are implemented as functions. However, they do not `return` a value, they `yield` it. Here is a simple example of a `generator` function:

The `yield` keyword is what makes a function a generator. When `yield` is encountered, the function's state is saved, and the value is returned. The next time the generator is called, it continues from where it left off.

```python
def generator_function():
    for i in range(10):
        yield i

for item in generator_function():
    print(item)

# Output: 0
# 1
# 2
# 3
# 4
# 5
# 6
# 7
# 8
# 9
```

It is not really useful in this case. Generators are best for calculating large sets of results (particularly calculations involving loops themselves) where you don’t want to allocate the memory for all results at the same time. Many Standard Library functions that return `lists` in Python 2 have been modified to return `generators` in Python 3 because `generators` require fewer resources.

Here is an example `generator` which calculates fibonacci numbers:

```python
# generator version
def fibon(n):
    a = b = 1
    for i in range(n):
        yield a
        a, b = b, a + b
```

Now we can use it like this:

```python
for x in fibon(1000000):
    print(x)
```

This way we would not have to worry about it using a lot of resources. However, if we would have implemented it like this:

```python
def fibon(n):
    a = b = 1
    result = []
    for i in range(n):
        result.append(a)
        a, b = b, a + b
    return result
```

It would have used up all our resources while calculating a large input. We have discussed that we can iterate over `generators` only once but we haven’t tested it. Before testing it you need to know about one more built-in function of Python, `next()`. It allows us to access the next element of a sequence. So let’s test out our understanding:

```python
def generator_function():
    for i in range(3):
        yield i

gen = generator_function()
print(next(gen))
# Output: 0
print(next(gen))
# Output: 1
print(next(gen))
# Output: 2
print(next(gen))
# Output: Traceback (most recent call last):
#            File "<stdin>", line 1, in <module>
#         StopIteration
```

As we can see that after yielding all the values `next()` caused a `StopIteration` error. Basically this error informs us that all the values have been yielded. You might be wondering why we don’t get this error when using a `for` loop? Well the answer is simple. The `for` loop automatically catches this error and stops calling `next`. Did you know that a few built-in data types in Python also support iteration? Let’s check it out:

```python
my_string = "Yasoob"
next(my_string)
# Output: Traceback (most recent call last):
#      File "<stdin>", line 1, in <module>
#    TypeError: str object is not an iterator
```

Well that’s not what we expected. The error says that `str` is not an iterator. Well it’s right! It’s an iterable but not an iterator. This means that it supports iteration but we can’t iterate over it directly. So how would we iterate over it? It’s time to learn about one more built-in function, `iter`. It returns an `iterator` object from an iterable. While an `int` isn’t an iterable, we can use it on string!

```python
int_var = 1779
iter(int_var)
# Output: Traceback (most recent call last):
#   File "<stdin>", line 1, in <module>
# TypeError: 'int' object is not iterable
# This is because int is not iterable

my_string = "Yasoob"
my_iter = iter(my_string)
print(next(my_iter))
# Output: 'Y'
```

### The zip() function

The built-in `enumerate`, `zip`, and [`reversed`](https://www.pythonmorsels.com/looping-in-reverse/) functions all return iterators.

```python
>>> enumerate("hey")
<enumerate object at 0x7f016721ca00>

>>> reversed("hey")
<reversed object at 0x7f01672da250>

>>> zip("hey", (4, 5, 6))
<zip object at 0x7f016721cb80>
```

---

Below, the `zip()` function joins the `id_numbers` and `titles` side by side, forming a _zip iterator_ that renders elements consisting of one item from each iterable.

```python
id_numbers = [101, 102, 103]
titles = ["Laundry", "Homework", "Soccer"]

zipped_tasks = dict(zip(id_numbers, titles))
assert zipped_tasks == {101: "Laundry", 102: "Homework", 103: "Soccer"}

# `zip()` returns an iterator, and `dict()` accepts _any_ iterable of `(key, value)` pairs—including an iterator.
```

The zip function joins two or more `iterables`, with each iterable contributing one item to the zip iterator’s elements. Most of the time, you use two iterables in a zip function, which mimics the action of your real-world jacket’s zipper. Thus, if you’re confused about what the `zip` function does, think about what your jacket’s zipper does: joins two rows of teeth, with the rows alternating to form a pair.

You may know that zipping is a file-compression concept. In Python, the `zipfile` module provides the related functionalities of zipping and unzipping files

### List, Dictionary, and Set Comprehensions

`list comprehension` is a concise way of creating list objects.

```python
numbers = [1, 2, 3, 4] # a list using []
squares = [x * x for x in numbers]

assert squares == [1, 4, 9, 16]

# example 2
>>> squares = [number * number for number in range(10)]
>>> squares
[0, 1, 4, 9, 16, 25, 36, 49, 64, 81]
```

list comprehension doesn’t look like literals, as it doesn’t list the items directly, but it doesn’t look like the constructor approach either, as it doesn’t call `list()`.

The general syntax is: `[ {expression} for {item} in {iterable} ]`, in which the expression is a specific operation using each item of the iterable.

```python
from collections import namedtuple
 
Task = namedtuple("Task", "title, description, urgency") 
tasks = [
    Task("Homework", "Physics and math", 5),
    Task("Laundry", "Wash clothes", 3),
    Task("Museum", "Egypt exhibit", 4)
]

titles = [task.title for task in tasks] # list comprehension
assert titles == ['Homework', 'Laundry', 'Museum']
```

list comprehension is easier to read than using `map()` & lambda function.

---

we can create `dict` objects by using comprehension

The general syntax is `{expr_key: expr_value for item in iterable}`

```python
title_dict0 = {}
# using for loop
for task in tasks:
    title_dict0[task.title] = task.description
# using comprehension
title_dict1 = {task.title: task.description for task in tasks}

assert title_dict0 == title_dict1
```

### The enumerate() function

The built-in `enumerate()` function adds a counter to an iterable and returns it as an enumerate object, which can be used directly in loops.

```python
>>> list(enumerate(["a", "b", "c", "d"]))
[(0, 'a'), (1, 'b'), (2, 'c'), (3, 'd')]

>>> letters = ["a", "b", "c"]
>>> for index, letter in enumerate(letters):
...     print(index, letter)
...
0 a
1 b
2 c

# Another example
my_list = ['apple', 'banana', 'grapes', 'pear']
for counter, value in enumerate(my_list):
    print counter, value

# Output:
# 0 apple
# 1 banana
# 2 grapes
# 3 pear
```

## Dealing with Sequence Data

Every `Sequence` is an `Iterable`, but not every `Iterable` is a `Sequence`.

In Python (`collections.abc`), the difference comes down to **how you can access the elements**:

- `Iterable`: Anything you can loop over one item at a time (`for x in obj:`). It only needs `__iter__()` (or `__getitem__` from index 0). It might have no known length, no indexing, and might only be readable **once** (e.g., generators, file streams, `dict_items`, sets).
- `Sequence`: An  indexed, ordered, reusable collection with a known length that supports integer indexing (`seq[0]`, `seq[-1]`), slicing (`seq[1:3]`), `len(seq)`, and membership checks (`x in seq`).

All built-in sequence types can be indexed and sliced: `list`, `tuple`, `str`, `bytes`, and `range`.

### Slicing

One shared characteristic of `lists` and `tuples` is that the held items have a specific **order**. These two data structures are examples of the more general data type `sequence`. Python has other sequence data types, such as `strings` and `bytes`.

When we want to retrieve a subsequence of a `list` object, we can use slicing. The simplest form of slicing is `list[start:end]`, and the items between the start and end indices (the item at the end index is _excluded_) are retrieved:

```python
fruits = ["apple", "orange", "banana", "strawberry"]
assert fruits[1:3] == ["orange", "banana"]`
```

By default, the start index is zero, so if you want to retrieve the first `n` items, the Pythonic way is by omitting the start index and using `list[:end]`.  
By default, the end index is the length of the list, and slicing selection doesn’t include the end index, so if you want to retrieve the last `n` items of a list, you use `list[start:]`. As you can tell, ignoring the start or end index removes the unnecessary code and improves readability:

```python
assert fruits[:3] == ["apple", "orange", "banana"]
 
assert fruits[1:] == ["orange", "banana", "strawberry"]

>>> word = 'Python'
>>> word[:2]   # character from the beginning to position 2 (excluded)
'Py'
>>> word[4:]   # characters from position 4 (included) to the end
'on'
>>> word[-2:]  # characters from the second-last (included) to the end
'on'
```

---

While indexing is used to obtain individual characters, slicing a string `str` returns a substring.

One way to remember how slices work is to think of the indices as pointing _between_ characters, with the left edge of the first character numbered 0. Then the right edge of the last character of a string of _n_ characters has index _n_, for example:

```txt
 +---+---+---+---+---+---+
 | P | y | t | h | o | n |
 +---+---+---+---+---+---+
 0   1   2   3   4   5   6
-6  -5  -4  -3  -2  -1
```

---

Assignment to slices is also possible, and this can even change the size of the list or clear it entirely:

```python
>>> letters = ['a', 'b', 'c', 'd', 'e', 'f', 'g']
>>> letters
['a', 'b', 'c', 'd', 'e', 'f', 'g']

# replace some values
>>> letters[2:5] = ['C', 'D', 'E']
>>> letters
['a', 'b', 'C', 'D', 'E', 'f', 'g']

# now remove them
>>> letters[2:5] = []
>>> letters
['a', 'b', 'f', 'g']

# clear the list by replacing all the elements with an empty list
letters[:] = []
letters
[]
```

### Unpack a Sequence, Tuple Unpacking

Trong Python, có một syntax gọi là `Tuple Unpacking` gần giống như object destructuring trong javascript.

Unpacking short sequences with one-to-one correspondence.

When we work with tuples that contain a few items and need to use all items, we use one-to-one unpacking, in which each item is assigned to a matching variable:

```python
task = (1001, "Laundry", 5)
task_id, task_title, task_urgency = task

print(task_id, task_title, task_urgency)
# output: 1001 Laundry 5

user_data = ("python_user", 35, "male")
username, age, gender = user_data
print(username, age, gender)
# output: python_user 35 male
```

---

Retrieving consecutive items using the starred expression

In the preceding section, we retrieved multiple items by using the one-to-one unpacking technique, which works well with tuples that contain a few items. When the tuples have more items, we may want to retrieve some items as separate variables and some consecutive items as a single variable.

```python
player_scores = [6.1, 6.5, 6.8, 7.1, 7.3, 7.6, 8.2, 8.9]

lowest2, *middles2, highest2 = player_scores
final2 = sum(middles2) / len(middles2)
 
assert lowest0 == lowest2 == player_scores[0]
assert middles0 == middles2 == player_scores[1:-1]
assert highest0 == highest2 == player_scores[-1]
```

A starred expression produces a `list` object of the captured items, regardless of the data type of the original sequence. We can observe this effect with a str object, as shown in the following code snippet. Don’t make the mistake of assuming that the variable b is a str object consisting of all the characters in the middle:

```python
a, *b, c = "abcdefg"
assert b == ['b', 'c', 'd', 'e', 'f']
```

`The number of captured items in the list object can be zero`. If all items are unpacked with the proper number of variables, leaving zero items to account for, the starred expression produces an empty list. Observe this effect:

`One assignment can use only one starred expression.` Trying to use two starred expressions is a syntax error. The reason is simple: a starred expression is intended to capture all items that are not accounted for, so when two starred expressions are used, it’s impossible to determine which one should capture which items:

---

Denoting unwanted items with underscores to remove distraction

`task_id, _, _, task_status = task`

- You can use as many underscores as applicable.
- The underscores are valid variable names.
- You can combine an asterisk and underscore in the starred expression. The following code snippet shows an example:

```python
task = (1001, "Laundry", "Wash clothes", "completed") 
task_id, *_, task_status = task
```

---

You can use parentheses to create layers during unpacking.

```python
list = [1, (2, 3), 4]

a, (b, c), d = list
print(a, b, c, d) # 1 2 3 4
```

## Functions

Every Python function returns a value, although sometimes implicitly (return `None`). When we define a function that doesn’t return anything, it is still evaluated to return `None`.

---

Function in python can return multiple values (technically it returns a `tuple`).

```python
from statistics import mean, stdev

def generate_stats(measures):
   measure_mean = mean(measures)
   measure_std = stdev(measures)
   return measure_mean, measure_std
```

Although it appears that we’re returning two values in the function definition. These two values are packed into a single `tuple` object. In other words, strictly speaking, when we appear to return multiple values in a function definition, we’re returning a single variable that is a tuple object consisting of these values. Please note that as discussed regarding `tuple unpacking`, parentheses are optional for creating a tuple object.

You can apply the tuple unpacking technique to using the multiple values returned from a function, which is a concise, Pythonic way to access the individual items of the returned tuple object, as shown in the next listing.

```python
m_mean, m_std = generate_stats(measures)

print(f"Mean: {m_mean}; SD: {m_std}")
# output: Mean: 5.6; SD: 0.8786353054595518
```

Unlike Python, a Java method can only return a single value (or `void`). Java is a strictly typed language and its method signatures are defined by a single return type (e.g., `public int myMethod()`)

---

Nên viết `docstring` cho functions trong python, giống jsdoc, `javadoc`.

### Type Hints

By default, Python does NOT require or enforce return types in a method signature.

Proper type hints tell users what kinds of arguments our functions take and what value our functions return, making our functions more understandable.

Python is `dynamically typed`—the type of variables can change after their creation.

Even though Python is a dynamically typed language, we can provide type hints to the variables that we create in Python. This feature, known as `type hinting`, was added to Python 3.6. To provide a type hint, you use a semicolon after the variable name, after which you specify the type of the variable. Following are some examples:

```python
number: int = 3

name: str = "John"

primes: list = [1, 2, 3]
```

It’s important to know that type hinting doesn’t make Python a statically typed language and that it doesn’t enforce the typing of the variable. You can still assign a value of a different type to a variable that you create with type hinting and run the of code without problems.

---

Using type hints in a function

The syntax `-> data_type` is used to indicate the type for the return value.

```python
from statistics import mean, stdev

def generate_stats(measures: list) -> tuple:
   measure_mean = mean(measures)
   measure_std = stdev(measures)
   return measure_mean, measure_std
```

---

Using arguments with default values

I’ve covered how to set a default value for a parameter in a function definition. When this feature is combined with type hints, all we need to know is the order of the sequence: type hint first and then the default value. The following code snippet shows an example:

```python
def calculate_product(a: int, b: int, multiplier: int = 1) -> int:
   c = a * b * multiplier
   return c
```

The parameter `multiplier` has a default value of `1` with the `int` type. Please note that the spaces used in specifying the parameter’s default value and type are necessary because they help improve the readability of the code. Specifically, you should have spaces before and after the type and the `=` sign.

---

Working with custom classes

When our project grows, we introduce new classes to manage the data. These classes are new types, and we can use them as we do built-in data types such as `int`, `tuple`, and `dict`. The following listing shows how to include custom classes in function definitions by using type hints.

```python
from collections import namedtuple
 
Task = namedtuple("Task", "title description urgency")
 
class User:
    pass # Uses the pass statement as a placeholder
 
def assign_task(pending_task: Task, user: User):
    pass
```

We define two classes: `Task` (using the named tuple technique) and `User` (using a typical class definition). When these classes are defined, we can use them immediately. Python knows these classes are types and that they can be used to indicate the types of the arguments in a function definition.

The `pass` statement is used where code is required to fulfill syntactical requirements. As a placeholder, the `pass` statement does nothing. In the body of a class definition, we’re required to write code to implement the class. In this case, however, we can use pass to validate the class definition.

---

Working with container objects

We have learned that several built-in data types, such as list and tuple, are containers because they can hold other objects. When it comes to type hints for these containers, you may notice that providing a type for the container itself isn’t always meaningful enough.

```python
def complete_tasks_hinted(tasks: list[Task]):
   for task in tasks:
       pass
```

Instead of using only `list`, you can use a pair of brackets following `list` to include the expected data type of the contained objects. In our case, we expect the list object to contain `Task` objects but not str objects. With this change, you’ll notice that the IDE can give you a warning when you use a list object of an incompatible data type, such as strings

---

Taking multiple data types

```python
from statistics import mean, stdev

def generate_stats(measures: list[float] | tuple[float, ...]) 
  -> tuple[float, float]:
   measure_mean = mean(measures)
   measure_std = stdev(measures)
   return measure_mean, measure_std
```

### Positional & keyword arguments

You may have noticed that when we call functions, in the parentheses, we sometimes use the arguments directly, and at other times, we use identifiers preceding the specified arguments. We have different terms for these two types of arguments.

- When the arguments have associated identifiers, they’re `keyword arguments`, and these identifiers are used in the function body to refer to these arguments.  
- When the arguments don’t have associated identifiers, they’re `positional arguments`. In other words, Python processes these arguments based on the arguments’ positions according to the sequence in the function definition.

To understand the distinction between keyword and positional arguments, consider a simple function:

```python
def multiply_numbers(a, b):
   return a * b

# Positional
multiply_numbers(1,2) # a = 1, b = 2
multiply_numbers(2,1) # a = 2, b = 1

# Keyword
multiply_numbers(a=3, b=4)
multiply_numbers(b=4, a=3)

# Positional and Keyword
multiply_numbers(5, b=6) # a = 5, b = 6
multiply_numbers(b=6, 5) # SyntaxError
```

For a typical function like `multiply_numbers()`, we can set the parameters as either positional or keyword arguments. There are a few ways to call this function with two parameters.

- Key points regarding the use of positional and keyword arguments:
  - When you use _positional arguments_, the order of these arguments matters. The arguments will be matched with the original parameters in the function head.
  - When you use `keyword arguments`, the order of these arguments doesn not matter. The arguments will be used according to the supplied keywords/identifiers.
  - When you use _both_ positional and keyword arguments, you have to place _positional arguments before_ any keyword arguments. Otherwise, you’ll raise a `SyntaxError`.

### Positional-only and keyword-only arguments

There are two more advanced ways to specify how the arguments should be set: `positional-only arguments` can be set only positionally, and `keyword-only arguments` can be set only with identifiers. If you recall, the `sort` method has the following head: `sort(*, key=None, reverse=False)`. The `*` specifies that all the arguments behind it should be set only as keyword-only arguments.

By reinforcing keyword-only arguments, you’re forcing readers to use keyword arguments, so they know exactly what parameters they’re setting. You can use this feature if you want some arguments to be set only as keyword arguments.

---

For positional-only arguments, look at the sum function: `sum(iterable, /, start=0)`. The `/` specifies that the arguments **before** it should be set only as positional arguments. This feature can be useful, but in your code, you rarely need to set arguments that can be used only as positional arguments.

### `*args` and `**kwargs`

> Increase function flexibility with `*args` and `**kwargs`

First of all, let me tell you that it is not necessary to write `*args` or `**kwargs`. Only the `*` (asterisk) is necessary. You could have also written `*var` and `**vars`. Writing `*args` and **kwargs is just a convention. So now let’s take a look at *args first.

`*args` and `**kwargs` are mostly used in function definitions. *args and **kwargs allow you to pass an unspecified number of arguments to a function, so when writing the function definition, you do not need to know how many arguments will be passed to your function. *args is used to send a non-keyworded variable length argument list to the function. Here’s an example to help you get a clear idea:

```python
def test_var_args(f_arg, *argv):
    print("first normal arg:", f_arg)
    for arg in argv:
        print("another arg through *argv:", arg)

test_var_args('yasoob', 'python', 'eggs', 'test')

# This produces the following result:
first normal arg: yasoob
another arg through *argv: python
another arg through *argv: eggs
another arg through *argv: test
```

How to define a function that accepts a variable number of **positional arguments**.

```python
def stringify(*items): # all arguments go into one tuple
   print(f"got {items} in {type(items)}")
   return [str(item) for item in items]
    
result = stringify(1, 2.5, True, "hi")
# got (1, 2.5, True, 'hi') in <class 'tuple'>

def stringify_a(item0, *items): # the remaining go to items tuple
   print(item0, items)

result = stringify_a(1, 2, 3, 4)
# 1 (2, 3, 4)

def stringify_b(*items, item0): # Invalid, Python doesn’t know where to stop
   print(item0, items)
```

---

How to define a function that accepts a variable number of keyword arguments

`**kwargs` allows you to pass keyworded variable length of arguments to a function. You should use **kwargs if you want to handle named arguments in a function. Here is an example to get you going with it:

```python
def greet_me(**kwargs):
    for key, value in kwargs.items():
        print("{0} = {1}".format(key, value))

>>> greet_me(name="yasoob")
name = yasoob
```

`**kwargs` (keyword arguments) allows a function to accept any number of named arguments that weren't defined in its parameter list. It collects these arguments into a dictionary, where the keys are the argument names and the values are the argument values.

```python
def greet_user(**kwargs):
    print(kwargs)

greet_user(name="Alice", age=30, city="New York")
# Output: {'name': 'Alice', 'age': 30, 'city': 'New York'}
```

We know that the variable number of positional arguments is packed as a `tuple` object. In a similar fashion, the variable number of _keyword arguments_ is packed into a single object: a `dict`.

```python
def create_report(name, **grades):
   print(f"got {grades} in {type(grades)}")
   report_items = [f"***** Report Begin for {name} *****"]
   for subject, grade in grades.items():
       report_items.append(f"### {subject}: {grade}")
   report_items.append(f"***** Report End for {name} *****")
   print("\n".join(report_items))

create_report("John", math=100, phys=98, bio=95)
# output the following lines:
got {'math': 100, 'phys': 98, 'bio': 95} in <class 'dict'>
***** Report Begin for John *****
### math: 100
### phys: 98
### bio: 95
***** Report End for John *****
```

---

When you use `**kwargs` in a function, you should remember the syntax rule that `**kwargs` should be placed _after_ all the other parameters. Related to this rule, positional arguments should be placed before all the keyword arguments.

In general, positional arguments should always precede keyword arguments. `*args` should be the last positional argument, and `**kwargs` should be the last keyword argument.

```python
def example(arg0, arg1, *args, kwarg0, kwarg1, **kwargs):
    pass
```

---

Using *args and **kwargs to call a function with a list or dictionary of arguments.

Just consider that you have this little function:

```python
def test_args_kwargs(arg1, arg2, arg3):
    print("arg1:", arg1)
    print("arg2:", arg2)
    print("arg3:", arg3)
```

Now you can use *args or **kwargs to pass arguments to this little function. Here’s how to do it:

```python
# first with *args
>>> args = ("two", 3, 5)
>>> test_args_kwargs(*args)
arg1: two
arg2: 3
arg3: 5

# now with **kwargs:
>>> kwargs = {"arg3": 3, "arg2": "two", "arg1": 5}
>>> test_args_kwargs(**kwargs)
arg1: 5
arg2: two
arg3: 3
```

---

Although using `*args` and `**kwargs` helps improve the flexibility of the defined functions, it’s less explicit to the function’s users regarding the applicable parameters. Thus, we shouldn’t abuse this feature. Only when you can’t know how many positional or keyword arguments you expect the function to accept should you consider using `*args` and **kwargs. In general, it’s preferred to use explicitly named positional and keyword arguments in a function definition, because these argument names clearly indicate what the parameters are presumed to be doing.

### Lambda Functions

anonymous functions = lambda function/expression. This name is derived from the lambda calculus in mathematics.

Phải dùng `lambda` keyword thay vì `def` như named functions.

```python
lambda args: expression
```

Don’t forget that you need to append a colon to the arguments. When the lambda function contains no arguments, the colon is still required before you specify the expression.

Unlike regular functions, which may return an object, lambda functions don’t return anything. When they do, you get a syntax error:

```python
lambda  x: return x * 2
 
# ERROR: SyntaxError: invalid syntax
```

lambdas use expressions as opposed to statements, and `return x * 2` is a kind of statement.

```python
tasks = [
   {'title': 'Laundry', 'desc': 'Wash clothes', 'urgency': 3},
   {'title': 'Homework', 'desc': 'Physics + Math', 'urgency': 5},
   {'title': 'Museum', 'desc': 'Egyptian things', 'urgency': 2}
]

tasks.sort(key=lambda x: x['urgency'], reverse=True)
```

This lambda function takes one parameter, which stands for each dict object of the list object.

### Functions as objects

everything is an object in Python. Python treats functions like objects too.

- You can store functions in data container (dictionary)
- You can pass function as argument
- You can use function as return value from methods

### Checking functions’ Performance with Decorators

`Decorators` are **functions** that provide additional functionalities to the `decorated functions`. It’s important to note that decorators don’t change the way the decorated functions work; thus, we call this process `decoration`.

```python
import random
import time

def logging_time(func):
   def logger(*args, **kwargs):
       print(f"--- {func.__name__} starts")
       start_t = time.time()
       value_returned = func(*args, **kwargs)
       end_t = time.time()
       print(f"*** {func.__name__} ends; used time: {end_t - start_t:.2f} s")
       return value_returned
   return logger

@logging_time
def example_func2():
   random_delay = random.randint(3, 5) * 0.1
   time.sleep(random_delay)

example_func2()
# output the following two lines:
--- example_func2 starts
*** example_func2 ends; used time: 0.40 s
```

The function `example_func2()` will be decorated by the decorator function `logging_time`. We can apply this decorator function to as many functions as we like, as in this example:

```python
@logging_time
def example_func3():
   pass

@logging_time
def example_func4():
   pass

@logging_time
def example_func5():
   pass
```

The decorator function to multiple functions to perform the shared functionalities.

In essence, a decorator processes a function (take the function in as input), and we call this process `decoration`.

decoration is a process of creating a closure by sending an existing function to the decorator

---

A decorator is a kind of higher-order function; a decorator is a closure-generated function. Decoration is a process of creating a closure by sending an existing function to the decorator.

---

Every Python function returns a value either implicitly as `None` or as an explicitly returned value. Thus, when we define the inner function, we shouldn’t forget to add the `return` statement. Specifically, the return value should be the one that you get by calling the decorated function.

---

While Python Decorators and Java Annotations look very similar (both use the `@` symbol above a function or method), they are fundamentally different in how they work.

In short: Java Annotations are metadata (labels), while Python Decorators are active code (wrappers).

### Use Generator functions as a memory-efficient data provider

As a special kind of iterator, a `generator` is created from a `generator function`. Because a generator is an iterator, it can render its items one by one. A generator is special because it doesn’t store its items, and it retrieves and renders its items when needed. This characteristic means that it’s a memory-efficient iterator for data rendering.

```python
def perfect_squares(limit):
    n = 1
    while n <= limit:
        yield n * n
        n += 1
 
squares_gen = perfect_squares(upper_limit)
 
sum_gen = sum(squares_gen)
 
assert sum_gen == sum_list == 333333833333500000
```

The `perfect_squares` function is a `generator function`. By calling this function with `upper_limit`, we’re creating a `generator` named `squares_gen`. This generator renders perfect squares: $1^2, 2^2, 3^2, 4^2, ...$ until $1,000,000^2$.

The most significant feature to observe is the `yield` keyword, which is the hallmark of a generator function. Whenever the operation executes to the yield line, it provides the item `n * n`. The coolest thing about a generator is the fact that **it remembers which item it should yield next**.

## Decorator

Python decorators allow you to modify or extend the behavior of functions and methods without changing their actual code. When you use a Python decorator, you wrap a function with another function, which takes the original function as an `argument` and returns its modified version.

### Reviewing Functions

First of all let’s understand functions in Python:

```python
def hi(name="yasoob"):
    return "hi " + name

print(hi())
# output: 'hi yasoob'

# We can even assign a function to a variable like
greet = hi
# We are not using parentheses here because we are not calling the function hi
# instead we are just putting it into the greet variable. Let's try to run this

print(greet())
# output: 'hi yasoob'

# Let's see what happens if we delete the old hi function!
del hi
print(hi())
#outputs: NameError

print(greet())
#outputs: 'hi yasoob'
```

In Python we can define functions inside other functions:

```python
def hi(name="yasoob"):
    print("now you are inside the hi() function")

    def greet():
        return "now you are in the greet() function"

    def welcome():
        return "now you are in the welcome() function"

    print(greet())
    print(welcome())
    print("now you are back in the hi() function")

hi()
#output:now you are inside the hi() function
#       now you are in the greet() function
#       now you are in the welcome() function
#       now you are back in the hi() function

# This shows that whenever you call hi(), greet() and welcome()
# are also called. However the greet() and welcome() functions
# are not available outside the hi() function e.g:

greet()
#outputs: NameError: name 'greet' is not defined
```

So now we know that we can define functions in other functions. In other words: we can make **nested functions**. Now you need to learn one more thing, that functions can return functions too.

Java does not allow traditional named nested functions (a `public void inner()` method declared directly inside another method). Because Java is a strictly class-based, object-oriented language, every method must belong to a class, an interface, or an enum. Python, on the other hand, treats functions as **first-class objects**, meaning a `def` statement is just an executable instruction that creates a function object in the local scope and binds it to a name.

---

It is not necessary to execute a function within another function, we can return it as an output as well:

```python
def hi(name="yasoob"):
    def greet():
        return "now you are in the greet() function"

    def welcome():
        return "now you are in the welcome() function"

    if name == "yasoob":
        return greet
    else:
        return welcome

a = hi()
print(a)
#outputs: <function greet at 0x7f2143c01500>

#This clearly shows that `a` now points to the greet() function in hi()
#Now try this
print(a())
#outputs: now you are in the greet() function
```

Just take a look at the code again. In the `if/else` clause we are returning `greet` and `welcome`, not `greet()` and `welcome()`. Why is that? It’s because when you put a pair of parentheses after it, the function gets executed; whereas if you don’t put parenthesis after it, then it can be passed around and can be assigned to other variables without executing it. Did you get it? Let me explain it in a little bit more detail. When we write `a = hi()`, `hi()` gets executed and because the name is yasoob by default, the function `greet` is returned. If we change the statement to `a = hi(name = "ali")` then the `welcome` function will be returned. We can also do print `hi()()` which outputs `now you are in the greet() function`.

---

Giving a function as an argument to another function:

```python
def hi():
    return "hi yasoob!"

def doSomethingBeforeHi(func):
    print("I am doing some boring work before executing hi()")
    print(func())

doSomethingBeforeHi(hi)
#outputs:I am doing some boring work before executing hi()
#        hi yasoob!
```

Now you have all the required knowledge to learn what decorators really are. Decorators let you execute code before and after a function.

### Writing your first decorator

In the last example we actually made a decorator! Let’s modify the previous decorator and make a little bit more usable program:

```python
def a_new_decorator(a_func):
    
    def wrapTheFunction():
        print("I am doing some boring work before executing a_func()")
        a_func()
        print("I am doing some boring work after executing a_func()")

    # The outside function returns the nested function inside of it
    return wrapTheFunction

def a_function_requiring_decoration():
    print("I am the function which needs some decoration to remove my foul smell")

a_function_requiring_decoration()
#outputs: "I am the function which needs some decoration to remove my foul smell"

a_function_requiring_decoration = a_new_decorator(a_function_requiring_decoration)
#now a_function_requiring_decoration is wrapped by wrapTheFunction()

a_function_requiring_decoration()
#outputs:I am doing some boring work before executing a_func()
#        I am the function which needs some decoration to remove my foul smell
#        I am doing some boring work after executing a_func()
```

Did you get it? We just applied the previously learned principles. This is exactly what the decorators do in Python! They wrap a function and modify its behaviour in one way or another. Now you might be wondering why we did not use the `@` anywhere in our code? That is just a short way of making up a decorated function. Here is how we could have run the previous code sample using `@`.

```python
@a_new_decorator
def a_function_requiring_decoration():
    """Hey you! Decorate me!"""
    print("I am the function which needs some decoration to "
          "remove my foul smell")

a_function_requiring_decoration()
#outputs: I am doing some boring work before executing a_func()
#         I am the function which needs some decoration to remove my foul smell
#         I am doing some boring work after executing a_func()

#the @a_new_decorator is just a short way of saying:
a_function_requiring_decoration = a_new_decorator(a_function_requiring_decoration)
```

I hope you now have a basic understanding of how decorators work in Python. Now there is one problem with our code. If we run:

```python
print(a_function_requiring_decoration.__name__)
# Output: wrapTheFunction
```

That’s not what we expected! Its name is “a_function_requiring_decoration”. Well, our function was replaced by wrapTheFunction. It overrode the name and docstring of our function. Luckily, Python provides us a simple function to solve this problem and that is `functools.wraps`. Let’s modify our previous example to use `functools.wraps`:

```python
from functools import wraps

def a_new_decorator(a_func):
    @wraps(a_func)
    def wrapTheFunction():
        print("I am doing some boring work before executing a_func()")
        a_func()
        print("I am doing some boring work after executing a_func()")
    return wrapTheFunction

@a_new_decorator
def a_function_requiring_decoration():
    """Hey yo! Decorate me!"""
    print("I am the function which needs some decoration to "
          "remove my foul smell")

print(a_function_requiring_decoration.__name__)
# Output: a_function_requiring_decoration
```

Now that is much better. Let’s move on and learn some use-cases of decorators.

**Blueprint:**

```python
from functools import wraps
def decorator_name(f):
    @wraps(f)
    def decorated(*args, **kwargs):
        if not can_run:
            return "Function will not run"
        return f(*args, **kwargs)
    return decorated

@decorator_name
def func():
    return("Function is running")

can_run = True
print(func())
# Output: Function is running

can_run = False
print(func())
# Output: Function will not run
```

Note: `@wraps` takes a function to be decorated and adds the functionality of copying over the function name, docstring, arguments list, etc. This allows us to access the pre-decorated function’s properties in the decorator.

### Use-cases

Authorization

Decorators can help to check whether someone is authorized to use an endpoint in a web application. They are extensively used in Flask web framework and Django. Here is an example to employ decorator based authentication:

```python
from functools import wraps

def requires_auth(f):
    @wraps(f)
    def decorated(*args, **kwargs):
        auth = request.authorization
        if not auth or not check_auth(auth.username, auth.password):
            authenticate()
        return f(*args, **kwargs)
    return decorated
```

---

Logging is another area where the decorators shine. Here is an example:

```python
from functools import wraps

def logit(func):
    @wraps(func)
    def with_logging(*args, **kwargs):
        print(func.__name__ + " was called")
        return func(*args, **kwargs)
    return with_logging

@logit
def addition_func(x):
   """Do some math."""
   return x + x


result = addition_func(4)
# Output: addition_func was called
```

### Decorators with Arguments

Come to think of it, isn’t `@wraps` also a decorator? But, it takes an argument like any normal function can do. So, why can’t we do that too?

This is because when you use the `@my_decorator` syntax, you are applying a wrapper function with a single function as a parameter. Remember, everything in Python is an object, and this includes functions! With that in mind, we can write a function that returns a wrapper function.

---

Nesting a Decorator Within a Function

Let’s go back to our logging example, and create a wrapper which lets us specify a logfile to output to.

```python
from functools import wraps

def logit(logfile='out.log'):
    def logging_decorator(func):
        @wraps(func)
        def wrapped_function(*args, **kwargs):
            log_string = func.__name__ + " was called"
            print(log_string)
            # Open the logfile and append
            with open(logfile, 'a') as opened_file:
                # Now we log to the specified logfile
                opened_file.write(log_string + '\n')
            return func(*args, **kwargs)
        return wrapped_function
    return logging_decorator

@logit()
def myfunc1():
    pass

myfunc1()
# Output: myfunc1 was called
# A file called out.log now exists, with the above string

@logit(logfile='func2.log')
def myfunc2():
    pass

myfunc2()
# Output: myfunc2 was called
# A file called func2.log now exists, with the above string
```

---

Decorator Classes

Now we have our logit decorator in production, but when some parts of our application are considered critical, failure might be something that needs more immediate attention. Let’s say sometimes you want to just log to a file. Other times you want an email sent, so the problem is brought to your attention, and still keep a log for your own records. This is a case for using inheritence, but so far we’ve only seen functions being used to build decorators.

Luckily, classes can also be used to build decorators. So, let’s rebuild logit as a class instead of a function.

```python
class logit(object):

    _logfile = 'out.log'

    def __init__(self, func):
        self.func = func

    def __call__(self, *args):
        log_string = self.func.__name__ + " was called"
        print(log_string)
        # Open the logfile and append
        with open(self._logfile, 'a') as opened_file:
            # Now we log to the specified logfile
            opened_file.write(log_string + '\n')
        # Now, send a notification
        self.notify()

        # return base func
        return self.func(*args)



    def notify(self):
        # logit only logs, no more
        pass
```

This implementation has an additional advantage of being much cleaner than the nested function approach, and wrapping a function still will use the same syntax as before:

```python
logit._logfile = 'out2.log' # if change log file
@logit
def myfunc1():
    pass

myfunc1()
# Output: myfunc1 was called
```

Now, let’s subclass logit to add email functionality (though this topic will not be covered here).

```python
class email_logit(logit):
    '''
    A logit implementation for sending emails to admins
    when the function is called.
    '''
    def __init__(self, email='admin@myproject.com', *args, **kwargs):
        self.email = email
        super(email_logit, self).__init__(*args, **kwargs)

    def notify(self):
        # Send an email to self.email
        # Will not be implemented here
        pass
```

From here, `@email_logit` works just like `@logit` but sends an email to the admin in addition to logging.

## Processing & Formatting Strings

Python use f-string: `f"string {variable}"`

f-string supports `list`, `tuple`

Curly braces are the characters for string interpolation in f-strings. Therefore, to escape curly braces inside f-string, you use an extra curly brace: `{{` means `{`, and `}}` means `}`.

### Format Specifier

f-strings allow us to set a `format specifier` (beginning with a colon) to apply additional formatting configurations to the expression in the curly braces.  
As an optional component, the format specifier defines how the interpolated string of the expression should be formatted.

---

**Text alignment** in f-strings involves three characters: `<`, `>`, and `^`, which align the text left, right, and center, respectively.

To specify text alignment as the format specifier, we use the syntax `f”{expr:x<n}”`, in which `expr` means the interpolated expression, `x` means the padding character (when omitted, it defaults to spaces) for alignment, `<` means left alignment, and `n` is an integer that the string expands in width.

### Convert strings to retrieve the represented data

Python không cho phép compare string vs number. Input từ user là string không phải number. Phải cast về number trước khi xử lý tiếp tục.

Strings that represent floats won’t pass the isnumeric check.

`assert "3.5".isnumeric() == False`

Strings that represent negative integers won’t pass the `isnumeric` check.

---

You can also cast string into `list`, `tuple` & `dict` using the built-in `eval` function, which takes a string as though you typed it in the console and returns the evaluated result.

### Join and Split Strings

When you have multiple string literals, you can join them if they’re separated by whitespaces, such as spaces, tabs, and newline characters.

```python
style_settings = "font-size=large, " "font=Arial, " "color=black, " 
 "align=center"

print(style_settings)
# output: font-size=large, font=Arial, color=black, align=center
```

---

python `list` do not have the `join` method. The `join` method is inside `string`

```python
style_settings = ["font-size=large", "font=Arial", "color=black",  
 "align=center"]
merged_style = ", ".join(style_settings)

print(merged_style)
# output: font-size=large, font=Arial, color=black, align=center
```

---

```python
str.split(separator, maxsplit)
str.rsplit(separator, maxsplit)
```

- `.split()`: Starts scanning the string from the left (start) and moves right.
- `.rsplit()`: Starts scanning the string from the right (end) and moves left.
- If you don't provide a `maxsplit` argument, both methods behave **exactly the same**.

## Exception Handling

The standard way to handle exceptions in Python is to use the `try...except...` block. Many other languages use `try...catch...` blocks.

```python
def process_task_string1(text):
   title, urgency_str = text.split(",")
   try:
       urgency = int(urgency_str)
   except:
       print("Couldn't cast the number")
       return None
   task = Task(title, urgency)
   return task
```

we don’t want to fill the try clause with lots of code because it makes it hard to know which code can lead to an exception. The try clause should include only the code that can raise an exception.

## Class in Python

Python supports multiple inheritance (a class can inherit from two or more parent classes), and Java does not.

Python does not have the `extends` keyword.

### The `__init__()` method

The **constructor** is the `__init__` function. It is the most essential method that you almost always define in a class. The `__init__()` method is called automatically every time the class is being used to create a new object.\
Python creates the instance object by calling `__new__` and sends it to `__init__` as the `self` argument. The instance construction is a two-step process that calls `__new__` and `__init__`.

```python
class Task:
   def __init__(this):
       print("An instance is created with this instead of self.")

task = Task()
# output: An instance is created with this instead of self.

# example 2
class Task:
   def __init__(self, title, desc, urgency):
       self.title = title
       self.desc = desc
       self.urgency = urgency
       
task = Task("Laundry", "Wash clothes", 3)
```

---

We should specify all the instance attributes in `__init__`, even though some attributes are to be updated through a specific method call. In these cases, these attributes should have a reasonable initial value. The next listing shows the desired pattern.

```python
class Task:
   def __init__(self, title, desc, urgency):
       self.title = title
       self.desc = desc
       self.urgency = urgency
       self.status = "created"
       self.tags = []

   def complete(self):
       self.status = "completed"

   def add_tag(self, tag):
       self.tags.append(tag)
```

### Defining class attributes outside the `__init__` method

The initialization method should provide initialization for an instance object by defining its attributes on a per-instance basis. Notably, there can be shared attributes for all instance objects. In this case, you should not include them as instance attributes and should consider class attributes instead.

- `Class attributes` are those attributes that belong to the class (as an object), and all the instance objects of the class share the attributes through the class (save memory).
- `instance attribute`

Python does NOT have a `static` keyword like Java or C++.  
In Python, "static" behavior is the default for any variable defined directly inside the class body but outside of any methods. These are called Class Attributes.

```python
class Task:
   # "static" attribute
   user = "the logged in user"
 
   def __init__(self, title, desc, urgency):
       pass
```

### Define Instance, static, and class methods

An `instance method` is intended to be called on an instance object of the class. Thus, when you want to change the data of an individual instance object or run operations that rely on an individual instance object’s data, such as attributes or other instance methods, you need to define instance methods.

The hallmark of an instance method is that you set `self` as its **first parameter**. `self` refers to the instance object in the `__init__` method, which is true for all instance methods.

Under the hood, an instance method is invoked by the class calling the method with the instance as an argument.

```python
class Task:
   def __init__(self, title, desc, urgency):
       self.title = title
       self.desc = desc
       self.urgency = urgency
       self._status = "created"
       
   # instance method
   def complete(self):
       print(f"Memory Address (self): {id(self)}")
       self.status = "completed"


task = Task("Laundry", "Wash clothes", 3)
task.complete()
# output: Memory Address (self): 140508514865536

task_id = f"Memory Address (task): {id(task)}"
print(task_id)
# output: Memory Address (task): 140508514865536
```

---

Unlike an instance method, which uses self as its first parameter, a `static method` doesn’t use self, as it’s intended to be independent of any instance object, and there is no need to refer to a specific instance. To define a static method, we use the `staticmethod` decorator for the function within the body of the class.

```python
from datetime import datetime

class Task:
   @staticmethod
   def get_timestamp():
       now = datetime.now()
       timestamp = now.strftime("%b %d %Y, %H:%M")
       return timestamp

refresh_time = f"Data Refreshed: {Task.get_timestamp()}"

print(refresh_time)
# output: Data Refreshed: Mar 04 2022, 15:43
```

`get_timestamp` is a static method defined with the `@staticmethod` decorator. In this static method, we create a formatted timestamp string, which we can use whenever we need to show users the exact time. To call this method, we use the following pattern: `CustomClass.static_method(arg0, arg1, arg2)`.

---

static methods are utility methods without the need to access individual instance objects. It’s possible that some methods may need to access the attributes of the class. In this case, you need to define a `class method`.

The first hallmark of a class method is that you use `cls` as its first parameter. Like `self` in an instance method, cls is not a keyword, and you can give this argument other applicable names, but it’s a convention to name it cls, and every Python programmer should respect this convention.

The implementation of static methods requires the `staticmethod` decorator. A class method also uses the `classmethod` decorator—the second hallmark of a class method. The method is called a class method because it needs to access the attributes or methods of the class.

```python
class Task:
    def __init__(self, title, desc, urgency):
       self.title = title
       self.desc = desc
       self.urgency = urgency
       self._status = "created"

   @classmethod
   def task_from_dict(cls, task_dict):
       title = task_dict["title"]
       desc = task_dict["desc"]
       urgency = task_dict["urgency"]
       task_obj = cls(title, desc, urgency)
       return task_obj
       
task = Task.task_from_dict(task_dict)

print(task.__dict__)
# output: {'title': 'Laundry', 'desc': 'Wash clothes',
 'urgency': 3, 'status': 'created', 'tags': []}
```

we define a class method called `task_from_dict` with `@classmethod`. In the body of this method, because cls stands for the class that we’re working with (`Task`), we can use the class’s constructor directly—`cls(title, desc, urgency)`—to create an instance object. With this class method, we can conveniently create a Task instance object from a dict object

From a general perspective, a class method is used mostly as a `factory method`, meaning that this kind of method is used to create an instance object from a particular form of data.

### Apply Access Control to a class

The implication of **encapsulation** in OOP is that you apply finer access control to the class. You expose only attributes and methods that users need to access and nothing more.

```python
class Task:
   def __init__(self, title, desc, urgency):
       self.title = title
       self.desc = desc
       self.urgency = urgency
       self._status = "created"
       self.note = ""

   def complete(self, note = ""):
       self.status = "completed"
       self.note = self.format_note(note)
     
   def format_note(self, note):
       formatted_note = note.title()
       return formatted_note
```

User should not be able to call `format_note()` directly. The method is intended to be used internally only.

No, Python does not have a `protected` keyword, nor does it have `private` or `public` keywords. Python has no formal mechanism that restricts access to any attribute or method. In other words, everything in a class is public.

- The convention in creating an access-control mechanism is to use underscores as the prefix for the attribute or method:
  - A one-underscore prefix means `protected`: `def _protected_method()`
  - And a double-underscore prefix means `private`:
- The same mechanism applies to creating protected and private attributes.

However, `__init__` is obviously not a private method. Dunder methods such as `__init__` are not private.

---

How to access a private method if you need to. You may want to manipulate some code within a package developed by others, for example. As shown in the following code snippet, you can access the private method by calling `_Task__format_note("a note")`:

```python
task._Task__format_note("a note")
# output: 'A Note'
```

This technique is called `name mangling`, which converts a private method to a differently named method, allowing a private method to be called outside the class. Specifically, the name mangling follows the rule `__private_method` -> `_ClassName__private_method`. Thus, `__format_note` becomes `_Task__format_note`, and we can call this private method outside the `Task` class.

using the double underscores as the prefix triggers name mangling.

Python does name mangling automatically when you prefix an attribute name with two underscores (`__`). When an attribute begins with `__`, Python changes the name of the attribute by adding an underscore and the class name to the beginning of the attribute name. For example, `.__name` in a Robot class becomes `._Robot__name`.

Python does not apply name magling to dunder methods like `__init__()`

### Creating read-only Attributes with the property decorator

```python
class Task:
   def __init__(self, title, desc, urgency):
       self.title = title
       self.desc = desc
       self.urgency = urgency
       self._status = "created"

   @property
   def status(self):
       return self._status
       
   def complete(self):
       self._status = "completed"

task = Task("Laundry", "Wash clothes", 3)

print(task.status)
# output: created
```

- The instance has a protected attribute `_status`.
- We define an instance method `status`, which is decorated by the property decorator.
- In the complete method, we update the `_status` attribute.

For encapsulation purposes, we don’t allow users to set the status attribute freely. To update a task’s status to completed, for example, they should call the complete method

The `@property` decorator makes a method accessible as though it’s an attribute. For simplicity, you can refer to a method with the property decorator as a property, and you don’t need to use parentheses `()` call operator to access a property.

### customize string representation for a class

k

### The self parameter

`self` is just a standard parameter name in Python, not a reserved language keyword.  
Python has 35 reserved keywords (like `def`, class, if, return, import, True). self is not on that list.

The `self` parameter is a reference to the current instance of the class.

The self parameter must be the first parameter of any method in the class. It does not have to be named self, you can call it whatever you like, but it has to be the first parameter of any method in the class.

## Inheritance

In Python, a `subclass` (also called a child or derived class) is a class that inherits attributes and methods from another class, known as its superclass or parent class.

```python
class Employee:
   def __init__(self, name, employee_id):
       self.name = name
       self.employee_id = employee_id

   def login(self):
       print(f"An employee {self.name} just logged in.")

   def logout(self):
       print(f"An employee {self.name} just logged out.")


class Supervisor(Employee):
   pass
```

When you define a `subclass` (also called a child or derived class), you specify the superclass in parentheses following the class’s name. Here, the superclass is `Employee`, so we place it after `Supervisor`.

In Python, the parent class in inheritance literally is an argument passed to a function call.

---

Python does not have the `@Override` annotation.

```python
class Supervisor(Employee):
   def login(self):
       print(f"A supervisor {self.name} just logged in.")
```

Python supports multiple inheritance—a class inherits from multiple classes

---

```python
class Employee:
   def __init__(self, name, employee_id):
       self.name = name
       self.employee_id = employee_id

   # protected
   def _request_vacation(self):
       print("Send a vacation request to the employee's supervisor.")

   # private
   def __transfer_group(self):
       print("Transfer the employee to a different group.")

class Supervisor(Employee):
   def do_something(self):
       self._request_vacation()
       self.__transfer_group()

supervisor = Supervisor("John", "1001")
supervisor.do_something()
# output the following lines:
Send a vacation request to the employee's supervisor.
# ERROR: AttributeError: 'Supervisor' object has no attribute 
 '_Supervisor__transfer_group'
```

subclasses inherit protected methods; subclass do not inherit private methods

## Interface

In Python, the concept of an “interface” doesn’t exist as a separate syntactic entity (there’s no reserved keyword like `interface` in Java or C#), but it can be achieved — and is recommended — using Abstract Base Classes (ABCs) or Protocols (PEP 544).

### Abstract Base Classes

Example of an interface in Python using `abc`:

```python
from abc import ABC, abstractmethod

class Shape(ABC):
    @abstractmethod
    def area(self) -> float:
        pass

class Circle(Shape):
    def __init__(self, radius: float):
        self.radius = radius
    def area(self) -> float:
        return 3.1416 * (self.radius ** 2)

class Rectangle(Shape):
    def __init__(self, width: float, height: float):
        self.width = width
        self.height = height
    def area(self) -> float:
        return self.width * self.height

class Triangle(Shape):
    def __init__(self, base: float, height: float):
        self.base = base
        self.height = height
    def area(self) -> float:
        return (self.base * self.height) / 2

def total_area(shapes: list[Shape]) -> float:
    return sum(shape.area() for shape in shapes)

shapes = [Circle(3), Rectangle(4, 5)]
print(total_area(shapes))

shapes.append(Triangle(6, 4))
print(total_area(shapes))
```

How this interface works

- `Shape` is an interface defined as an abstract class (`ABC`) that forces all subclasses to implement the `area()` method.
- By declaring `area()` as an `@abstractmethod`, any subclass that doesn’t implement it cannot be instantiated.
- Thanks to this interface, the `total_area` function doesn’t need to know the specific type of shape it receives; it simply calls `area()` on each object — this is polymorphism.
- You can add new shapes (e.g., `Triangle`) without changing either the interface or `total_area`, keeping the code open for extension but closed for modification.

### Protocol

Example using Protocol:

```python
from typing import Protocol

class Shape(Protocol):
    def area(self) -> float:
        ...
class Circle:
    def __init__(self, radius: float) -> None:
        self.radius = radius
    def area(self) -> float:
        return 3.1416 * (self.radius ** 2)
class Rectangle:
    def __init__(self, width: float, height: float) -> None:
        self.width = width
        self.height = height
    def area(self) -> float:
        return self.width * self.height
class Triangle:
    def __init__(self, base: float, height: float) -> None:
        self.base = base
        self.height = height
    def area(self) -> float:
        return (self.base * self.height) / 2
        
def total_area(shapes: list[Shape]) -> float:
    return sum(shape.area() for shape in shapes)

shapes = [Circle(3), Rectangle(4, 5)]
print(total_area(shapes))

shapes.append(Triangle(6, 4))
print(total_area(shapes))
```

How the interface works with Protocol

`Shape` is a `Protocol`, defining a structural interface (duck typing): any class implementing an `area()` method with the same signature automatically satisfies the protocol without explicit inheritance.

Sharing the same signature means three things:

1. Method name (`area`)
2. Parameters (only `self`, no extra arguments)
3. Return type (`float` or a compatible numeric value)

If only the name matches but parameters or return type differ, the Protocol contract isn’t fulfilled.

There are no abstract methods or inheritance requirements; simply having the same method signature makes the type compatible.

The `total_area` function accepts any object satisfying the `Shape` protocol, leveraging flexible polymorphism.

Adding new shapes (e.g., a pentagon) only requires implementing `area()` without modifying the protocol or the total-area function, satisfying the SOLID Open/Closed Principle (OCP).

### ABC vs. Protocols

There are key differences between using Abstract Base Classes (ABCs) and Protocols, even though both methods allow you to define contracts that ensure classes implement an `area()` method.

Protocols are based on duck typing, relying on structural typing. This means that any class implementing an `area()` method with the correct signature (the method’s name must be exactly the same, the parameters it receives must be identical to those defined in the protocol, and the return type of the method must match what is expected by the protocol), automatically satisfies the protocol without needing to inherit from it. They are considered more modern and elegant. They integrate naturally with type-checking tools such as mypy, allowing for more flexible and less intrusive type verification in application design.

With Protocols, you avoid repeating code related to inheritance and the mandatory implementation of abstract methods. By simply relying on the method signature, the “boilerplate” is reduced and the design of the classes is simplified. This can be a significant advantage in projects where keeping the code clean and avoiding redundancy is a priority.

It is advisable to use Protocols in projects that benefit from structural typing and the flexibility of not requiring explicit inheritance. This option is especially recommended if you work with mypy, as it allows for a smoother and less rigid integration, making the code easier to extend and maintain.

ABCs require inheriting from an abstract class (`ABC`) and explicitly declaring methods as abstract. This forces subclasses to implement the defined methods, which is useful when a strict structure is desired.

ABCs are more traditional and can be more verbose, as they require explicit inheritance and the use of decorators to mark abstract methods. The use of ABCs is appropriate when you need to establish a clear, enforced contract through inheritance, especially in scenarios where the class hierarchy is well-defined and the structure must be strict.

## Dunder Methods

`dunder` (double underscore) methods refers to special methods or attributes that start and end with two underscores, like `__init__` or `__str__`. These are also called `Magic Methods` because they aren't usually called by you directly. Instead, they are "magically" called by the Python interpreter behind the scenes when you perform certain actions.

Magic methods are special methods whose names start and end with double underscores, like `__init__()` and `__str__()`. Because of the double underscores, they are also called dunder methods (short for "double underscore").

You do not call magic methods directly. Python calls them for you, automatically, in certain situations - like when an object is created, printed, or compared to another object.

`__init__()` runs automatically when an object is created, and `__str__()` runs automatically when the object is printed.

## The `with` statement

Python’s `with` statement allows you to manage external resources safely by using objects that support the context manager protocol. These objects automatically handle the setup and cleanup phases of common operations.

Use plain `with` whenever the setup and cleanup steps are **synchronous**—meaning they execute immediately in memory or through standard OS calls without needing `await` to pause for network packets or asynchronous I/O.

## Context Managers

Context managers allow you to allocate and release resources precisely when you want to. The most widely used example of context managers is the `with` statement. Suppose you have two related operations which you’d like to execute as a pair, with a block of code in between. Context managers allow you to do specifically that. For example:

```python
with open('some_file', 'w') as opened_file:
    opened_file.write('Hola!')

# Equivalent to
file = open('some_file', 'w')
try:
    file.write('Hola!')
finally:
    file.close()
```

A common use case of context managers is locking and unlocking resources and closing opened files (as I have already shown you).

### Implementing a Context Manager as a Class

You can create classes and objects that support the `with` statement, too. A class or function that supports the `with` statement is known as a `context manager`. For a class to qualify as a context manager, it needs to implement these two methods: `__enter__()`, `__exit__()`.

After implementing these methods, you can use the `with` statement on the objects of the class.

- When you call the `with` statement, the `__enter__()` method is invoked.
- When you exit the scope of the `with` block, the `__exit__()` function is called.

Let’s make our own file-opening Context Manager and learn the basics.

```python
class File(object):
    def __init__(self, file_name, method):
        self.file_obj = open(file_name, method)
        
    def __enter__(self):
        return self.file_obj
        
    def __exit__(self, type, value, traceback):
        self.file_obj.close()
```

Just by defining `__enter__` and `__exit__` methods we can use our new class in a with statement. Let’s try:

```python
with File('demo.txt', 'w') as opened_file: # opened_file is whatever __enter__() returned
    opened_file.write('Hola!')
```

Our `__exit__` method accepts three arguments. They are required by every `__exit__` method which is a part of a Context Manager class. Let’s talk about what happens under-the-hood.

1. The `with` statement stores the `__exit__` method of the `File` class.
2. It calls the `__enter__` method of the `File` class.
3. The `__enter__` method opens the file and returns it.
4. The opened file handle is passed to `opened_file`.
5. We write to the file using `.write()`.
6. The `with` statement calls the stored `__exit__` method.
7. The `__exit__` method closes the file.

### Create Context Manager Methods

k

### Handling Exceptions

We did not talk about the `type`, `value` and `traceback` arguments of the `__exit__` method. Between the 4th and 6th step, if an exception occurs, Python passes the type, value and traceback of the exception to the `__exit__` method. It allows the `__exit__` method to decide how to close the file and if any further steps are required. In our case we are not paying any attention to them.

What if our file object raises an exception? We might be trying to access a method on the file object which it does not supports. For instance:

```python
with File('demo.txt', 'w') as opened_file:
    opened_file.undefined_function('Hola!')
```

Let’s list the steps which are taken by the `with` statement when an error is encountered:

1. It passes the type, value and traceback of the error to the `__exit__` method.
2. It allows the `__exit__` method to handle the exception.
3. If `__exit__` returns `True` then the exception was gracefully handled.
4. If anything other than `True` is returned by the `__exit__` method then the exception is raised by the `with` statement.

In our case the `__exit__` method returns `None` (when no return statement is encountered then the method returns `None`). Therefore, the `with` statement raises the exception:

```txt
Traceback (most recent call last):
  File "<stdin>", line 2, in <module>
AttributeError: 'file' object has no attribute 'undefined_function'
```

Let’s try handling the exception in the `__exit__` method:

```python
class File(object):
    def __init__(self, file_name, method):
        self.file_obj = open(file_name, method)
    def __enter__(self):
        return self.file_obj
    def __exit__(self, type, value, traceback):
        print("Exception has been handled")
        self.file_obj.close()
        return True

with File('demo.txt', 'w') as opened_file:
    opened_file.undefined_function()

# Output: Exception has been handled
```

Our `__exit__` method returned `True`, therefore no exception was raised by the `with` statement.

This is not the only way to implement Context Managers. There is another way and we will be looking at it in the next section.

### Implementing a Context Manager as a Generator

We can also implement Context Managers using decorators and generators. Python has a contextlib module for this very purpose. Instead of a class, we can implement a Context Manager using a generator function. Let’s see a basic, useless example:

```python
from contextlib import contextmanager

@contextmanager
def open_file(name):
    f = open(name, 'w')
    try:
        yield f
    finally:
        f.close()
```

Okay! This way of implementing Context Managers appear to be more intuitive and easy. However, this method requires some knowledge about generators, yield and decorators. In this example we have not caught any exceptions which might occur. It works in mostly the same way as the previous method.

Let’s dissect this method a little.

1. Python encounters the `yield` keyword. Due to this it creates a generator instead of a normal function.
2. Due to the decoration, contextmanager is called with the function name (`open_file`) as its argument.
3. The `contextmanager` decorator returns the generator wrapped by the `GeneratorContextManager` object.
4. The `GeneratorContextManager` is assigned to the `open_file` function. Therefore, when we later call the `open_file` function, we are actually calling the `GeneratorContextManager` object.

So now that we know all this, we can use the newly generated Context Manager like this:

```python
with open_file('some_file') as f:
    f.write('hola!')
```

## Terminologies

**Unravelled syntax** (often called **desugared code**) means rewriting a compact, high-level Python shortcut (like a `with` statement) into the explicit, step-by-step `try...except...finally` Python code that performs the exact same steps under the hood.

