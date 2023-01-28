Reflect.js is a reactive web server and framework for [Node.js](https://nodejs.org) and the browser.

It's an [Express](https://expressjs.com) application for Node.js which processes and serves  HTML extending its capabilities in both the server and the client.

It turns HTML into a **reactive language** for creating dynamic web apps, made of **reusable components**, that are still **fully indexable** out of the box.

It's made of 5 main parts:

1. preprocessor - enables reusability
2. compiler - adds reactivity
3. runtime - shared between the client and the server, supports indexability
4. server - delivers rendered pages + state and code for the client
5. client - picks up page execution from the server
