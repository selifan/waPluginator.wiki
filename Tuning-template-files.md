# Tuning template files

When you constructed (or found in internet) ready-to-use landing page or other collection of html,css/scss/less,js etc. files,
you need to prepare some of them for preprocessing, by placing macros in place of text blocks, titles, color values in css and so on.
Then you can pack all of them in zip file or just place in subdirectory of waPluginator folder.

## Example 1.

We want to write some html code in our index.html only if we filled respective text field in waPluginator designer form.

Suppose, we have a variables `text_block_02`,`text_block_03` and if we leave them empty, html code block won't be rendered in output file.
To achieve that, make a code like this:

```html
#IF text_block_02
<div class="one-third">
   <div class="clearfix">
     <span class="icon-stack">
        <i class="icon-circle icon-stack-base"></i>
        <i class="icon-bolt"></i>
     </span>
     <p>%text_block_02%</p>
   </div>
</div>
#ENDIF

#IF text_block_03
   ...
#ENDIF
```
As you see, variable text_block_02 is used in #IF macro to define whether to create this block or not,
and the same var (surrounded by "%") placed somewhere in code to insert text entered in designer.

## Example 2

We have a sccs file (source that should be compiled to css). In our template we use a color schemes and we want a colors from shosen scheme
to be placed as "sccs variables" to be processed later by scss compiler. 

```css
$main_color: %main_color%;
$main_bg : %main_bg%;
$color_h1 : %color_h1%;
...
body {
	height: 100%;
	margin: 0;
	padding: 0;
	font-size:100%;	
	color: $main_color;
}
h1{ 
 text-align:center; 
 font-size:54px; 
 color: $color_h1;
}
```
What will happen whith this scss code:

1. First, macros `%main_color%`, `%main_bg%`,  `%color_h1%` will be substituted by color codes from chosen "color schema"
(And of course, all other `%var_name%` macros that defined in your "vars" will be handled too !)
2. As this template file has a "scss" extension, next action will be a compiling by compiler registered for 'scss' extension.
3. Finally, text content will be saved to the output file with extension "css"

