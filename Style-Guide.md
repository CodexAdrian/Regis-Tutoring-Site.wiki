# Overall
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

# PHP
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