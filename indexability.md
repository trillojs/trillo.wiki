Reflect.js lets you easily create web projects that behave as both classic websites (ensuring page indexability) and as dynamic webapps (providing a modern user experience).

app/index.html:

```html
<html :URLPATH="/">
  <body>
    <div>
      <a href="index">[home]</a> | <a href="products">[products]</a>
    </div>

    <:on-off :on="[[head.router.name === 'index']]">
      <div>Home</div>
    </:on-off>

    <:on-off :on="[[head.router.name === 'products']]">
      <div>Products</div>
    </:on-off>
  </body>
</html>
```

This page is delivered for all paths inside its own directory, thanks to the `:URLPATH` directive. It can know what name it was requested with using the built-in `head.router` component.

Based on that, it can decide what actual content is displayed using the `<:on-off>` built-in component.

[http://localhost:3001/app](http://localhost:3001/app):

```
[home] | [products]
Home
```

The same logic runs in both the server and the client. This means when users click a link, navigation is handled in browser and page content is switched with no need for additional requests to the server.

At the same time, both links can be requested directly to the server to get the page with the relevant content, just as if they were two physical pages.

[http://localhost:3001/app/products](http://localhost:3001/app/products):

```
[home] | [products]
Products
```

The `<:on-off>` built-in component is implemented using a [`<template>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/template) tag, meaning its content is effectively removed from the DOM when `:on` is false.

The `head.router` built-in component is implemented using the [Navigation API](https://developer.mozilla.org/en-US/docs/Web/API/Navigation_API) in browsers which support it. Those that don't (including web search engines) will simply navigate the app making actual HTTP requests.

👉 In a real app you'll want to keep different page contents in different `.htm` page fragment files, and you'll include them in the main file using the `<:include>` directive
