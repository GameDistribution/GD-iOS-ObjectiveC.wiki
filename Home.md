# Integrate API

## Import Library

There are two required files to use our GDApi: GDApi_Framework and Google Mobil Ads Sdk for iOS. 
GDApi_Framework is located on github and availabe to download. 

You can find Google Mobile Ads SDK at the following link: https://firebase.google.com/docs/admob/ios/download

After downloading GDApi_Framework folder, to include it on your project, you need to follow the steps below.

To add GDApi_Framework into your project workspace, right click on your project name on XCode and select **"Add Files to Your Project"**. It is also possible to directly drag and drop GDApi_Framework into project on Xcode. **Do not forget to add Google Mobile Ads SDK** as well, otherwise it is not possible to receive Ads.

![](http://www.gamedistribution.com/images/gd-ios/ios-native-1.PNG)


## Allow App Transport Security

It is supposed to be made some configuration on "Info.plist" file of your project. On Xcode, click info.plist, right click and select "Add Row". Name it as **"App Transport Security Settings"** and add key value. Key is **"Allow Arbitrary Loads"** and value is **"YES"**.

![](http://www.gamedistribution.com/images/gd-ios/ios-native-2.PNG)


When all is done, you are ready to use our api! 


# How to Use

## Initialize GDApi

```
#import <GDApi/GDApi.h>
// include GDApi.h as above to use in your implementation file (.m)
```

```
/* Params
  gid: Your game id
  regid: Your user id
  this initialization also shows an interstitial ad if preroll is enabled on your profile.
*/

  NSString *gid = @"51deada1cd904e0d8e2a4d33e889e038";
  NSString *regid = @"82B343C2-7535-41F8-A620-C518E96DE8F6-s1";
  [GDLogger init:gid andWithRegId:regid];
    
  [GDLogger debug:true]; // enable log messages
```

## Show Banner
There are two types ads which the developer can request for: Interstitial and banner ads.

![](http://www.gamedistribution.com/images/gd-air/air-and-3.PNG)

```
/*
  This function takes several params.
  isInterstitial: Boolean value 
  aligntment: LEFT, CENTER or RIGHT of the screen  * for banner ad
  position: TOP, MIDDLE or BOTTOM  of the screen   * for banner ad
  size: BANNER, LARGE_BANNER, MEDIUM_RECTANGLE, FULL_BANNER or LEADERBOARD 
*/
```

```
 Boolean isInterstitial = false;
 [GDLogger showBanner:isInterstitial]; // requesting for standart banner 320x50
```
```
 isInterstitial = true;
 [GDLogger showBanner:isInterstitial]; // requesting for a interstitial
```
```
 This shows a 320x50 banner on top and middle of the screen
 NSString* size = BANNER;
 NSString* alignment = CENTER;
 NSString* position = TOP;   
 [GDLogger showBanner:size withAlignment:alignment withPosition:position];
```

## Banner Sizes

![](http://www.gamedistribution.com/images/gd-ios/ios-native-3.PNG)

## Banner Alignment and Position

![](http://www.gamedistribution.com/images/gd-air/air-and-5.PNG)


## Other Methods 

```
* API sends how many times 'Play Button' is clicked. If you invoke 'play' many times, 
 * it increases 'PlayGame' counter and sends this counter value. 
*/              
  [GDLogger play];


/**
 * API sends how many times 'CustomLog' that is called related to given by _key name. 
 * If you invoke 'customlog' many times, it increases 'CustomLog' counter and 
 * sends this counter value. 
 */     
 * @param   key        Your custom key it should be maximum 10 chars
 */     
 NSString* key =@"your key";
 [GDLogger customlog:key];

/**
 * It closes Banner Ad
 */
 [GDLogger closeBanner];


/**
 * Adds event listener 
 * Takes a param where you would like to listen api events. For example, in your viewcontroller , you can pass "self" as param.
 */
 [GDLogger addEventListener:self]
```

## Events

```
/**
 * After adding event listener such as [GDLogger addEventListener:self]
 * Add methods below as how they are into your ViewController (where you want to listen events). Method names must be the same.
 */

-(void) onBannerReceived:(GDAdDelegate*) sender withData:(NSData*) data{
    NSDictionary *receivedData = (NSDictionary*) [NSKeyedUnarchiver unarchiveObjectWithData:data];
    NSLog(@"Banner received!"); // handle data however you want
    /*
     * Received data keys: adType, width, height
     */
}
-(void) onBannerClosed:(GDAdDelegate*) sender{
    NSLog(@"Banner closed!");
}
-(void) onBannerFailedToLoad:(GDAdDelegate*) sender withData:(NSData*) data{
    NSDictionary *errorData = (NSDictionary*) [NSKeyedUnarchiver unarchiveObjectWithData:data];
    NSLog(@"Banner failed to load!");
    /*
     * Error data keys: adType, error
     */
}


```