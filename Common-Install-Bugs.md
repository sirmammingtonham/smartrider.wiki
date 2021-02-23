# Common Installation Bugs
## Build Failure
> Execution failed for task ':app:processDebugGoogleServices. > No matching client found for package name 'com.rcos.smartrider'
* The build folder does not seem to update when switching between branches. Delete the repo and reinstall to fix.
* Remember to add the `google_services.json` again.


> A failure occurred while executing com.android.build.gradle.internal.tasks.Workers$ActionFacade File 'com.android.builder.files.ZipCentralDirectory@6f58452a' was deleted, but previous version not found in cache

1. Invalidate cache in android studio by going to configure -> SDK manager -> search for invalidate cache.
2. Restart your machine.
3. run flutter clean and run it again            
Stackoverflow post for this issue: https://stackoverflow.com/questions/62760392/fluuter-failed-for-task-appmergedebugnativelibs-and-appmergedebugjavaresource

> 'firebase' is not recognized as an internal or external command,
operable program or batch file.
* Only follow this guide if you've already installed firebase tools using npm.

1. run cmd as admin
2. cd C:\users\yourusername\AppData\Roaming\npm
3. firebase login





## Android Licenses
to-do

if it: Exits(1)
You may need to delete you .pub_cache folder found in the flutter folder.
