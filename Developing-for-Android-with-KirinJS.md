This is a step by step guide to get developing for Android with KirinJS.

Firstly you need to pull KirinJS from the git repo (See the relevant page below on how to do this):

 * [Install on OSX](https://github.com/KirinJS/Kirin/wiki/Kirin-Set-Up-OS-X)
 * Install on Windows
 * Install on Linux

Once you've followed the appropriate guide above, start by importing some of the relevant KirinJS library projects:

`Eclipse > File > Import > Existing Project into Workspace > Select root folder > [Select the root folder of KirinJS]`

Then from the list of projects import "Kirin-lib", "Kirin-Javascript" & "Facebook-SDK".

NOTE: While these projects should work fine together, there can be some issues if you don't have appropriate Android targets installed as well as an appropriate environment set up. Easiest solution is to focus on getting Facebook-SDK to build correctly before getting Kirin-Lib to build

Now we have the appropriate libraries in the workspace, create a new Android project.

At the time of writing this guide (26-October-2011) KirinJS does not support Fragments (although we hope to support it soon), so we strongly recommend using Android version 2.3.3 or lower for now.

Right click the project once it's been created and add the Kirin library to your project (Performed in the Android tab on the project preferences screen). You only need to add the Kirin-lib, DON'T  import the Facebook-SDK library.

At this point just make sure everything it building and running correctly.

Instantiating Kirin in your Android project
-------------------------------------------
The first step to using Kirin in your project is to create an instance of the Kirin object which can be accessed throughout the application. To do this create an application class:

    public class KirinApplication extends Application {

        private Kirin mKirin;
    
        public void onCreate() {
            super.onCreate();
            
            mKirin = new Kirin(getApplicationContext(), this);
        }
    
        public Kirin getKirin() {
            return mKirin;
        }
    
    }

To use this you'll need to alter the `AndroidManifest.xml` file to use this Application class, so in this example the manifest will change from:

    <application
        android:icon="@drawable/ic_launcher"
        android:label="@string/app_name" >

to:

    <application
        android:icon="@drawable/ic_launcher"
        android:label="@string/app_name"
        android:name=".KirinApplication" >

Within your activity code you can reference the Kirin by getting the instance from the application:

    private Kirin mKirin;
    
    /** Called when the activity is first created. */
    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.main);
    
        mKirin = ((KirinApplication) getApplication()).getKirin();
    }

This will be how you pass calls down into the javascript. So lets start by writing the javascript for this activity.

In Eclipse create a new project (General > Project).

Now copy and paste the contents of <Kirin Directory>/template/js/ into your javascript project.

For example, if we created a project “ExampleProjectJS” and copied the contents of template/js into the project directory ExampleProjectJS would contain build.sh and an empty scripts directory.

Now open the build.sh script and alter the following line:

    export PROJECT_NAME=<INSERT PROJECT NAME HERE>

to something relevant to your project, but it should contain no spaces

    export PROJECT_NAME=example-project

The build script is used to set up some environment variables used in the main KirinJS build script.
In the Javascript Project, the scripts directory is where the javascript code will live.

A Javascript module per Activity
--------------------------------
To start with let's create `ExampleProjectScreen.js` in the scripts directory. We’ll then add in the following javascript code:

    defineModule("ExampleProjectScreen", function(require, exports) {
    
        var strings = ["KirinJS", "says", "hello", "world"];
        var counter = strings.length;
        var kirin = require("kirin");
    
        exports.onResume = function() {
            console.log("We're Running");
        };
    
        exports.onBtnClick = function() {
            if(counter >= (strings.length - 1)) {
                counter = 0;
            } else {
                counter++;
            }
        
            kirin.js2nativeScreenProxy.setTextViewValue(strings[counter]);
        };
    });

Javascript walkthrough
----------------------
A breakdown of this code is as follows:

    defineModule("ExampleProjectScreen", function(require, exports) {

KirinJS is made up of several modules, here we define a module which will be what we use to determine the logic for the screen. 

The `function(require, exports) { ` is the method for using other modules in your javascript as well as exposing methods to code outside of the module.

For example to use the Kirin module which includes the methods to call methods in native code we use:

    var kirin = require("kirin");

Then to allow the native code to call down into the javascript we expose methods in exports, like so:

    exports.onBtnClick = function() {

The last bit of interesting code is this:

    kirin.js2nativeScreenProxy.setTextViewValue(strings[counter]);

What this is doing is calling the method js2nativeScreenProxy in kirin, which acts as the bridge between the javascript and native code. The setTextViewValue will be the method in your native code which will be called with a string value from the strings array.

Plugging the Javascript into Android
====================================
Now that we have a working javascript backend we need to use it in the native code.

Lets start off with how the javascript works with the android app, we set up a run configuration in Eclipse which will simply run the build script in you’re javascript project, which results in the relevant javascript for the platform and project being put in the android projects assets/generated-javascript directory.

In Eclipse go to Run As > External Tools Configurations and create a new run configuration and enter the following details:

    Location: /bin/sh
    Working Directory: ${project_loc:<Project Name>}
    Arguments: ${project_loc:<Javascript Project Name>}/build.sh android developer assets/generated-javascript

The “android developer” simply states the target platform and “developer” is the build environment which can be altered between “developer”, “qa” or “production”.

A full example would be:

    Location: /bin/sh
    Working Directory: ${project_loc:ExampleProject}
    Arguments: ${project_loc:ExampleProjectJS}/build.sh android developer assets/generated-javascript

Finally in the “Environment Tab” you need to add a new variable:

    Name: KIRIN_HOME
    Value: <Directory of Kirin Source Code Relative to Android Project>`

Example:

    Name: KIRIN_HOME
    Value: ../Kirin/

Now in the native code (i.e. in you activity) to rig up our example javascript file from above, we have:

    public class ExampleProjectActivity extends Activity {
    
    private Kirin mKirin;
    
    private TextView mTextView;
    
        /** Called when the activity is first created. */
        @Override
        public void onCreate(Bundle savedInstanceState) {
            super.onCreate(savedInstanceState);
            setContentView(R.layout.main);
        
            mKirin = ((KirinApplication) getApplication()).getKirin();
            mTextView = (TextView) findViewById(R.id.MainTextView);
        }
    
        public void onResume() {
            super.onResume();
        
            mKirin.setCurrentScreen("ExampleProjectScreen", this);
        }
    
        public void onClick(View v) {
            mKirin.fireEventIntoJS("native2jsScreenProxy.onBtnClick()");
        }
    
        public void setTextViewValue(String text) {
            mTextView.setText(text);
        }
    }

Android code walkthrough
-----------
A run down of the code:

    mKirin = ((KirinApplication) getApplication()).getKirin();

We get the Kirin instance from the application.

    mKirin.setCurrentScreen("ExampleProjectScreen", this);

In the `onResume()` method we set the current screen. This relates to the name in the `defineModule` method in the javascript project. We pass in the `Activity` class so Kirin can call methods from the javascript into native code.

    mKirin.fireEventIntoJS("native2jsScreenProxy.onBtnClick()");

To call down into the javascript we use the above method where the onBtnClick is the name of the method we are trying to call (Remember the method must be the member of the exports passed into the module).

This should be everything you need to do to get up and running. If you want an example app then look inside the demos directory of the Kirin source code.