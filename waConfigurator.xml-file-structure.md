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

   <plugintypes>

     <plugin basename="std" title="Simple Plugin Stub">
       <files>
         <file name="../%plugin%.php" src="main.php" />
         <file name="backend.php" src="backend.php" makeif="create_backend"/>
         <file name="%plugin%.js" src="std.js" makeif="create_js" />
       </files>
       <vars>
         <var name="create_backend" type="checkbox" label="Generate  backend" default="0" />
         <var name="create_js" type="checkbox" label="Generate  js module" default="0" />
       </vars>
     </plugin>

     <plugin basename="landing_dl" title="Landing:download page" colorschemes="1" src="landing-dl.zip">
       <vars>
         <usevarset>landing</usevarset>
         <usevarset>textblocks</usevarset>
         <var name="btn_enternow" type="text" width="200" label="[Enter] Button text" default="Yes, I want it!"  />
       </vars>
     </plugin>

   </plugintypes>

</config>
```
As you can see, there is a few separated sections:
* `credits` contains information about author. This section is optional.
* `varsets` : this is a section where you define "blocks" of variables that can be attached to any of plugin parameters set.
  See in example: we have to varsets: "landing" and "textblocks", and both of them included in plugin type called "landing_dl",
  in special tag `usevarset`. This is optional section - you can describe manually every var in each plugin definition.
* `plugintypes` is the main section, it contains all plugins definitions.

## varset

Each varset must have a unique id and at least one defined variable (`var` block). Every "var" is a definition of one 
variable - it will create input field in designer form, where you will put data specific for module to be generated.
It can be anything you want - title for some section in html page, value of variablew in PHP code, color or thickness value for css/scss/less files etc.

## var

 Every var defintion has a following parameters:

* `name` - unique variable name. If you name it "myvar", every "%myvar%" macro  in your template files will be replaced by value entered in this var in designer form.
* `type` - input type, one of 'text','textarea', 'select','checkbox'
* `width`, `height` - obvious attributes. Can be just a number (width="200") or full css attribute: width="90%", height="60px". Simple number will be postfixed with "px".
* `options` has a meaning only for "select" input var, and should contain a set of pairs "value=text", delimited with ";".

Below is an example of variable with "select" type :

```xml
    <var name="currency" type="select" label="Main Currency" options="EUR=Euros;USD=US Dollars" />
```
