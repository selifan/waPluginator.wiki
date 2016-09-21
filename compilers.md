# Adding source compilers

Some files are a subject to perfom "compilation" - for examle, .scss or .less files must be
processed to make output .css file, there may be other "compilable" files.

WaPluginator supports attaching of any available text compilers written in PHP.
For scss and less it can use well known php compiler classes available on github:

* for scss - [Leafo\ScssPhp\Compiler](https://github.com/leafo/scssphp)
* for less - [Leafo less compiler](https://github.com/leafo/lessphp)

They can be activated explicitly by you or just by calling method:

`waPluginator::addStdCompilers()`

waPluginator will use `include_once("scssphp/scss.inc.php")` for scss compiler, and 
`include_once("lessc.inc.php")` for a less compiler, so you have to place them in one of directories
listed in  **include_path** in your php.ini. 
OR you can call your own "include()" operator before executing `waPluginator::addStdCompilers()`.

To attach any other compiler, you have to find a php library for that organized as a class
with a method that has one parameter for passing text body and returns compiled result as a multiline body.
In case of errors in source code it should raise exception, so waPluginator catches it and shows error message.

## Attaching source compiler
To attach a compiler, call a method :

`waPluginator::addCompiler($ext, &$compObj, $funcName, $outext='')`

Parameters are:

* **$ext** is a source file extension ('scss' for example)
* **$compobj** is an object (instance) of compiler class
* **$funcName** - name of compiling method (for example, 'compile')
* **$outext** - file extension for output file ('css' for scss, less)

After registering new compiler, all files having registered extension, will be passed to it.

In case of exception raised in compiler call, source file will be saved "as is", 
and you will see in the log an error message from compiler.
