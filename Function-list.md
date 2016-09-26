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

From this moment every file with ".zzz" extension after "standard" preprocessing will be passed through this compiler and then
saved as ".yyy" output file.

## addStdCompilers

addStdCompilers() creates compiler objects for **scss** amd **less** files. Source PHP modules must be saved in one
of "include_path" folders OR you can leave them where you want but you call "include()" by yourself
and only then perform addStdCompilers():

```php
include_once("mylib/scssphp/scss.inc.php");
include_once("mylib/lessc.inc.php");
waPluginator::addStdCompilers();
```

## addSourceFileType

`addSourceFileType($ext) adds one new file extension for the files that must be "processed" as the source file (they can contain macros for
substituting with user values and #IF .. #END constructions for code preprocessor)

## autoLocalize

`autoLocalize()` tries to detect active language and if respective language file exists, loads it for interface localization.

## designerForm
`designerForm($buffered=false)` draws html code for "module designer form". It uses some class names that you can see in demo/styles.css file.
So you can tune these styles to adapt a form according your needs.
If parameter `$buffered` is not empty, html code is not echoed, but returned from function (so you can draw it where you want).

## loadConfig

`loadConfig()` loads configuration from main xml fiule (template and varset definitions) and color schemes.
Function is called internally, so usually you don't need to call it from your code.

## setBaseUri

`setBaseUri($uri)` sets a "backend" URI that will be used for AJAX communication between client designer form and server.
If you don't set it, the `$_SERVER['PHP_SELF']` will be used as backend.

## setConfigFile

`setConfigFile($cfgFile='', $schemeFile='')` overrides default names of configuration files - base config with template
definitions (first parameter) and color schemes definitions file (second one).
Default files are **waPluginator.xml* and **colorSchemes.xml**

## setLocalization

`setLocalization($lang)` changes localization strings for designer interface and log messages.
As a parameter you can pass a language id : `waPluginator::setLocalization('fr');` (respective file waPluginator.lng.fr.php
must exist in waPluginator directory)

Or you can create associative array with all strings and pass it as a parameter.

## setOutputFolder

By default all generated files are saved inside "plugins/" subdirectory in the current dir.
To change it, call `waPluginatr::setOutputFolder($path) with a new target path ("myfolder/" for example)
