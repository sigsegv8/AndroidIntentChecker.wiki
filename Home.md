AndroidIntentChecker
=================
An intent is an abstract description of an operation to be performed. It can be used with startActivity to launch an Activity, broadcastIntent to send it to any interested BroadcastReceiver components, and startService(Intent) or bindService(Intent, ServiceConnection, int) to communicate with a background Service.

An Intent provides a facility for performing late runtime binding between the code in different applications. Its most significant use is in the launching of activities, where it can be thought of as the glue between activities. It is basically a passive data structure holding an abstract description of an action to be performed.

The AndroidIntentChecker will launch an intent for a specific test scenario such as opening a photo through file name. It will allow the user to know which application(s) are receiving the intent.

Compilation
------------------
Use ant to compile the project. You must have the android sdk tools installed on your computer.

Associate the project with target Android-17:

```
$ android update project -p . -t "android-17"
```

Build the apk:

```
$ ant clean debug
```

