1. In Xcode, create a new macOS bundle project.
2. In order for your project to use Spotlight Bridge APIs you'll need to add the Spotlight Bridge Framework to your project. To do this, drag the compiled SpotlightBridge Framework into the Linked Frameworks and Libraries section of the general settings for the bundle target.
3. Inside the project build settings for the bundle target, edit the `Framework Search Paths` setting and add the containing directory of the Spotlight Bridge Framework. This ensures Xcode can locate the Spotlight Bridge Framework when building.
4. To make testing a lot easier, we will setup a copy phase to automatically copy the built bundle to the Spotlight Bridge extension directory. Go to the Build Phases tab in project settings. Click the add button, and select `New Copy Files Phase`. Change Destination to `Absolute Path` and set the `Path` to `$(USER_LIBRARY_DIR)/Application Support/SpotlightBridge`. Next add the bundle to the copy files list by clicking the add button and selecting the bundle from the products directory.

4. Add a new Cocoa Class which subclasses SPBQuery. This class will be the primary interface to SpotlightBridge. You can use any language, both Objective-C and Swift are supported. 
5. Go to the header file or Swift file of the class you just created and import SpotlightBridge.
Objective-C `#import <SpotlightBridge/SpotlightBridge.h>` or `import SpotlightBridge` for Swift.
6. Implement performQuery:WithCompletionHandler method in your class.

To test your extension, first build your extension. Next build and run SpotlightBridge from the SpotlightBridge Xcode Project. You'll see an additional spy glass in the menu bar, use this to test your extension with Spotlight.