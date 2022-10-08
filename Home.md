Welcome to the **functional_mcfunctions** wiki!
This is the equivalent of a JavaDoc for this language, to explain the nuances and things
you may have expected to be implemented differently. You may not expect half the features
that were added to be in here because they really are not all that necessary, but they were implemented.

For information on this purpose of this language, click [here](#Commands-and-mcfunctions)

reserved keywords: These are keywords that cannot be used as variable names, or anywhere except for their intended use in syntax. These include:

`assert, break, case, class, constructor, continue, default, do, else, false, for, gen, if, in, instance, is, log, function, null, new, return, switch, this, throw, true, var, while`

not all of these keywords may be in use, but they may be reserved for possible future implementation.

If you want a good example of this language in use, You should look at the following repository:
https://github.com/Slackow/missle-wars



# Strings
Strings are Immutable, just like most languages.
## String Literals
Strings literals can be written as `'foo'` or `"foo"`

You can use either one as long as you are consistent, but it is recommended that you use single quotes.
The wrapper of the strings is not interned, but the strings themselves are still interned, so an `is` statement will fail on identical strings unless they are both referring to the same item. So basically

`'foo' is 'foo'` is false. Note that `==` will still return true here.

`var foo = 'foo'; foo is foo` is true

There are also some things you need to "escape"
there is `\r, \n, \', \", \$, \\`

note that for ' and ", you may not need to escape them depending on which one you use to open the string, and that you **must** escape dollar signs.

## String Functions
### Substrings and reversing
There are few string functions implemented right now and some of them are implemented with syntax.

You can get a substring with `foo[0:2]`.
The same syntax is used on lists, to get sublists, you can also use this to reverse the string if you use an increment.
`'string'[::-1]` returns `'gnirts'`

You can also say something like `string[0]` to get a single character of a string. Note that the return value of this is still a string.
### Replace
You can use `replace` to replace a certain character or string of characters within a string with another one. Note that this does NOT use regex.

`'foo, bar, baz, bar'.replace('bar', 'foo')` returns `'foo, foo, baz, foo'`

### toNum

Attempts to convert a string to a number, if the string is not in numerical form, it will throw an exception behind the scenes. 
`'1.1'.toNum() + 2.9;` returns `4`

### Length
Using `foo.length()` will return the length of the string in question. It is the exact same thing for lists.

## String Interpolation and Addition

if you add two strings, it will function like in java and automatically combine them

if `foo == 3`

`'foo: ' + foo` returns `'foo: 3'`

However, the preferred method is using string interpolation, 
since it uses a StringBuilder behind the scenes and looks much nicer.

`'foo: $foo'` returns `'foo: 3'`

You can also interpolate an expression

`'foo: ${foo + 1}'` returns `'foo: 4'`

# Lists


## List literals
lists can be defined similarly to JS

`var list = [0, 2, 3, 4, 1];`

## List functions

Lists have many methods/functions, some based on streams, and some based on lists in Java,
mainly because the implementation is easy, it basically just exposes the method.

### length

length gives you the length of the list. `['', 'a'].length()` returns `2`

### map

map will create a new list after running a given function on each element, 

`['a_b', 'foo_bar'].map(string -> string.replace('_', '/'))` will return `['a/b', 'foo/bar']` without affecting the original list.

### replaceAll

like map, except it affects the original list.

`['a_b', 'foo_bar'].replaceAll(string -> string.replace('_', '/'))` will change the lists elements to `['a/b','foo/bar']` and returns nothing.

### filter

iterates through the list and returns a new list with only values that satisfy the predicate.

`[2, 3, 1, 4, 3, 0, 9, 8, 5, 4, 3].filter(i -> i > 3)` will return `[4, 9, 8, 5, 4]` without affecting the original list

### removeIf

iterates through the list and removes any elements that satisfy the predicate.

`[2, 3, 1, 4, 3, 0, 9, 8, 5, 4, 3].removeIf(i -> i > 3)` will modify the original list to be `[2, 3, 1, 3, 0, 3]`

### sorted

returns a new list that is sorted with the given lambda. This lambda is not a comparator, it's any function that returns an integer, and this integer will be what is used to sort, so an Identity function would sort a list of integers like this:

`[3, 4, 1, 2].sorted(i -> i)` will return `[1, 2, 3, 4]` without affecting the original list

### sort

sorts the list with a given lambda. This lambda is not a comparator, it's any function that returns an integer, and this integer will be used to sort, so an Identity function would sort a list of integers like this:

`[3, 4, 1, 2].sort(i -> i)` will modify the original list to be `[1, 2, 3, 4]` and return nothing.


### add

adds an item to the end of the list

`[1, 2].add(3)` will modify the original list to be `[1, 2, 3]` and return nothing.

### insert

inserts an item at a specified index.

`[1, 3].insert(1, 2)` will modify the original list to be `[1, 2, 3]` and return nothing.

### removeAt

removes an item at a specified index, and shifts any items after it over by 1.

`[1, 2, 3].removeAt(1)` will modify the original list to be `[1, 3]` and return nothing.

### indexOf

gets the index of an item in a list, returns `-1` if not found. If there are duplicates it will give the first match from the left

`['foo', 'bar', 'baz', 'bar'].indexOf('bar')` will return `1`

### lastIndexOf

like indexOf, except it starts searching from right instead of the left.

`['foo', 'bar', 'baz', 'bar'].lastIndexOf('bar')` will return `3`

### clone

returns a copy of the list.

`[1, 2, 3].clone()` will return `[1, 2, 3]` without affecting the original list.

### addAll

adds everything in a given list to the original list

`[1, 2].addAll([3, 4])` will modify the original list to be `[1, 2, 3, 4]` and return nothing.

### insertAll

adds everything in a given list at a specified index in the original list.

`[1, 4].insertAll(1, [2, 3])` will modify the original list to be `[1, 2, 3, 4]` and return nothing.

### removeAll

removes any items in the original list that are also in a given list

`[1, 2, 3, 4].removeAll([2, 3])` will modify the original list to be `[1, 4]` and return nothing.

### anyMatch

iterates through the list until a match is found, returns `true` if a match is found, returns `false` if nothing found. empty list returns `false`.

`['foo', 'bar', 'baz'].anyMatch(string -> string == 'foo')` will return `true`

### allMatch

iterates through the list until an element does not match, and returns false, otherwise returns `true`. Empty list returns `true`.

`[3, 4, 5, 6].allMatch(i -> i >= 3)` will return `true`

### noneMatch

iterates through the list until an element does match, and returns false, otherwise returns `true`. Empty list returns `true`.

`[3, 4, 5, 6].noneMatch(i -> i < 3)` will return `true`

### clear

clears the list of all contents

`[1, 2, 3].clear()` will modify the original list to be `[]` and return nothing.

### contains

checks if an item is contained in the list and returns an appropriate boolean.

`[0, 1, 2].contains(1)` will return `true`

`[0, 1, 2].contains(3)` will return `false`

# Objects
## Object literals
Objects work similarly to objects in JS.

```js
var obj = {
	name: 'object',
	rating: 1
};
```
## Object syntax
you can say `obj.name` to get the name element as an expression

you can say `obj['name']` as well (using any string)

you can also say `obj?.name` if you are worried about obj being null, in which case instead of throwing an exception, it will return null. (You cannot use this when setting the value).

you can also say

`obj.name = 'something else';` to set a property.

or

`obj['name'] = 'something else';`

you can also use operators like

`obj.rating += 2;`

object automatically compare their contents with `==` so
`{a: 0} == {a: 0}` will return true.

# Numbers
numbers have a multitude of operators, and similar to strings, `is` does not work very well, as there is no interning for them. They are essentially boxed.

## as a string

when used in interpolation, or logged, or any other case where they'd be changed into a string, they get turned into base 10. If they are a whole number value, unlike java, the .0 gets cut off, otherwise it acts just like java.

`log .5 + 2.5;` will print `3`
`log .5 + 2.6;` will print `3.1`

## operators

There are several operators that are specific to number and will only work for them.

### plus

the plus operator will add 2 numbers together and give the result, this is the only operator here that works on other things as well, in this case, strings.

`1 + 2` returns `3`

### minus

the minus operator will subtract 2 numbers from each other.

`3 - 2` returns `1`

### multiplication

the multiplication operator will multiply 2 numbers

`3 * 2` returns `6`

### division

the division operator will divide 2 numbers

`3 / 2` returns `1.5`

### modulus 

the modulus operator returns the remainder of 2 numbers

`5 % 3` returns `2`

### power

the power operator returns a power of 2 numbers, it can also perform a root.

`2 ^ 4` returns `16`

`4 ^ 0.5` returns `2`

## Comparisons

Numbers can be compared with a multitude of operators that are not available to other datatypes

### Greater than

returns true if the first number is greater than the second.

`3 > 2` returns `true`

`2 > 3` returns `false`

### Less than

returns true if the first number is less than the second

`2 < 3` returns `true`

`3 < 2` returns `false`

### Greater than or equal to

returns true if the first number is greater than or equal to the second

`3 >= 3` returns `true`

`3 >= 2` returns `true`

`2 >= 3` returns `false`

### Less than or equal to

returns true if the first number is less than or equal to the second

`3 <= 3` returns `true`

`2 <= 3` returns `true`

`3 <= 2` returns `false`

# Booleans 
## Boolean operators
### And
"and" will return true if both booleans are true, and false if just one is false.

it also lazily evaluates, so if the first condition is found false, it will not bother checking the second.

`1 + 1 == 2 && null is null` will return `true`

`1 + 2 != 3 && 3 == 3` will return `false` (without checking the second)

`1 + 2 == 3 && 3 != 3` will return `false` (checking both)

### Or
"or" will return true if one of the booleans are true, and false if both are false.

it also lazily evaluates, so if the first condition is found true, it will not bother checking the second.

`1 + 1 == 2 || null != null` will return `true` (without checking the second)

`1 + 2 != 3 || 3 == 3` will return `true` (checking both)

`1 + 2 != 3 || 3 != 3` will return `false`

### Not
"not" will invert the boolean.

`![0,1].contains(0)` will return `false`

`!false` will return `true`

`!true` will return `false`

# Universal Operators


# Commands and mcfunctions
By now you must be wondering "why?" "What is the point?"
This all just seems like a bad version of js, why make it?
The answer is mcfunctions.

For those unaware "mcfunction" is a programming language that has essentially zero control flow.
mcfunction files consist simply of lists of instructions. There isn't even a "goto" instruction.
the only way to implement a series of instructions to run conditionally is by separating those instructions into another file.
basically if you want to say something like:
```java
if (player.isJumping()) {
    player.sendMessage("I'm jumping!");
    player.getStats().incrementJump();
}
```
you would have to *separate the if block to another file*
(kind of) like so:
```java
if (player.isJumping) run jump_function
```
(jump_function)
```java
player.sendMessage("I'm jumping!");
player.getStats().incrementJump();
```
so then the primary purpose of this language is to provide a syntax that lets you do control flow like
a regular language, and then transforms it into the actual understood format, example below:


This language has a special syntax that allows it to be efficient at making functions. If you want to write a command in a file, simply start the line with a `/`

`/scoreboard players set length global $length`

this is far from the only thing you can do, otherwise it wouldn't be more useful than any other templating language.

you can use syntax like the following:

Function Location: 'main:tick'
```
/execute as @e[tag=tick] at @s run $function {
    # Ticking stuff
    /say being ticked
    /kill @s
    log 'function generated';
}
```
will generate 2 files.

'main:tick'
```
execute as @e[tag=tick] at @s run function main:tick_1
```
'main:tick_1'
```
say being ticked
kill @s
```