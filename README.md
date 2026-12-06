# Regular Expression Templates

A small library of functions to facilitate easier use of regular expressions in JS.

## Synopsis

- **isRegExpPattern** validates a regular expression string.
- **regExpString** converts a regular text string into an escaped RegExp string.
- **regExpTemplate** creates a RegExp object from a formatted string.
- **escapeRegExp** converts a regular text string into an RegExp string.

_NB: This project takes advantage of the new testing and coverage features of Node.JS 20+._

### Dependencies

The only dependency for this utility is JSMin that is used in development, not operation.

---

## Library definition in detail

### isRegExpPattern(<REGEXP_STRING>) returns a BOOLEAN

A given string can be confirmed as being a valid regular expression using this predicate function.

#### Examples

```js
// PASSES
isRegExpPattern('Hello, World!');
isRegExpPattern('^Hello,\\sWorld!?$');

// FAILURES
isRegExpPattern();
isRegExpPattern('[');
isRegExpPattern('^[Hello,\\sWorld!?$');
```

---

### regExpString(<TEMPLATE_LITERAL>) is a TAGGED_TEMPLATE that returns an escaped regular expression pattern.

The regExpString tagged template (function) enables the preparation of a regular expression pattern (string) without the complication of additional escape characaters.

#### Example

```js
regExpString`^Hello,\sWorld!?$` = '^Hello,\\sWorld!?$'
```

---

### regExpTemplate(<REGEXP_FLAGS_STRING>) returns a TAGGED_TEMPLATE

This function facilitates the creation of a JS `RegExp` object using a string pattern with formatting to aid comprehension and maintainability. This is achieved through the use of a template literal.

#### Examples

When testString = 'Hello, WorLd!'

```js
regExpTemplate()`(
	[\sow]
)`;
```

yields `/([\sl])/`, which when used to split testString gives the result of

```js
['Hell', 'o', ',', ' ', 'W', 'o', 'rld!']; // length: 7
```

With the 'ignore case' flag configured:

```js
regExpTemplate('i')`(
	[\sow]
)`;
```

the regExp returned yields the following split:

```js
['Hell', 'o', ',', ' ', '', 'W', '', 'o', 'rLd!']; // length: 9
```

In The following example, we are preparing the RegExp without flags but the pattern includes as full-length comment.

```js
testRETemplate`(
# Full-line comment
	[\sow]
)`;
```

The RegExp returned would be the same as the first example as the (comment) line starting with a hash (#) character is removed/ignored.

Comments can start from midway of a line (to the end) but this means hash characters in the pattern have to be escaped.

When testString = 'Hello,#WorLd!'

```js
testRETemplate`(
	[\#ow] # Mid-line comment
)`;
```

returns:

```js
['Hell', 'o', ',', '#', 'W', 'o', 'rLd!']; // length: 9
```

---

### escapeRegExp(<ESCAPED_STRING>) return an ESCAPED_REGEXP_STRING.

Converts an escaped string into a string comparible as a regular expression string.

#### Example

Input

```js
'^Hello,\\sWorld!?$';
```

Output

```js
'\\^Hello,\\\\sWorld!\\?\\$';
```

---
