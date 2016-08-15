Welcome to the venue-ios wiki!

##How to Build
---------------
Venue for iOS needs a few prerequisites to get things built.
1. Have a Mac.  There is no way around this.
2. Install Xcode and the Xcode command line tools.
3. Install cocoapods (http://cocoapods.org).
4. Have a developer account.

Once you've got those taken care of, go ahead and open the venue.xcworkspace file in Xcode.  DO NOT open the .xcodeproj file.  IT WILL NOT WORK.

By clicking on the blue file named Venue on the left hand panel you'll bring up the build and project settings.  The first page you see should show you the bundle ID and some other settings regarding the project.

You can, but don't have to, change the bundle ID from com.jimboulter.venue to something else like edu.rpi.venue.

You will need to specify which account you're signing the code for.  Make sure you have your certificate installed for the dev account you're deploying for.  This is covered in Apple's setup and should be pretty self-explanatory once you've got your account.  You'll probably be prompted to log in with that Apple ID somewhere along this process.

Command-B to build, Command-R to run.  To build for the app store do the following:

Next to play and stop on the top left of Xcode, you'll see the currently selected scheme.  Set that scheme to Generic iOS Device by clicking on it.

Then go to the Product menu on the top bar and hit Archive.  This will open up the Organizer window and you'll see your build there once it's done.  Hit Upload to App Store and your build will be uploaded to your iTunes Connect page.  You'll need to upload some screenshots to get it on the app store proper.  We can provide those if needed.

itunesconnect.apple.com should take you to your iTunes Connect account and you'll find that build you uploaded to be there.  You've got to fill out descriptions for the app as well as the screenshots mentioned earlier.

From there you can use emails to do TestFlight Beta distributions and you can even publish to the app store, pending apple's approval.

We don't use encryption in the app, we don't need any special anything for that, for when iTunes Connect asks.  We don't need any disclosure or anything like that.