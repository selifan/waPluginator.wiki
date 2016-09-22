# Structure of waPluginator.xml

Here is an example of main configuration file waPluginator.xml :

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!-- Configuration file for waPluginator.php -->
<config>
   <credits author="Author Name" email="myemail@mycompany.com"
     site="https://github.com/myaccountname" />
   <varsets>
     <varset id="landing">
         <var name="sitename" type="text" width="300" label="Site Name" default=""  />
         <var name="short_desc" type="text" label="Short Description" />
         <var name="text_summary" type="textarea" height="80" label="Summary text" />
         <var name="text_terms" type="textarea" height="40" label="Terms And Conditions" default=""  />
     </varset>

     <varset id="textblocks">
	     <var name="text_title_01" type="text" width="100%" label="Text Block 1 Title" default="Block 1 title" />
	     <var name="text_block_01" type="textarea" height="40" label="Block 1 text" default="Text in block 1" />
	     <var name="text_title_02" type="text" width="100%" label="Block 2 title" />
	     <var name="text_block_02" type="textarea" height="40" label="Text Block 2" />
     </varset>
   </varsets>

   <templates>

     <template basename="std" title="Simple Plugin Stub">
       <files>
         <file name="../%moduleid%.php" src="main.php" />
         <file name="backend.php" src="backend.php" makeif="create_backend"/>
         <file name="%moduleid%.js" src="std.js" makeif="create_js" />
       </files>
       <vars>
         <var name="create_backend" type="checkbox" label="Generate  backend" default="0" />
         <var name="create_js" type="checkbox" label="Generate  js module" default="0" />
       </vars>
     </template>

     <template basename="landing_dl" title="Landing:download page" colorschemes="1" src="landing-dl.zip">
       <vars>
         <usevarset>landing</usevarset>
         <usevarset>textblocks</usevarset>
         <var name="btn_enternow" type="text" width="200" label="[Enter] Button text" default="Yes, I want it!"  />
       </vars>
     </template>

   </templates>

</config>
```
As you can see, there is a few separated sections:
* `credits` contains information about author. This section is optional.
* `varsets` : this is a section where you define "blocks" of variables that can be attached to any of template parameters set.
  See in example: we have to varsets: "landing" and "textblocks", and both of them included in template type called "landing_dl",
  in special tag `usevarset`. This is optional section - you can describe manually every var in each template definition.
* `templates` is the main section, it contains all templates definitions.

## varset

Each varset must have a unique id and at least one defined variable (`var` block). Every "var" is a definition of one
variable - it will create input field in designer form, where you will put data specific for module to be generated.
It can be anything you want - title for some section in html page, value of variable in PHP code, color or thickness value for css/scss/less files etc.

## var

 Every var definition has a following parameters:

* **name** - unique variable name. If you name it "myvar", every "%myvar%" macro  in your template files will be replaced by value entered in this var in designer form.
* **type** - input type, one of 'text','textarea', 'select','checkbox'
* **width**, **height** - obvious attributes. Can be just a number (width="200") or full css attribute: width="90%", height="60px". Simple number will be postfixed with "px".
* **options** has a meaning only for "select" input var, and should contain a set of pairs "value=text", delimited with ";".
* **default** is optional default (initial) value for this variable.

Below is an example of variable with "select" type :

```xml
    <var name="currency" type="select" label="Main Currency" options="EUR=Euros;USD=US Dollars" />
```

## templates

Section **templates** contains definitions of all registered "templates"
(wich can define anything - plugin for a web application, complete landing page etc.)
Every subsection **template** is a definition of one template.

## template

Section **template** has a following attributes and sub-sections:

* **basename** attribute is a unique name (id) for this kind of template. Mandatory field.
* **title** attribute is a short title that yoo'll see in "template type" select field on designer form. If omitted or empty, **basename** will be used as title.
* **src** attibute defines a zip file (or subdirectory name) that contains all template files. If zip file name is exactly equal to "basename" plus ".zip" (or subfolder named exactly as "basename), it can be omitted.

If "src" attrubute omitted, program first checks for "{basename}.zip file, and if it does not exist, looks for subdirectory {basename} in waPluginator directory.


  **Attention**: if defined zip file is missed, generation will obviously fail. All zip files must be placed in one folder with waPluginator.php
  (if you want, you can place some of them in subfolder and add it's name in `src="subfolder/myfilename.zip"`)
* **colorschemes** : attribute should be added if predefined color schemes used it this template. See details about [color schemes](color_schemes).
* **files** : this section contains specific parameters for generating output files from template sources. It can be needed in non-standard cases.

**example 1**: you want to generate PHP file with "template id" in filename: {mymodule}.php and template file for it is a "main.php" inside your zip. Then do this:
```xml
  <file name="../%moduleid%.php" src="main.php" />
```
So, "src" defines what template file is used, and "name" is a "target" filename, where you can use macro "%moduleid%" for real module id.

**example 2**: you need "conditional" generating depending on entered variable value - then add an attribute "makeif":
```xml
  <file name="html/edit-params.htm" src="html/edit-params.htm" makeif="make_forms"/>
```
In this case you should define a checkbox variable "make_forms", so the file "html/edit-params.htm" will be created only if you checked "make_forms" checkbox.

You don't have to define such a "file" block for every file in your zip archive - just for "specific" cases. All "ordinary" files from zip will be
processed in standard manner:

1. preprocessed by CodePreprocessor (handling #IF .. #ELSE ... #ENDIF, #SWITCH ... #CASE operators)
2. compiled if their file extension matches one of registered file "compilers" ( see about [compilers](compilers) )
3. saved to output folder (subfolder, if source file is in subfolder in zip), with the same filename
  (if source [compiler](compilers) used, final extension can be changed: for example, **scss** can become **css**).
