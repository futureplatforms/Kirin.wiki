Back at the command line, you can use a command called `kirin-create` to make a new app project:

````bash
~/node_modules/kirin/bin/kirin-create.js app ~/workspaces/MyFirstKirinApp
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

### Importing into XCode
You can open XCode and open the `xcodeproj` file as usual, and it will import.

If you're already on the command line, following along from above, you can type:
````bash
open ~/workspaces/MyFirstKirinApp/platforms/ios/MyApp.xcodeproj
````

Select iPhone 5.1 Simulator from the device menu to the right of the Run/Stop buttons.

Hit Run and XCode will build the app and then launch the iOS emulator. A few seconds later you should see this:

![Demo App Screenshot](screenshots/kirin_demo_app.png)

### Importing into Eclipse
Again, you need to import a new project into Eclipse.

![File -> Import -> Import Existing Project into Workspace](screenshots/import_projects_into_eclipse.png)

This time, you need to find the app you've just generated. In this example, this is at `~/workspaces/MyFirstKirinApp/`

![Importing ~/workspaces/MyFirstKirinApp projects into Eclipse](screenshots/import_new_app_into_eclipse.png)

This will import two projects:
 - the Javascript project. 
 - the Android project.

You may have to clean the workspace, depending on your Eclipse setup.

Within the Android project, there are two `.launch` files. You can use these to Build the Javascript, and Run the App. In some versions of Eclipse this should already be imported into your launcher menu (the "Play button"). Otherwise, right click on each one in turn and `Run As...`. 


Once you launch the Run  you should be confronted with an emulator:

![Finally, it's on Android](screenshots/kirin_demo_app_on_android.png)










