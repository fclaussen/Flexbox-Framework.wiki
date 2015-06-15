Flexbox Framework is still very young and for now it is a grid system only. It will soon be much more.

To use this grid system, follow the examples:

# Basic:
Start by adding an element of class row. This is your block to contain elements. Add elements with specific classes to define screen size and amount of columns to use. Like this: **small-#, medium-#, large-#, xlarge-#, xxlarge-#**. Replace # for the number of columns you would like to use.

**Flexbox Framework is mobile first.** Code for small screens first and larger devices will inherit those styles. Customize as necessary.

**HTML**
```html
<div class="row">
	<div class="small-2 large-4">small-2 large-4</div>
	<div class="small-4 large-4">small-4 large-4</div>
	<div class="small-6 large-4">small-6 large-4</div>
</div>
<div class="row">
	<div class="small-12 large-3">large-3</div>
	<div class="small-12 large-6">large-6</div>
	<div class="small-12 large-3">large-3</div>
</div>
<div class="row">
	<div class="small-6 large-2">small-6 large-2</div>
	<div class="small-6 large-8">small-6 large-8</div>
	<div class="small-12 large-2">small-12 large-2</div>
</div>
<div class="row">
	<div class="small-3">small-3</div>
	<div class="small-9">small-9</div>
</div>
<div class="row">
	<div class="small-12 large-4">large-4</div>
	<div class="small-12 large-8">large-8</div>
</div>
<div class="row">
	<div class="small-6 large-5">small-6 large-5</div>
	<div class="small-6 large-7">small-6 large-7</div>
</div>
<div class="row">
	<div class="small-12 large-6">large-6</div>
	<div class="small-12 large-6">large-6</div>
</div>
```
**OUTPUT:** http://fclaussen.github.io/Flexbox-Framework/#basic