There are some different ways to write IF statement in PHP.

## Normal way

```php
if($category === 'coding') {
   continue; 
}
```

## But in some cases, like if you have only one statement
Then omitting curly braces is totally valid like here:

```php
foreach($categories as $list) {
   if($list === 'coding') continue //This code skips category if it is named 'coding'

echo $list . '<br>';
}
```
   