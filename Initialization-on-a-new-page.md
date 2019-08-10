There are 3 steps in initialization process and 2 files involved into it: CONTENT/MAIN.JS and BACKGROUND/CORE.JS.

### First step
Everything starts with a new tab opened in a browser. Content script stops page loading and sends a request to background script to get user settings and information about opened tab. Here is an object it sends:

    {
        type: "INIT"
    }

### Second step
Background script collects data and send it back with such format:

    {
        type: "INIT"                      // id of the chrome tab asked for settings with "INIT"
        tabType: "console"|"page"|"mixed" // type of tab
    }

### Third step
On this step content script use received information to build a DOM tree of the tab. After this it sends "READY" signal to the background, which changes action button tab look.

    {
        type: "INIT"
    }