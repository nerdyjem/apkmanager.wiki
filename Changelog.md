### APK Manager for Mac OS X

**version: 3.0b**  
**Fri. May 11, 2012**

[CC (by-nc-sa)](http://creativecommons.org/licenses/by-nc-sa/3.0/) Jocelyn Mallon, 2011-2012  
[http://girlintroverted.wordpress.com](http://girlintroverted.wordpress.com)

Original windows version (C) 2010 by Daneshm90  
Adapted from Linux version, by farmatito 2010
*****
**v 3.0 beta 1 - May 11, 2012**
*****
1. Radically re-worked the vast majority of APK Manager back-end structure.  
SINCE SO MUCH HAS CHANGED, PLEASE DO NOT MANUALLY UPGRADE/MOVE FILES TO YOUR OLD apk_manager FOLDER UNLESS YOU KNOW ABSOLUTELY SURE WHAT YOU ARE DOING. V3.0+ TOTALLY CHANGES THE BACKEND DIRECTORY STRUCTURE. IT IS HIGHLY RECOMMENDED THAT YOU ENSURE YOU HAVE MIGRATED ANY EXISTING USER SETTINGS AND PRIVATE KEYS TO THE NEW $HOME/.apkmanager LOCATION PRIOR TO UPGRADING TO V3.0a+.

   ********APK MANAGER PREFERENCE STORAGE SCHEMA HAS BEEN CHANGED AGAIN********

2. In an attempt to be a better 'mac citizen' APK Manager now uses a standard mac ".plist" file to store all user settings. On first launch, v3.0+ will search for existing settings/preferences and migrate them into the new preference file. The plist and can be found at:
```
$HOME/Library/Preferences/com.girlintroverted.apkmanager.plist
```
This has the side-effect of slowing down certain operations, but I feel the effect is both barely noticable, and a worthwhile sacrifice to behave more like an actual mac application.

3. Reworked APK Manager to allow the use of programs installed with [**Homebrew**](http://mxcl.github.com/homebrew/).
4. Due to the changes to work with Homebrew, APK Manager now has an internal setup/install script.
5. Removed applescript Setup.app and APKManager.command, please launch APK Manager by using the new APKManager.app
6. Added applescript APKManager.app. This handles absolute first-step setup, of creating the new plist file if it doesn't exist, and prompting the user for the location of the "apkmanager" folder if its not found automatically. You can freely move the APKManager.app into /Applications if you want, though if you use automatic updates, when updating, a new version will be automatically copied/downloaded into the apkmanager folder at every update. I'm trying to figure out a fix for this.
7. APK Manager now supports automatic updating using git and github.com! This requires that you have git installed, either from [Homebrew](http://mxcl.github.com/homebrew/), [Macports](http://www.macports.org/), [Xcode](http://itunes.apple.com/us/app/xcode/id497799835), or the [standalone git installer](http://git-scm.com/).
    1. By default, APK Manager will only check for automatic updates once/week. This interval/frequency can be changed to anything from 1 day to 31 days in the new automatic updates menu (from main menu, option 24, then option 8)
    2. By default APK Manager will check for updates on the 'master' branch, currently the only branch at time of v3.0beta release. In the future, once 3.0 can be considered stable, I plan on adding a beta/develop channel, and pushing my work in progress to github regularly. Users will be able to change branches to help test new features, fixes, etc., once that happens.
    3. One caveat of the Automatic update process, if APK Manager does actually pull in new changes from github, or if APK Manager has to switch branches during the update process, it will automatically exit once finished. I just don't currently know any other way of dumping the old script(s) from memory and running the updated versions automatically.
8. Automatic updates can be setup regardless of whether or not APK Manager was setup to use Homebrew, assuming "git" is installed.
9. Added a 'wrapper' script for all java based application calls.
10. Changed the APK Manager banner text to be dynamically generated. This really won't matter for users, but it saves me time when preparing new releases.
11. Added check to see if global ANDROID_SDK_ROOT information is set, and if APK Manager detects a homebrew install of the android sdk, it will set ANDROID_SDK_ROOT automatically when running.
12. Added ANDROID_SDK_ROOT information to debug menu/information screen.
13. Removed a ton of behind-the-scenes directory changing ('cd') to help isolate and reduce files potentially extracting/compressing wrong.
14. APK Manager no longer includes dex2jar by default, but instead (like pngout) will offer to download it and copy to apkmanager/other/dex2jar upon first attempted use of "View Java Source" option.
15. Added an option to "View Java Source" to attempt to de-obfuscate files.
16. APK Manager no longer includes old versions of apktool.jar (roughly half of the ~30mb dmg filesize was from old apktool.jar versions.) Instead, like dex2jar and pngout, APK Manager can automatically download them upon first attempt to change the apktool version in use.
17. Added an option to compress/encode .9.png files without a working project
18. Added pages to the dynamic menus (projects, keystores, apktool versions) to prevent the user needing to scroll their terminal window.

*****
Please see the [pre 3.x changelog page](https://github.com/jocelynmallon/apkmanager/wiki/Changelog-pre-3.x) for any older changes.