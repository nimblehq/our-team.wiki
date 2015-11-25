## 1. Structure of SVG sprite sheet 
Below picture is SVG structure that we use in our team.

```
<?xml version="1.0" encoding="utf-8"?>
<svg version="1.1" xmlns="http://www.w3.org/2000/svg" 
     xmlns:xlink="http://www.w3.org/1999/xlink"
     width="16" height="64">
  
  <!-- viewBox="x y width height" -->
  <!-- height is number of symbol * height of symbol -->

  <defs>
    <!-- every symbol tag (icon) is in defs tag -->
    <symbol id="example" width="16" height="16">
      <!-- code for icon svg -->
    </symbol>
    <symbol id="example-2" width="16" height="16">
      <!-- code for icon svg -->
    </symbol>
  </defs>

  <!-- use tag link to the symbol tag for display icon symbol in SVG sprite sheet -->
  <!-- translate(0,16) => position of symbol in sprite sheet x = 0, y = 16 -->  

  <use xlink:href="#exmaple"/>
  <use xlink:href="#exmaple-2" transform="translate(0, 16)"/>
</svg>
```

## 2. Meaning of tags in SVG file 
1. `<svg></svg>` 
   - setting up **xlink namespace** to standard xlink namespace. 
   - **Why** we want to setup this namespace, **because** any time you want to refer to a xlink element or attribute on the svg element or any of its children, you have to use it in combination with the xlink prefix. 
   - **viewBox** attribute
