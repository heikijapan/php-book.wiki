## PHP Arrays
Arrays differ from normal variables in how they store data. A normal variable usually holds one value, while an array can hold multiple values.

For example, `'apple'`, `'banana'`, `'tomato'`, and `'pineapple'` can all be stored in one array:

```php
$fruits = ['apple', 'banana', 'tomato', 'pineapple'];
```

Each value in the array can be accessed independently by using its index:

```php
echo $fruits[0]; // apple
echo $fruits[1]; // banana
```

* Indexed arrays normally start at index `[0]`.
* Therefore, the first value is at `[0]`, the second value is at `[1]`, and so on.

### Checking Whether an Array Position Exists

Use `isset()` to check whether a value exists at a particular array position:

```php
$fruits = ['apple', 'banana', 'tomato', 'pineapple'];

if (isset($fruits[33])) {
    echo 'Yes';
} else {
    echo 'No';
}
```

This prints:

```text
No
```

The array has only four elements, at positions `[0]` through `[3]`. Therefore, position `[33]` does not exist.

You can also use `empty()`:

```php
if (empty($fruits[33])) {
    echo 'The position does not exist or contains an empty value.';
}
```

However, `empty()` does more than check whether a position exists. It also returns `true` when the position contains an empty-like value, such as:

```php
0
'0'
''
false
null
[]
```

Therefore:

* Use `isset()` when you primarily want to check whether an array position exists and its value is not `null`.
* Use `empty()` when you want to check whether the position is missing **or** contains an empty-like value.
