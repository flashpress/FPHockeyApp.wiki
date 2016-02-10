# ASDOC
[http://flashpress.ru/blog/contents/ane/hockeyapp/7.1/asdoc/](http://flashpress.ru/blog/contents/ane/hockeyapp/7.1/asdoc/)

# Information
```ActionScript
trace('new FPHockeyApp');
trace(' aneVersion: '+FPHockeyApp.VERSION+'.'+FPHockeyApp.BUILD);
trace(' sdkVersion: '+FPHockeyApp.VERSION_HA_SDK+' / '+FPHockeyApp.VERSION_HA_BUILD);
trace(' isSupported'+FPHockeyApp.manager.isSupported);
if (!FPHockeyApp.manager.isSupported) {
  return;
} else {
  trace(' osVersion: '+FPHockeyApp.systemVersion);
}
```

# Init HockeyApp
```ActionScript
var appId:String = "yourAppId";
FPHockeyApp.manager.configureWithIdentifier(appId);
FPHockeyApp.manager.startManager();
```

# FPCrashManager
soon

# FPUpdateManager
soon

# FPFeedbackManager
soon
