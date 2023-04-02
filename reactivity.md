## Reactivity

Reflect.js is an [Express](https://expressjs.com/) application for [Node.js](https://nodejs.org/) which processes and serves web pages, giving them the ability to execute unified client/server reactive logic.

```bash
npm install -g reflectjs
# now you can start a local server with the "reflectjs" command
cd <document-root-dir>
reflectjs
# 2023-03-31 11:46:18: START http://localhost:3001
```

index.html:

```html
<html>
  <body :count="[[0]]"
        :did-init="[[
            setInterval(() => count++, 1000)
        ]]">
    seconds: [[count]]
  </body>
</html>
```

Reflect.js adds page-specific code that starts executing in the server and continues in the client.

By opening [http://localhost:3001/](http://localhost:3001/) you'll get a live seconds counter, and in the page source you can see it was initially output with "seconds: 0" and then regularly updated in the client.

Requests with the `__noclient` parameter can be used to see what the page looks like to clients with no support for JavaScript, like search engine crawlers, so opening [http://localhost:3001/?__noclient](http://localhost:3001/?__noclient) you'll get a static page saying "seconds: 0".
