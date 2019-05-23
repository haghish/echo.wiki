_v. 1.0.0_

Title
=====

__echo__ - a program that displays the given string in Stata

Syntax
------

> __echo__ _"character string"_ [, _red_ _bf_ _it_ ]

### Options

The __echo__ command also takes the following options:

| _option_  |  _Description_              |
|:----------|:----------------------------|
| __red__   | print the text in red color |
| __bf__    | bold face text              |
| __it__    | italic face text            |

Description
-----------

__echo__ is a simple Stata program that is documented using Markdown format, in order to
facilitate software documentation, particularly on social coding sites such as GitHub. 
the documentation can be extracted as _Markdown_ file for GitHub wiki or as _STHLP_ file 
using [__markdoc__](https://github.com/haghish/markdoc) software.

Example
-------

Display "Hello World" in red color

         . echo "Hello World", red
         
Author
------
         
[E. F. Haghish](https://github.com/haghish/)  
_haghish@med.uni-goesttingen.de_

License
-------

MIT License
