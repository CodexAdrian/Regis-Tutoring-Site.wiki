# Style Guide
## Files
File names should be all lowercase, words should be separated with dashes

Good:
```
index.php
styles.css
api/get-classes.php
```
Bad:
```
Index.php
newStyles.css
api/get-Classes.php
```
## Keywords
Keywords across all languages should be UPPERCASE

PHP
```PHP
$bool = FALSE; //good
$bool = false; //bad
```
MySQL
```mySQL
SELECT * FROM table WHERE id = 4; ## good

select * from table where id = 4; ## bad
```
# PHP

## Skeleton

### Pure PHP
PHP code should be formatted in the following way:

an opening tag on a new line, by itself,with an empty line following it. Code should be ended with an empty line, a comment marking End of File or EOF and a trailing empty line. There should not be a closing tag

```PHP
<?php

$int 1 = 0; //code

//EOF
 
```

### Embedded PHP


```PHP
<?php

$int = 1; //code

?>
```

## Short Echo Tags

Inside an HTML block, PHP code may be required in order to print a variable or use it in HTML tags.

```PHP
<h1><?php echo $variable; ?></h1>
```

While this is okay, wherever possible, `<?=` should be used over `<?php echo`

```PHP
<h1><?= $variable; ?></h1>
```

It is always preferential to use `<a><?= $name ?></a>` over echoing html code like so

```PHP
<?php

$name = "This is a name";

echo "<a>$name</a>";

//EOF
 
```

## Variables
Variables should all use camelCase, except in the case of constant or static variables, which should use all UPPER_CASE.

Good:
```PHP
define('MESSAGE_OF_THE_DAY', 'Hello world!');
define('RED', 'this is the color red');

$int = 1;
$numerousInts = [1, 2, 3];
```
Bad:
```PHP
define('MESSAGEOFTHEDAY', 'Hello world!');
// Static variable name does not have words separated by commas

define('MessageOfTheDay', 'Hello World!');
// Static variable name is not entirely capitalized

$INT = 3;
// Non-static variable is all capitalized

$new-int = 3;
// Naming does not follow camelCase conventions
```
# MySQL
## Naming

All names in MySQL, whether they be table names or column names, should be in camelCase, with the first letter lowercase.

### Tables

Tables should use short, plural, descriptive words.

### Columns

Columns should use short, singular, descriptive words. 
`id` should be avoided as the name of a column wherever possible. Instead, use something more descriptive like `teacher_ID`. `ID` should always be fully capitalized. Table and column names should never be the same, if a table is named `teachers,` a column should never have the same name.

### Aliasing

Aliases should be extremely short, never going beyond 3-4 characters. When aliasing more than 1 word beginning with the same letter, use numbers to differentiate between them. Table names with multiple words should be aliased as the initials of all the words. If a table is being used that has a first letter that is unique to that query, no number should be used in the alias. 
```mySQL
SELECT first_name AS fn ## first_name is fn bc its the initials of the phrase and no other table has the initials of fn.
  FROM students AS s1 ## students is s1, bc there are 2 tables that start with S.
JOIN staff AS s2 ON s2.staffID = s1.staffID ## staff is s2.
JOIN parents AS p ON p.parentID = s1.parentID; ## parents is p bc there is no other table that starts with p.
```
## Formatting

Queries should be structured to include:

All table names in the select query should be on separate lines (unless only 1 column is being read), with the `FROM` keyword on its own line.

```mySQL
SELECT 
  first_name AS fn,
  last_name AS ln,
  teacher_ID AS tID
FROM teachers as t; ## good

SELECT first_name as fn
FROM teachers as t; ## good

SELECT first_name AS fn, last_name AS ln, teacher_ID AS tID FROM teachers; ## bad

SELECT first_name AS fn, last_name AS ln, teacher_ID AS tID 
FROM teachers as t; ## bad
```

Root keywords (`SELECT`, `FROM`, `WHERE`, etc.) should all be lined up on the first column

```mySQL
SELECT *
FROM teachers AS t
WHERE t.first_name = 'Alfred'; ## good

SELECT * FROM teachers AS t
WHERE t.first_name = 'Alfred'; ## bad
```
