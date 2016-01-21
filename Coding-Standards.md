When contributing code to Arastta, you must follow its coding standards. Here is the golden rule: **Imitate the existing Arastta code.**

Arastta tries to adhere the coding standards defined in the [PSR-1](http://www.php-fig.org/psr/psr-1) and [PSR-2](http://www.php-fig.org/psr/psr-2) documents. Except the following ones due to not brake OC extensions compatibility:
* PSR-1: [Namespace and Class Names](http://www.php-fig.org/psr/psr-1/#3-namespace-and-class-names)
* PSR-1: [Side Effects](http://www.php-fig.org/psr/psr-1/#2-3-side-effects)
* PSR-2: [Lines](http://www.php-fig.org/psr/psr-2/#2-3-lines)

Also, here is the file for PhpStorm:
[Arastta.xml](https://gist.github.com/burakcakirel/74258ba293b7e7ea594e)
Copy the file to:
* Mac ```~/Library/Preferences/WebIdeXX/config/codestyles/Arastta.xml```
* Windows ```<User home>\.WebIdeXX\config\codestyles\Arastta.xml```
* Linux ```~/.WebIdeXX/config/codestyles/Arastta.xml```

***
Additionally, here is the other coding standards for Arastta:

* [Indentation](#indentation)
* [File naming](#file-naming)
* [Helper naming](#helper-naming)
* [PHP variable naming](#php-variable-naming)
* [User defined constants](#user-constants)
* [PHP constants](#php-constants)
* [HTML / CSS rules](#html-css)

***
<a name="indentation"/>
### Indentation
All files(PHP, TPL, JS, CSS, JSON, SQL) must be indented using the 4 space tabs. TAB character are not supported.

***
<a name="file-naming"/>
### File naming
All files should be in lower case and words separated by an underscore.

***
<a name="helper-naming"/>
### PHP Function (helpers) naming
Helper function names should be lower case and an underscore used to separate words.

***
<a name="php-variable-naming"/>
### PHP variable naming
PHP variables should be lower case and an underscore used to separate words (snake_case).

###### Correct:
```
$var = 123;
$new_var = 12345;
```
###### Incorrect: 
```
$Var = 123;
$newVar = 12345;
```

***
<a name="user-constants"/>
### User defined constants
User defined constants are set as upper case.

###### Correct:
```
define('MY_VAR', 'My constant string value');
```
###### Incorrect:
```
define('my_var', 'My constant string value');
```
***
<a name="php-constants"/>
### PHP constants
These types of constant (true,false,null) are set as lower case

###### Correct:
```
$my_var = true;
```
###### Incorrect:
```
$my_var = TRUE;
```
***
<a name="html-css"/>
### HTML / CSS rules
Class names and id's should be hyphenated and not use an underscore

###### Correct:
```
class="my-class"
```
###### Incorrect:
```
class="my_class"
```
***