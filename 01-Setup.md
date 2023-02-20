## Pre-requisite
* Install NodeJS
* Git

## Install Expo
* Execute the command `npm install expo-cli --global`
* Check in terminal `npx expo whoami`

## Create the first project
* Execute the command `expo init <appname>`
* Template: `blank (default)`
* Then `cd <appname>`
* Run the command `npm run start`

## Connecting to Physical Device
* Go to Google play store/ ios App store
* Search for app `expo` and install it
* Then scan the QR code generated from previous step

## Install Android Emulator
* Go to google and search `Android Studio download`
* Go to `https://developer.android.com/studio`
* Click on the green `Download Android Studio`
* Go through the steps and select all default options
* Restart your system
* Launch android studio
* Go to Tools -> SDK Manager -> Tab `SDK Tools`
* Make sure these are ticked `Android Emulator`, `Android SDK Platform Tools`, `Intel x86 Emulator`
* Copy the android location at the top e.g `C:\Users\biswa007\AppData\Local\Android\Sdk`
* Hit `OK`
* Go to Environment variables 
* System variables -> Path -> Add the android location copied above
* Restart the IDE

## Setup a virtual device in android app
* Device Manager panel, go to `Virtual` tab
* Click on 'Create Device' button or 'Create Virtual Device' link
* Select Phone -> By default Pixel 2 will be selected (go with that)
* Even if you change go with an image that has google play store 
* Next we need to select an android image. 
* We can check and pick the latest stable release (e.g R android version 11)
* Click on the download icon (the down arrow) to download the image
* Then click Next
* Then we will have to select the portrait/landscape. Keep default
* Hit the `Finish` button
* Then we will see the Android device added to the device manager panel.
* Click on `Run button` under actions
* Wait for few minutes, it takes time
* Then open your project in android studio.
* In the terminal run the command, `npm run start`
* Then once started. Press `a` for android
* It will connect to the android emulator 
* download expo and launch our app 
