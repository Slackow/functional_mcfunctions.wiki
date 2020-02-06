Welcome to the **functional_mcfunctions** wiki!
This is the equivalent of a JavaDoc for this language, to explain the nuances and things
you may have expected to be implemented differently. You may not expect half the features
that were added to be in here because they really are not all that necessary, but they were implemented.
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
`'1.1'.toNum() + 2.9;` returns `4.0`

### Length
it's technically not a function, but using `foo.length` will return the length of the string in question. It is the exact same thing for strings.

## String Interpolation and Addition

if you add two strings, it will function like in java and automatically combine them

if `foo == 3`

`'foo: ' + foo` returns `'foo: 3'`

However, the preferred method is using string interpolation, 
since it uses a StringBuilder behind the scenes, and looks much nicer.

`'foo: $foo'` returns `'foo: 3'`

You can also interpolate an expression

`'foo: ${foo + 1}'` returns `'foo: 4'`

# Lists


## List literals
### lists can be defined similarly to JS

`var list = [0, 2, 3, 4, 1];`

## List functions

Lists have many methods/functions, some based on streams, and some based on lists in Java,
mainly because the implementation is easy, it basically just exposes the method.

### length

length gives you the length of the list. `['', 'a'].length()` returns `2`

### map

### filter

### sorted

### add

### insert

### removeAt

### indexOf

### lastIndexOf

### clone

### addAll

### insertAll

### removeAll

### removeIf

### replaceAll

### anyMatch

### allMatch

### noneMatch

### clear

### contains