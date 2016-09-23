# waPluginator function fist

## addCompiler
`addCompiler($ext, &$compObj, $funcName, $outext='')` adds a new "compiler" object for source files.
For example, you have a PHP library or module that parses some kind of text files, for example "zzz"
Suppose this module is zzzlParser.php and it jas a method "compile($body)" that parses text body and returns it's "compiled" version.
We'll think that "final" file should have extension "yyy".

```php
include_once("xhtmlParser.php");
waPluginator::addCompiler('zzz', new xhtmlParser, "compile", 'yyy');
```

OK, now every file with ".zzz" extension will be passed through this compiler and then 
saved as ".yyy" output file.

(TODO: other functions)