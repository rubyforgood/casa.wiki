<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
<!-- END doctoc generated TOC please keep comment here to allow auto update -->

> _Last reviewed: 2023-06-14_

In this project, all of the javascript is bundled together and loaded on every page with only a few exceptions. There are 2 bundles one for the main application and one for all casa admin pages. This is so the client can use a cached version every page load after the first one. The same is done with css.

Javascript for the app is found in [`app/javascript`](https://github.com/rubyforgood/casa/tree/main/app/javascript).  
All other assets including styles are found in [`app/assets`](https://github.com/rubyforgood/casa/tree/main/app/assets).  
Styles are written as [sass](https://sass-lang.com/) and compiled down to css. Regular css is supported in .scss files.  

To compile javascript once, run `yarn build`  
If you are editing javascript run `yarn build:dev`. This will compile your javascript every time you edit a js file.  
  
Similarly  
To compile css once, run `yarn build:css`  
If you are editing css run `yarn build:css:dev`. This will compile your css every time you edit a css file.  

Be careful not to run the rake command precompile assets. If you have assets in the public folder, rails will look for assets here instead of `app/assets/builds/` where our assets are expected to be built.