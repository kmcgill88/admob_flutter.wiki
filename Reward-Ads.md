### Make sure you have initialize the plugin first. You can learn how to do this in the [Installation Wiki Page](https://github.com/YoussefKababe/admob_flutter/wiki/Installation)

Showing Reward Ads
```dart
// First, create a reward ad
AdmobReward rewardAd = AdmobReward(
  adUnitId: getRewardBasedVideoAdUnitId(),
);

// Reward ads must be loaded before shown.
// Make sure to always load them ahead so they can be
// available to be shown immediately to the user
rewardAd.load();

// Check if the ad is loaded and then show it
if (await rewardAd.isLoaded) {
  rewardAd.show();
}

// Finally, make sure you dispose the ad if you're done with it
rewardAd.dispose();
```

### Listening to Reward Ads events

Listening to reward ads events works the same as with banners and interstitials, except that rewards have some additional events. One of them is the `rewarded` event which you should listen to so you know whether your users have earned the reward or not:

```dart
AdmobReward rewardAd = AdmobReward(
  adUnitId: getRewardBasedVideoAdUnitId(),
  listener: (AdmobAdEvent event, Map<String, dynamic> args) {
    if (event == AdmobAdEvent.rewarded) {
      print('User was rewarded!');
      print('Reward type: ${args['type']}');
      print('Reward amount: ${args['amount']}');
    }
  },
);
```