Welcome to the truetime wiki!

Then you must initialize it in onCreate() in your class that extendsandroid.app.Application.

TrueTime.build().initialize();
initialize also must be run on a background thread. If you run it on the main thread, you will get a NetworkOnMainThreadException

You can then use:

Date noReallyThisIsTheTrueDateAndTime = TrueTime.now();

If your device connected to internet 
TrueTimeRx.now(); // return a Date object with the "true" time.

If your device offline mode. add initialize with offline and cache.
`.withOffline(true)`
`.withSharedPreferencesCache(this)`

*  `val dateOff = TrueTime.Offline()`   // return a Date object with the "true" time fixed with system date.
* `val dateUp = TrueTime.OfflineUp()`   // return a Date object with the "true" time fixed without system date.


