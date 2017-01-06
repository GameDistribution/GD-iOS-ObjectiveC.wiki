# Integrate API

## Import Library

There are two required files to use our GDApi: GDApi_Framework and Google Mobil Ads Sdk for iOS. 
GDApi_Framework is located on github and availabe to download. 

You can find Google Mobile Ads SDK at the following link: https://firebase.google.com/docs/admob/ios/download

After downloading GDApi_Framework folder, to include it on your project, you need to follow the steps below.

To add GDApi_Framework into your project workspace, right click on your project name on XCode and select **"Add Files to Your Project"**. It is also possible to directly drag and drop GDApi_Framework into project on Xcode. Do not forget to add Google Mobile Ads SDK as well, otherwise it is not possible to receive Ads.

pic1


## Allow App Transport Security

It is supposed to be made some configuration on "Info.plist" file of your project. On Xcode, click info.plist, right click and select "Add Row". Name it as **"App Transport Security Settings"** and add key value. Key is **"Allow Arbitrary Loads"** and value is **"YES"**.

pic2

When all is done, you are ready to use our api! 


# How to Use

## Initialize GDApi

```
#import <GDApi/GDApi.h>
// include GDApi.h as above to use on your implementation file (.m)
```

```

```