## Welcome to the solidos wiki!
Check subpages for specific documentation.
* [SolidOS specifics](https://github.com/solid/solidos/wiki/DevelopingWithSolidOS)
* [Solid-ui specifics](https://github.com/solid/solidos/wiki/Solid-UI-tips)
* [DataKitchen specifics](https://github.com/solid/solidos/wiki/AddingDataKitchen)
* General [FAQ](https://github.com/solid/solidos/wiki/FAQs)


## About SolidOS

#### The data browser hack: upgrading your browser

This refers to a specific way in which the SolidOS is deployed for users who at first only have a conventional web browser - a hypertext browser not a data browser.  It is a hack -- in the original computing sense of a crafty, though not beautiful, little thing which gets the job done.

How does the data browser work?

1. The user goes with a normal web browser to access some data object (like a to-do list).
1. The server sees the browser doesn't understand the data natively.
1. The server sends back a little placeholder HTML file, `databrowser.html`, instead of the data.
1. The `databrowser.html` file loads the `mashlib.js` Javascript library, which can now understand the data.
1. The `mashlib.js` then re-requests the original data, but accepting data formats.
1. The server supplies the actual data of the to-do list or whatever it was.
1. The `mashlib.js` code provides an editable visualization of the data.

The mashlib human interface is *read-write*: where the user is allowed to edit: it lets them edit the data and create new things.  It is *live*, in that often the data browser signed up (using a websocket) for any changes which other users make, so users' screens are synchronized.

A major limitation of the data browser hack is that current web browsers are made to distrust any code loaded from one domain that uses data from another domain.  This makes it hard, strangely complicated, and sometimes impossible to do some things.

#### And Many More…

In addition to the well-established deployment patterns above, there are many other ways of developing with SolidOS and the mashlib and we look forward to learning what is possible and needed.
