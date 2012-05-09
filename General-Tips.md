###APK Manager for Mac OS X

**version: 3.0a**  
**Tue. May 08, 2012**

[CC (by-nc-sa)](http://creativecommons.org/licenses/by-nc-sa/3.0/) Jocelyn Mallon, 2011-2012  
[http://girlintroverted.wordpress.com](http://girlintroverted.wordpress.com)

Original windows version (C) 2010 by Daneshm90  
Adapted from Linux version, by farmatito 2010
******
**A Note about sending/submitting log files**
******
If for any reason you have errors with APK Manager that you can't resolve, I'm happy to look through your log file when I have some free time. The best way (and my preferred way) to submit log files, is using [**pastebin**](http://pastebin.com/index). Just copy and paste the entire contents of your LOG.txt file into a new paste, make sure its not private, and then send me the link (either on the [issue tracker here](https://github.com/jocelynmallon/apkmanager/issues), back on [my blog](http://girlintroverted.wordpress.com/), or via forum threads on [rootzwiki](http://rootzwiki.com/topic/4879-utility4-28-2012-apk-manager-for-mac-os-x-intel-only-v225/) and [xda-devs](http://forum.xda-developers.com/showthread.php?t=1285130).)

******
**APK Manager Tips**
******

1. If Modifying system apps, never re-sign them unless you want to re-sign all apk's that share its shared:uid

2. An extension of the first tip, you should virtually never need to re-sign a jar file. However you can (and should) zipalign them without any issues.

3. By default, if you select "yes" to the system apk prompt when compiling an apk file, APKManager will preserve the original AndroidManifest.xml. This is due to the way android parses signatures for system files. Any changes you make to the AndroidManifest.xml file should still be preserved because of the way the resources.arsc file is compiled. If however you make changes to AndroidManifest.xml and they are not applying, please select no when asked if its a system APK, and then manually copy over the META-INF folder and its contents from the original APK file into the new one.

4. If decompiling/recompiling system apps and if AndroidManifest.xml was not preserved from the original apk, then either push the apk when in recovery or try using the advanced adb push option, which does the following:
```sh
    adb remount
    adb shell stop
    adb push something.apk /wherever/something.apk
    adb shell start
```
5. Decompiling a themed apk is usually not possible (this is almost always because of malformed nine-patch png files) instead you must get the original unthemed apk, then decompile, make your theme/xml changes and recompile

6. When optimizing png images inside apk files, its important to note the tool you use: optipng, pngcrush, or pngout (if its installed.)

    1. **optipng**: is the APK Manager default, and is decently fast and does an ok job optimizing png images. It is actually a fork of pngcrush

    2. **pngcrush**: is the tool used by the CyanogenMod team for optimizing png images it can be faster or slower than optipng, and accordingly, can fluctuate between better and worse results, filesizes, etc.

    3. **pngout**: is a proprietary png optimization algorithm, used in commercial products. pngout is copyright [Ken Silverman](http://advsys.net/ken/utils.htm) though its not open source, command line versions have been released, free of charge. It is arguably the best png optimizing tool, though it can at times render the image un-editable after optimization, so be sure to keep a backup of your original png files before optimizing them.

7. If you get stuck and the log doesnot give you any indication what you are doing wrong, then please submit your log file for me to look over. And if its not a editing problem i.e its something regarding when you push or install to your phone, then post your adb log as well. To create an adb log from within APK Manager:

    1. Open debug menu (option 24 from main menu)
    2. Select option "19" (create adb log)
    3. Follow the onscreen instructions
    4. Once done, your adblog.txt file will be in root directory

8.  When using adb pull, the path information is case sensitive:

    ```
    /system/app/SystemUI.apk
    ```
    **AND NOT**
    ```
    /system/app/systemui.apk
    ```

9. If decompiling and compiling large jar files (framework.jar, etc.) you will probably get java out of memory errors if you don't increase the heap size to at least 256mb.

10. If you have other problems, and the log file doesn't seem to be much help and you honestly can't figure out why, please go to the debug menu, and look for the current root directory. If that directory is somehow not where you cloned/copied apk_manager you WILL have errors. Also, please submit your log file for me to review, since this should never happen. The directory is listed towards the top:
```
"Current root directory:"
```

11. APK Manager has several command line option flags:
    1. -x: turn on "trace mode" (set -x) for the entire script
    2. -v: turn on "verbose mode" (set -v) for the entire script
    3. -e: turn on "error mode" (set -e) for the entire script
    4. -t: to run the directory startup check without entering the main loop. This can be helpful to diagnose problems with starting APK Manager. If apkm -t exits with return value "64" (echo $?) then it completed check successfully, and the script should be ok to run.

******
**General OS X Terminal/Unix Tips**
******

Its a great idea to start learning how to use the terminal in Mac OS X, it
can literally be a lifesaver if something ever goes wrong.

Some helpful links to check out:

1. This has some great information on bash (the default OSX shell) startup files:  
[http://blog.toddwerth.com/entries/4](http://blog.toddwerth.com/entries/4)

2. And this link has the official GNU reference manual for the bash shell:
[http://www.gnu.org/s/bash/manual/bash.html](http://www.gnu.org/s/bash/manual/bash.html)

3. This is a super handy shell script to add "bookmarks" to bash:
[http://blog.toddwerth.com/entries/12](http://blog.toddwerth.com/entries/12)

4. This is an amazing plugin for the Apple Terminal.app; I can't life without it.
[http://totalterminal.binaryage.com/](http://totalterminal.binaryage.com/)

5. This is my favorite package manager for osx, if you ever need GNU tools that Apple doesn't include by default with OSX, try this:
[http://mxcl.github.com/homebrew/](http://mxcl.github.com/homebrew/)

6. An alternate package manager for Mac OS X, my personal experiences with it have been very good, it just ran slower for me than homebrew.
[http://www.macports.org/](http://www.macports.org/)