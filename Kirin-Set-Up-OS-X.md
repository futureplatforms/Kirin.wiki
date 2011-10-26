To get up and running with KirinJS you need the following:

* Kirin Source Code
* NodeJS
* Working Development Environment for your Platform

## Kirin Source Code

If you haven't already set up git on your machine, then [see here for a guide](http://help.github.com/mac-set-up-git/).

To pull from the repo, open a terminal:

    cd <Directory to Store KirinJS>
    git clone git://github.com/KirinJS/Kirin.git

## node.js

The simplest method is to grab the [latest dmg](https://sites.google.com/site/nodejsmacosx). Alternatively you can [grab the source, and compile it yourself](http://nodejs.org/). 

## Java

Currently, the javascript is minified using Google's Closure compiler. This requires Java.

This is only done on `production` and `qa` builds. For `developer` builds, this shouldn't be needed.