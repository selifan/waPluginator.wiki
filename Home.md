**waPluginator** is a tool for processing a sets of files to create a "stub" for further work -
it can be initial set of files of a new module (or plugin) in your application, or a complete page
(landing page for example) to publish in your site.

Before using **waPluginator**, you will have to define a set of templates: 

* choose a collections of files that will play a role of templates for generating output modules. 
* Modify them, by adding macros for further preprocessing, and move all of them into one zip file or subfolder.
* Place this zip file / folder in the directory containing main waPluginator.php file.
* Edit waPluginator.xml configuration file. It should contain `<template ... >` block with description of new attached "template".

BTW, you can leave intact configuration xml files waPluginator.xml and colorSchemes.xml as they can be overwritten if you pull latest version from github right in your folder.
You can create and use your own config files and activate them by `setConfigFile()`, see a description of function setConfigFile() in [function list](Function-list).

Your set can contain php, html, css, js and other "source" files that will be preprocessed and
files that will be copied as is (for example, font files and images). 

What files will be processed, depends on their extensions. Initially waPluginator treats as "processable" the following files:

* 'txt', 'php', 'inc', 'phtml', 'css', 'scss', 'less', 'htm', 'html', 'js', 'rb', 'py', 'c', 'cpp', 'xml', 'xhtml', 'json'
All other files will be just copied as is from source to destination directory.

If you need other files to be processed, add their extensions by calling `addSourceFileType($ext)`
(This is not needed for files that will be compiled by registered compilers - see [compilers](compilers) page).

waPluginator uses code preprocessor (latest version can be found in a [github repository](https://github.com/selifan/CodePreprocessor)
Current module placed in "lib" subfolder here.