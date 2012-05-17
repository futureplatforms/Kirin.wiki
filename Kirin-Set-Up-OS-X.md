## Installation of dependencies
You will need to install at least one of the SDKs that kirin provides for, but kirin is designed to not depend on having everything installed.

Installation of the platform SDKs is out of scope for this document but provided below are links to the relevant documentation.

### Node.js

Installation and building relies heavily on [node.js](http://nodejs.org). Thankfully, this is relatively easy to install.

Go to [nodejs.org](http://nodejs.org) and install the package that's right for your computer.

### Android SDK
Install the Android SDK, following the [instructions provided by Google](http://developer.android.com/sdk/installing.html).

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

### iOS only: 
You should now be able to change directory into the ``kirin`` directory.

````bash
cd node_modules/kirin
````

Build the static library that your apps will run against.
````bash
cd node_modules/kirin
npm run-script kirinkit
````
## Tell XCode about Kirin
Fire up XCode and go to Preferences, select Locations and then the SourceTrees tab. In my version, it looks like this: 

![XCode->Preferences->Locations->SourceTrees](screenshots/kirin_home-in-xcode.png)

You now need to add an entry for `KIRIN_HOME` with the Kirin installation path you chose previously

## Create your first Kirin app
Back at the command line, you can use a command called `kirin-create` to make a new app project:

````bash
./bin/kirin-create app ~/workspaces/MyFirstKirinApp
````

This will ask a number of questions, but once you're done, it should give you a working app in both Android and iOS.

Here are the questions, and the replies I gave:

````bash
Enter: Project Name: MyApp   
Enter: A short description about the project: My First Kirin App    
Enter: The reverse domain name of your organization: com.example.kirin.demo
Enter: Short Project Name: firstapp
Enter: Prefix for all classes: KA 
Enter: Your company name: Acme Inc
````

Now you've generated a kirin project. 

You may want to have a look around the directory structure in `Finder`.
````bash
open ~/workspaces/MyFirstKirinApp
````
however, you're probably more keen to open XCode: 
````bash
open ~/workspaces/MyFirstKirinApp/platforms/ios/MyApp.xcodeproj
````

Select iPhone 5.1 Simulator from the device menu to the right of the Run/Stop buttons.

Hit Run and XCode will build the app and then launch the iOS emulator. A few seconds later you should see this:

![Demo App Screenshot](screenshots/kirin_demo_app.png)











