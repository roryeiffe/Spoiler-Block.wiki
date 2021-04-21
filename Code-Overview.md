# Introduction

There are two main directories on our codebase: src and public. the src directory contains the content that is displayed in the popup when you click on the Spoiler-Block logo on the top right of your chrome browser. The public directory contains information that encapsulates the rest of the extension. 

# src directory

Since we injected ReactJS into the project, the src directory is mostly comprised of JS files. The "main" file, App.js is where all of the components are rendered. The components subdirectory (src/components) is where we have all of our components (color picker, custom words, more info, etc.). App.js takes the components from the components directory and renders them all in the pop-up. 

# public directory

The public directory contains files that are specific to the extension, in particular: manifest.json, content.js, and background.js. The purpose of manifest.json is to signify which JS files should be used for the background and content scripts (as well as some other things, such as including the name/description of the extension). The background script is what is always running while the extension is active. The content script is activated whenever a user enters a new webpage. The content script can therefore access elements on the webpage. The background and content scripts can communicate with each other as well as with the extension pop-up through message passing. 

# Overview of code interactions

The user can change certain values from the extension pop-up. These values are stored in App.js or in the rendered components. These values (such as color, spoiler threshold, and custom words) are sent to the background script through message passing. The background script stores these values (since it is always running) and can pass them along to the content script. When a new page is loaded, the content script runs. Thanks to the message passing, the content script is able to filter out words (including the custom words that the user passed in) and block them out with the user's custom color. 