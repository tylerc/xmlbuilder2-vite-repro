# xmlbuilder2-vite-repro

This repro demonstrates an issue loading xmlbuilder2 with the latest vite.

Run:

```sh
npm install
npm start
```

Then visit: http://localhost:5173/

You should see an error like:

```
Uncaught TypeError: Class extends value undefined is not a constructor or null
    at node_modules/xmlbuilder2/lib/builder/XMLBuilderCBImpl.js (XMLBuilderCBImpl.ts:33:39)
    at __require (xmlbuilder2.js?v=ad9908d6:3:50)
    at node_modules/xmlbuilder2/lib/builder/index.js (index.ts:2:1)
    at __require (xmlbuilder2.js?v=ad9908d6:3:50)
    at node_modules/xmlbuilder2/lib/index.js (index.ts:1:1)
    at __require (xmlbuilder2.js?v=ad9908d6:3:50)
    at index.ts:1:66
```

In the DevTools console.
