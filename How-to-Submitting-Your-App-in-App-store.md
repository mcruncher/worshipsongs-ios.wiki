## Prerequisites:

 **Make sure you have the following ready before you even get started:**
 > 1. Your app’s name_
 > 2. Your app’s description_
 > 3. At least one app screenshot. These should be sized 320×460 (no status bar); 320×480; 640×920 (retina, no status); 640×960 (retina); or, for landscape, 480×300 (no status bar);480×320; 960×600 (retina, no status bar); or 960×640 (retina). [Click to Refer how to take screen shot](https://github.com/crunchersaspire/worshipsongs-ios/wiki/Capturing-a-Screenshot-on-an-iOS-Device)

***
## Preparation

* click “Manage Your Applications” in iTunes Connect:

* Click “Add New App”

* Choose the primary language of your app and your company name and click contine. 
> **Note:** Be careful here. This is the only opportunity you’ll have to enter your company name. Once you click “Continue,” it will be very hard to change

* Then next page,Fill the following:

![](http://cdn1.raywenderlich.com/wp-content/uploads/2012/01/devprog177-500x238.jpg)

> 1. Fill in the name of your app (it should at least be similar to the app name that appears under your app’s icon on the device), 

> 2. an SKU number (any number with two or more digits will do) and your bundle ID. 

> 3. The possible bundle IDs are pulled from the app IDs you registered in the Provisioning Portal, so choose the right one for your app.Click “Continue” when ready.

* Now you have to choose the availability date for your app. and Now choose your price tier or indicate that your app will be free.

![](http://cdn2.raywenderlich.com/wp-content/uploads/2012/01/devprog179-500x187.jpg)

* Set the version number (should be the same as in your app’s Xcode project), fill out the description (this is what the users will see in the app store), and select the categories appropriate for your app.
Then consider the keywords.

![](http://cdn2.raywenderlich.com/wp-content/uploads/2012/01/devprog181-500x389.jpg)

* fill in the required information to determine your app’s rating

* you’ll need to submit one screenshot for the iPhone and one for the iPad.
![](http://cdn5.raywenderlich.com/wp-content/uploads/2012/01/devprog185-500x177.png)

* After uploading, check order of the screenshots and click “Save”:

![](http://cdn2.raywenderlich.com/wp-content/uploads/2012/01/devprog187-500x334.png)

* The app is almost ready to be submitted. We just need to do one more thing. Click “View Details” below the app’s icon:

![](http://cdn2.raywenderlich.com/wp-content/uploads/2012/01/devprog189-500x350.png)
".
* On the next screen, click “Ready to Upload Binary” and Just click “Save” and “Continue".

* Now your app is ready for upload. Let’s go back to Xcode.

![](http://cdn1.raywenderlich.com/wp-content/uploads/2012/01/devprog197-500x138.jpg)

## Submitting App with Xcode

* Go to Xcode and choose iOS Device in the scheme chooser.
![](http://cdn5.raywenderlich.com/wp-content/uploads/2012/01/devprog199-500x149.png)

* Then choose “Archive” from under the “Product” menu.

* If everything is okay with the build, Xcode will open the Organizer window with your app in the Archives tab. You don’t really need to click “Validate…” here because this will be done when you submit anyway, and Xcode should have already validated against most problems. So save yourself some time and click “Submit…”

![](http://cdn5.raywenderlich.com/wp-content/uploads/2012/01/devprog203-500x176.png)

* Enter your iOS Developer credentials and click “Next”.

* Choose the app you want to submit and your submission identity. The identity is the provisioning profile you used to sign the app and should be pre-selected. Make sure everything is correct and click “Next”.

* When the upload finishes, you should see this message. Just smile and click “Finish”.

* You’re done now. You should receive a couple of emails from iTunes Connect telling you your app has been uploaded and is waiting for review. If you go back to iTunes Connect you should see your app changing status:

![](http://cdn4.raywenderlich.com/wp-content/uploads/2012/01/devprog213-500x342.png)

* After a few minutes the status should change to “Waiting For Review”