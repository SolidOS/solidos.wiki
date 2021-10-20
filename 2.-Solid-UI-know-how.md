# authorization and current user
- webId's
- login/logout
- more: https://github.com/solid/solidos/blob/main/documentation/Using_Private_Resources_In_SolidOS.md
# diagram
# app management
# UI concepts
## Refresh of UI
- doing a refresh of whole UI is not ideal because of a lot of recalculations, reason why UI element/component level refresh is advised or resource refresh.  
- UI element refresh:
    - a good example in Solid is maybe the activity of login, when a user is logged in, you are able to do more things: chat, add a friend... So how to do this?
    - the Solid-ui takes care of element refresh through the refresh functions which is available on the div itself. Example code [here](https://github.com/solid/solid-ui/blob/1d0043a780d38fded6c6fd38f9597c55e3672f13/src/chat/infinite.js#L748 )
    - if one needs to refresh more elements part of the same div, refreshTree(div) triggers that all refresh functions of each div is called. Example [here](https://github.com/solid/solid-ui/blob/1d0043a780d38fded6c6fd38f9597c55e3672f13/src/chat/infinite.js#L378) 
    - in a nutshell:
```javascript
 const parentDiv = dom.createElement('div')
 const div = dom.createElement('div')
 div.refresh = function () {
      div.innerHTML = "updated";
    }
 parentDiv.appendChild(div)
 UI.widgets.refreshTree(parentDiv)
```
- resource refresh:
    - in general javascript elements can have eventListeners. One can make use of eventListeners (like 'click') to change a UI element's look and text, for example. 
    - a good example is when we delete a file or folder the whole display of the folder-pane must change/rerender to show that the file/folder disappeared. This is achieved through the `kb.updater.addDownstreamChangeListener(folder, refresh)` function. Code example [here](https://github.com/solid/folder-pane/blob/e1ccc490e5cf130819fff0052480b609778d1e04/folderPane.js#L124 ) 
    