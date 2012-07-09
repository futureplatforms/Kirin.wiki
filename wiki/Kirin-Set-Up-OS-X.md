## Installation of dependencies
You will need to install at least one of the SDKs that kirin provides for, but it is designed to not depend on having everything installed.

Installation of the platform SDKs is out of scope for this document but provided below are links to the relevant documentation.

### Node.js

Installation and building relies heavily on [node.js](http://nodejs.org). Thankfully, this is relatively easy to install.

Go to [nodejs.org](http://nodejs.org) and install the package that's right for your computer.

### Android SDK
Install the Android SDK, following the [instructions provided by Google](http://developer.android.com/sdk/installing.html).

OR

Install the ADT plugin for Eclipse and allow it to download the SDK files. See [here](http://developer.android.com/sdk/eclipse-adt.html#preparing) for instructions on how to set up ADT in Eclipse.

### XCode with the iOS SDK
Install XCode [from the AppStore](http://itunes.apple.com/us/app/xcode/id497799835?mt=12). Unfortunately, this is Lion only. Kirin may run on other versions of XCode, but it is untested.

## Installing kirin
This is designed to be as simple as possible, although it does require a bit of command line jiggery. 

Open a terminal and enter these commands:

````bash
cd
npm install kirin
````

NPM is the Node Package Manager. It comes with node.js and is full of win.

Kirin has been designed to run from within your home directory: 
 * It will put a kirin in a directory called ``node_modules``.
 * it will put a script called `kirin-build` in a `bin` directory in your home directory.

The installation process will end with something like this: 

````bash
Now tell Eclipse and XCode that KIRIN_HOME = /Users/james/node_modules/kirin
````

# Preparing your development environment
## XCode 
You should now be able to change directory into the ``kirin`` directory.

````bash
cd node_modules/kirin
````

Build the static library that your apps will run against.
````bash
npm run-script kirinkit
````
## Tell XCode about Kirin
Fire up XCode and go to Preferences, select Locations and then the SourceTrees tab. In my version, it looks like this: 

![XCode->Preferences->Locations->SourceTrees](screenshots/kirin_home-in-xcode.png)

You now need to add an entry for `KIRIN_HOME` with the Kirin subfolder of the Kirin installation path you chose previously.  E.g. `/Users/coolio/Documents/workspace/Kirin/Kirin`

## Tell XCode about node
In the same screen you also need to inform xcode of the whereabouts of Node JS

Add an entry called `NODE` with the path, find this by running `which node` in a terminal, on my machine it is `/usr/local/bin/node`


## Eclipse
Open up Eclipse, and import the `Kirin-Lib` project.

You can do this by going to File -> Import -> Import Existing Project into Workspace.

![File -> Import -> Import Existing Project into Workspace](screenshots/import_projects_into_eclipse.png)

It will ask you for a root directory where you want it to look for projects. If you give it the value known as `$KIRIN_HOME`, you see lots of projects.

Instead, find `$KIRIN_HOME/platforms/android`:

![Importing from /Users/james/node_modules/kirin/platforms/android](screenshots/import_kirin_into_eclipse.png)

You are now ready to create, build and run [your first Kirin app](Creating-your-first-Kirin-app).