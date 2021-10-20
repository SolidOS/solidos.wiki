# Developing with SolidOS


The basic instructions for running setting up SolidOS can be found here https://github.com/solid/solidos. Due to the complexity of the repo there are times more information is needed. This document gives some more detail into what can be done to resolve issues that may arise.

## Steps to setup/run SolidOS using different branches
The first few steps (1-4) are also included in the main documentation mentioned above.

1. Clone the repo.
2. Run the setup.\
    `npm run setup`
3. Double check the setup completed correctly by running the watch.\
    `npm run watch`
4. Add any other pane or repo that will be modified. See example below.\
    `npm run add solid-logic https://github.com/solid/solid-logic.git`

5. Within the repo that should use a different branch, pull the desired branch.  See example below.\
    `cd workspaces/solid-ui && git checkout branch-name`
6. Once that has been done for any repository using a different branch then run the following command from the main solidos directory.\
    `npx lerna bootstrap --force-local`
7. Lastly, the watch from Step 3 can be ran again and SolidOS will be up and running.

(!) in case the change does not work, maybe a node cache clear will help with `npm start -- --reset-cache`

Note: Once these steps have been followed changes can be made inside any workspaces/repo-name library or pane and the change should be immediately shown in SolidOS. Changes to node-solid-server are the only exception. In this case SolidOS may need to be restarted.

## Running solidos on NSS locally on [localhost:8443 as multi-user](https://github.com/solid/solidos/issues/38#issuecomment-919186031)
You have a full running multi-user local-server with access to the filesystem at /workspaces/solid and retained data.

- Change the cert location depending on your use case.
- nota : with the new auth-upgrade the logout may not log you really out. To logout do `https://<yourPod>.localhost:8443/logout`

## The data browser hack: upgrading your browser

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
