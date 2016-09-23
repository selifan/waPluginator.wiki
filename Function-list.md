# waPluginator function fist

Here is all function list of waPluginator.

## addCompiler
`addCompiler($ext, &$compObj, $funcName, $outext='')` adds a new "compiler" object for source files.
For example, you have a PHP library or module that parses some kind of text files, for example "zzz".

Suppose this module is zzzParser.php and it has a method "compile($body)" that parses text body and returns it's "compiled" version
(or raises exception if something goes wrong !).
We'll think that "final" file should have extension "yyy".

```php
include_once("zzzParser.php");
waPluginator::addCompiler('zzz', new zzzParser, "compile", 'yyy');
```

OK, now every file with ".zzz" extension will be passed through this compiler and then 
saved as ".yyy" output file.

(TODO: other functions)
