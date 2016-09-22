# Color schemes

You can use predefined color scheme in any template/ Setting attribute `colorschemes="1"` in template tag wil turn on
select box for choosing desired color scheme when you select this template in designer form.

Color scheme definitions defined in `colorSchemes.xml` file.
Here is it's syntax.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<colorsets>

  <sets>
    <colorset id="blue" >
       <color name="main_color" value="#007" />
       <color name="main_bg" value="#ccf" />
       <color name="color_h1" value="#44f" />
    </colorset>

    <colorset id="GreenGrass" >
       <color name="main_color" value="#070" />
       <color name="main_bg" value="#cfc" />
       <color name="color_h1" value="#0a0" />
    </colorset>

    <colorset id="black-and-orange">
      <color name="main_color" value="orange" />
      <color name="main_bg" value="#000" />
      <color name="color_h1" value="orange" />
    </colorset>

  </sets>
</colorsets>

```

Each "colorset" must have a unique id and the same color names defined (in our case - **main_color**, **main_bg** and **color_h1**)
So when you select template with enabled "colorschemes", a select box "Color scheme" with options "blue","GreenGrass" and "black-and-orange" will be shown.

And when you select? say, "black-and-orange", preprocessor will substitute all macros "%main_color%" in template files with "orange" value, and so on.
