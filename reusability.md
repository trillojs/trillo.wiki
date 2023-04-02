In HTML pages there's always a number of blocks replicated with minimal changes:

```html
<div class="products">
  <div class="product">
    <span>Gadget<span>
    <span class="price">€1</span>
  </div>
  <div class="product">
    <span>Widget<span>
    <span class="price">€2</span>
  </div>
</div>
```

Using the `<:define>` directive you can declare your own custom tags:

```html
<:define tag="app-product" class="product">
  <span>[[name]]<span>
  <span class="price">€[[price]]</span>
</:define>

<div class="products">
  <app-product :name="Gadget" :price="1"/>
  <app-product :name="Widget" :price="2"/>
</div>
```

We now have a much simpler markup that clearly specifies what it represent (an application product) and what's specific to each instance (name and price), greatly improving readability and maintainability.

Custom tag definitions are usually collected in page fragment files, with a `.htm` extensions so the server won't deliver them, and page fragments are `<:import>`-ed in pages when needed:

```html
<html>
  <head>
    <:import src="lib.htm"/>
  </head>
  <body>
    <app-product :name="Gadget" :price="1"/>
    <app-product :name="Widget" :price="2"/>
  <body>
</html>
```

Because it's imported inside the `<head>` tag, `lib.htm` can further declutter page code by referencing any needed CSS file and declaring the usual meta tags itself:

```html
<lib>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link href="index.css" rel="stylesheet">

  <:define tag="app-product" class="product">
    <span>[[name]]<span>
    <span class="price">€[[price]]</span>
  </:define>
</lib>
```

👉 Page fragments must have an arbitrary root tag, `<lib>` here.
