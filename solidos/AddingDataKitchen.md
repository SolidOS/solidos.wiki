# Adding Data Kitchen into SolidOS

## Steps needed to get Data Kitchen working locally in SolidOS

1. Use documentation for adding a repo.\
    `npm run add data-kitchen https://github.com/solid/data-kitchen.git`
2. Within the data-kitchen directory run ci.\
    `cd workspaces/data-kitchen && run npm ci`
3. To link or use mashlib inside Data Kitchen there are two options.\
   The first option is to just take the mashlib from solidos/workspaces/mashlib/dist/mashlib.js and copy it into workspaces/data-kitchen/assets and overwrite the mashlib.js in that directory. Otherwise the command ` ln -s mashlib/dist/mashlib.js data-kitchen/assets/mashlib.js` can be run from the workspaces directory.
4. Now data-kitchen can start.\
    `npm run start`