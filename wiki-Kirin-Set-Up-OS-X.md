## Installation
Installation and building relies heavily on [node.js](http://nodejs.org). Thankfully, this is relatively easy to install.

### Installation of dependencies
You will need to install at least one of the SDKs that kirin provides for, but kirin is designed to not depend on having everything installed.

Installation for the platform SDKs is out of scope for this document, but provided below are links to the relevant documentation.

#### Node.js
Go to http://nodejs.org and install the package that's right for your computer.

### Android SDK
Install the Android SDK, following [instructions provided by Google](http://developer.android.com/sdk/installing.html).

### XCode with the iOS SDK
Install [XCode from the AppStore](http://itunes.apple.com/us/app/xcode/id497799835?mt=12). Unfortunately, this is Lion only. Kirin may run on other versions of XCode, but it is untested.

## Installing Kirin
This is designed to be as simple as possible, although it does require a command line. 

In a Terminal.app, type:

````bash
cd
npm install kirin
````

NPM is the Node Package Manager. It comes with node.js, and is full of win.

Kirin has been designed to run from within your home directory: 
 * It will put a kirin in a directory called ``node_modules``.
 * it will put a script called `kirin-build` in a `bin` directory in your home directory.

You should now be able to change directory into the ``kirin`` directory.

````bash
cd node_modules/kirin
````

### iOS only: 
Build the static library that your apps will run against.
````bash
cd node_modules/kirin
npm run-script kirinkit
````

We'll also need to tell XCode where ``kirin`` is installed. First we should find out ourselves: in the same terminal window, type:

````bash
pwd
````

This should give a path like: 
````bash
/Users/james/node_modules/kirin
````

Fire up XCode, and go to Preferences, and find the Locations tab. In my version, it looks a like this: 

![XCode->Preferences->Locations->SoureTrees](screenshots/kirin_home-in-xcode.png)






