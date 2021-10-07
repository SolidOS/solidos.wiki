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

