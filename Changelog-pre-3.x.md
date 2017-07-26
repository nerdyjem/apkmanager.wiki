### APK Manager for Mac OS X

**version: 3.0b**  
**Fri. May 11, 2012**

[CC (by-nc-sa)](http://creativecommons.org/licenses/by-nc-sa/3.0/) Jocelyn Mallon, 2011-2012  
[http://girlintroverted.wordpress.com](http://girlintroverted.wordpress.com)

Original windows version (C) 2010 by Daneshm90  
Adapted from Linux version, by farmatito 2010
******
**This is purely an archive of the changelog for versions prior to 3.0.  
Please see the current [changelog for 3.x branch](https://github.com/jocelynmallon/apkmanager/wiki/Changelog-v3.x) for all new changes.**
******
**v 2.2.5 - April 28, 2012**
******
1. Fixed "adb log" function. I have no idea how or when I broke this, but it was yet another boneheaded mistake.

******
**v 2.2.4 - April 28, 2012**
******
1. Fixed a bug in the "batch sign with private key" option that would cause the signing process to fail if the key and keystore password weren't identical.

******
**v 2.2.3 - April 24, 2012**
******
1. I'm retarded and somehow failed to include zipalign in every release. Fixed.
2. Added zipalign path information to debug/binary info screen.
3. Replaced all instances/uses of 'which' with 'command -v' instead.
4. Fixed an obscure bug that could cause infinite loop in the function to check and set png optimization tool.

******
**v 2.2.2 - April 20, 2012**
******
1. Updated 32-bit optipng to v0.7.1 (Somehow I forgot to update the 32-bit binary when I last updated the 64-bit version)
2. Minor changes to the way debug/binary version info is scraped and displayed. I personally think this new method is cleaner, and more consistent.
3. Fixed bug in binary display screen (debug menu, option 2) whereby pressing "any key" did not actually close the screen and return to debug menu.
4. Updated other/Migrate.sh to dynamically pull the APKManager version banner from whichever other/Script.sh version is present, when its run. This should mean the end of unnecessary updates to Migration Utility.dmg, purely to bump the APK Manager version information.

******
**v 2.2.1 - April 17, 2012**
******
1. Updated pngcrush to 1.7.27

******
**v 2.2 - April 16, 2012**
******
1. Integrated color scheme selection into main APK Manager script. Before now, color selection during setup called its own separate copy of the main APK Manager script: other/script.sh or other/script_black_text.sh. The new method has several benefits:
    1. simplifies the setup process, one simple continue/cancel dialogue.
    2. reduces potential errors in the applescript setup code
    3. reduces the overall size of APKManager (albeit only by ~90k)
    4. removes potential version/bugfix/feature mismatch between script copies
2. Added new option to the "Clean" menu to reset/change color scheme.
3. Fixed a few obscure bugs with the apktool selection menu.
4. Changed the way the default apktool.jar symlink is created in order to prevent APK Manager from ever linking 'mod' versions by default.
5. Added the actual apktool jar file in use to the debug menu information.
6. Added a new custom icon for the apk_manager folder (C) Jocelyn Mallon, 2012
7. Updated portions of both README.txt and TIPS.txt

******
**v 2.1.2 - April 15, 2012**
******
1. Fix bug with decompile/compile resource errors due to old framework files not being deleted when changing apktool.jar versions.
2. Added 2 new apktool versions, an upgraded 1.4.2 version, and 1.4.3 ICS Mod. For most instances, 1.4.3 is still the best option to use.

******
**v 2.1.1 - April 14, 2012**
******
1. Fix brain-dead mistake regarding user settings & private key migration.

******
**v 2.1 - April 14, 2012**
******
1. Migrated private key/keystore storage to user $HOME/.apkmanager/.keystores directory, to prevent unintended/accidental loss of private keys when upgrading apk manager.
2. Moved all user settings to $HOME/.apkmanager directory to preserve settings when upgrading to new versions of apk manager.
3. Updated copyright/CC info in all files.

******
**v 2.0.1 - April 12, 2012**
******
1. Hotfix for bug with private key creation, signing, etc.

******
**v 2.0 - April 12, 2012**
******
1. Back from the dead (well, for now at least)!
2. Repackaged in a .dmg file to alleviate unzip/setup errors.
3. Fixed a handful of various/random bugs.
4. Re-ordered and de-cluttered debug menu (yet again)
5. Added a new sub menu to select text viewing application.
6. Added Chocolat.app to list of text viewing applications.
7. Added option to decompile APK or JAR to java source. This has limitations!
    1. The java source cannot be recompiled by APK Manager
    2. This required 2 new tools be included with APK Manager, [dex2jar](http://code.google.com/p/dex2jar/) and [JD-GUI](http://java.decompiler.free.fr/?q=jdgui)
    3. The process will likely fail if Proguard was run on the file
    4. Only works on files that have code compiled into classes.dex
    5. Probably a lot of bugs and issues I don't know about yet ;)
8. Updated optipng 64-bit to 0.71
9. Updated pngcrush 64-bit to 1.7.25
10. Updated SOX to 14.4.0
11. Updated Smali.jar to v1.3.2
12. Updated Baksmali.jar to v1.3.2
13. Updated adb to v1.0.29

******
**v 1.2.1 - October 18, 2011**
******
1. Fixed a really bad bug in the startup error checking code.
2. Cleaned up error checking yet again, and added wider range of error/exit codes, in case APK Manager exits prematurely. Please see the listing of codes in TIPS.txt.
3. Cleaned up still more syntax.
4. Fixed a couple of bugs in the batch-signing routines
5. Added a fail-safe 'adb kill-server' on successful exit/quit.

******
**v 1.2 - October 10, 2011**
******
1. Added another png optimization tool, "pngout." Due to licensing restrictions however, the binary cannot be redistributed with APK Manager. Instead, APK Manager will prompt the user on first use to download and install pngout. This entire process is automated, and all progress is shown.
2. Added Sublime Text 2 to the list of text editor/log viewing apps.
3. Added Vico to the list of text editor/log viewing apps.
4. Re-arranged debug menu, yet again, to make room for the new PNG tool options and add the two new text editor choices. Because of this, MENU OPTIONS HAVE CHANGED, please read the menu carefully before just typing choices from memory.
5. Re-worked the adblog.txt function, all instructions have been moved to the main APK Manager screen, and the process is now automated. It runs adb kill-server then adb wait-for-device, then uses a timeout script to run adb logcat for ten seconds, saving the output to adblog.txt. After ten seconds, it runs adb kill-server again, closes the new terminal tab, and returns to debug menu.

******
**v 1.1 - October 8, 2011**
******
1. Migrating some code back to 'portable' standards to switch script back to normal /bin/sh environment, in case users have a shell other than bash set.
2. Increased overall width to 90 columns, it just looks and feels better than the old/odball setting of 82 columns.
3. Added a secondary check to program/startup checks to simply disable options to optimize ogg files or optimize png images if sox or optipng were somehow not found/not in users path. Still fatal errors on any other missing program.
4. Cleaned up more redundant code, and streamlined menu generation functions.
5. fixed a bug in startup root-directory check.
6. Cleaned up debug menu (for the million and first time), moved binary version information and path/location information to a separate submenu.
7. Added a user-selectable option to choose either optipng or pngcrush for png optimization functions. Setting is persistent between APKManager launches.
8. Added new "clean" option to reset png optimization tool to default. This is mostly future proofing in case I decide to add additional png apps later.
9. Rearranged some menu items in the "clean" menu.
10. Cleaned up debug info scraping/gathering yet again, it should now properly force a rebuild of the info if it detects changes in kernel architecture from last time APKManager was launched.

******
**v 1.0 - October 1, 2011**
******
1. removed even more leftover/unused code from v0.9.7-v0.9.9 function re-writes.
2. updated TIPS.txt with a few extra tips about system apk files, and also APKManager errors in general.
3. fixed a bug in the new all-in-one function that would allow for invalid keystore selections, and thus error when attempting to sign files.
4. Made a few cosmetic tweaks to various menus to improve overall consistency.
5. Added a startup check to make sure the necessary folders exist, (projects, place-here-for-modding, place-here-for-signing, place-ogg-here, place-here-to-batch-optimize) and if they don't, it creates them.
6. Re-numbered most items on main menu, to remove using "zero" for an option, since its not used in any other menu.
7. Cleaned up and greatly improved code that sets user-selected log-viewer app
8. Cleaned up and consolidated a lot of error strings, hopefully this will help cut down on the number of various typos throughout APKManager.
9. Added a new option to Clean Files/Folders menu to clean APKtool framework files, and this is also now part of the clean all files/folders option.
10. fixed bugs in signing with private keys (both single and batch options) that could possibly allow for invalid keystore selections
11. Updated the naming convention for "batch-sign with test keys" option to use standardized file naming convention (signed-project.apk)
12. Cleaned up even more code by removing all instances of outdated command substitution, a handful of unnecessary double-quotes, etc.
13. Added an additional layer of error-checking for overwriting existing project folders.
14. Removed the last remaining instances of using a relative path, and replaced with absolute paths, using the apk_manager directory set by the setup applet to minimize the number of potential errors.
15. Added still more debug writes to the LOG.txt file.
16. Added persistent compression level setting and respective clean menu item.
17. Completely re-worked debug info scraping/generation, so now the debug menu should be a second slow the first time its launched, while it gathers debug info, but then should only be slow when changing apktool versions, or using the new clean menu to force rebuilding of the debug info.
18. Added new option to "clean files/folders" menu to force rebuild of debug info.
19. Changed to pre-pending APKManager specific path items to $PATH variable instead of appending them at the end. This insures that we always use the binaries supplied with APKManager, and also always use the native OSX unix binaries (sed, find, grep, awk, which, etc.) instead of possibly using gnu versions that a user might have compiled with macports or homebrew.
20. Added an option to "clean files/folders" menu to reset apktool.jar to the newest version available. Yes, redundant, but it can also save steps and time if someone forgets to change apktool back after using an older version.

******
**v 0.9.9 (RC3) - September 27, 2011**
******
1. Added user-selectable APKtool version (includes 1.3.1, 1.3.2, 1.3.2 HC mod 1.4.1 and 1.4.2beta (patched for Android version 3.2 support) by default.
2. re-arranged debug menu, yet again, to add the apktool option.
3. I had to re-work some debug/version information display routines, and sadly this means that the debug menu will take a second longer to display, both on first launch/access, and whenever you change apktool versions. And this makes the apktool menu fairly slow overall.
4. The upside to the debug info changes, is that the main apktool menu will both load faster on first launch, and the entire script should be a lot snappier overall. Only the first launch of the debug menu and the new apktool menu/changes should feel slow/sluggish in any way.
5. APKManager will default to newest APKTool version if none selected.
6. Once again added infinitely more debug info writing to LOG.txt.
7. Added an advanced all-in-one option to zip/compile, sign with private keys and install apk file. This works with all decompile options.
8. A result of the new "advanced all-in-one" option, I completely re-wrote the old zip/sign/install and compile/sign/install functions to share code with the new advanced function. The result should be dramatically faster all-in-one steps in all usage scenarios.
9. Changed system APK compile routine to also keep the original AndroidManifest.xml file by default, since android will ignore apk files if the signature does not match at least the AndroidManifest.xml file.
10. yet again, cleaned up some error checking code, streamlined, etc.
11. added four new options to text editor/log viewing apps, smultron, nano, vi/vim and gnu emacs. Nano, vi/vim and emacs all open a new terminal tab instead of interrupting APKManager use.
12. dramatically cleaned up, consolidated, and improved the "all-in-one" functions, they should all be considerably faster and more reliable now.
13. Switched the positions of "compile, sign, install" and the signing menu so that both of the "Advanced" options are together.
14. Added the option to launch draw9patch (debug menu) this requires that the Android SDK is installed.
15. Cleaned up display of every menu and removed even more duplicate code
16. Double, Triple, Quadruple checked error-checking code, and cleaned up, modified, and removed whenever necessary
 
******
**v 0.9.8.1 (RC2) - September 24, 2011**
******
1. moved changelog out of script, and into this file, hooray!
2. added option to debug menu to open/read CHANGELOG.txt
3. removed debug code that had broken zip/sign/install function
4. removed debug code that had broken compile/sign/install function
5. fixed bug with advanced sign options error checking looping
6. fixed bug with zip/compile, sign, install functions error checking looping
7. cleaned up error checking for the millionth time
8. added a lot of etra debug writes to log file
9. added MacVIM and Aquamacs to text editor/log viewer choices
10. rearranged display of debug menu yet again
11. added option to launch DDMS (debug menu, requires android sdk installed)
12. cleaned up unused and duplicate code throughout entire script

******
**v 0.9.8 (RC2) - September 23, 2011**
******
1. added advanced signing menu, option 13 on main menu
2. this includes private key generation and options
3. switched included font to Bitstream Vera Sans Mono

******
**v 0.9.7 (RC1) - September 21, 2011**
******
1. greatly improved adblog.txt generation solution
2. added advanced adb push option (asb shell stop, push, shell start)
3. added advanced apk decompile option, baksmali code, apktool resources
4. added advanced compile function, built-in check to compile option
5. added option to open adb shell in new tab (debug menu)
6. fixed some broken error checking
7. radically cleaned up script flow, etc.

******
**v 0.9.6 - September 20, 2011**
******
1. added log view app error checking, to ensure command line tools for selected app have been installed on the users system
2. added Coda to text editor options

******
**v 0.9.5 - September 20, 2011**
******
1. added preliminary support for jar files by using baksmali/smali
2. included baksmali.jar and smali.jar, both version 1.2.8
3. streamlined error checking, yet again
4. added persistent java heap option (debug menu)
5. added reset persistent heap and log view app options to cleaning menu

******
**v 0.9.4 - UNRELEASED, broken and incomplete code**
******
1. add warning before overwriting project folder when extracting/decompiling
2. fixed batch optimize png function
3. optimized menu inputs in many places

******
**v 0.9.3 - September 19, 2011**
******
1. auto-set project if there is only one file in modding folder
2. fixed decompile/extraction error checking

******
**v 0.9.2 - September 19, 2011**
******
1. write Java heap size, on script startup, and any changes to log file
2. write compression level on startup and any changes to log file
3. tweak debug menu information yet again
4. tweaked "clean files/folders menu" display
5. tweaked "select project menu" display
6. added option to manually set root directory

******
**v 0.9.1 - September 19, 2011**
******
1. added option to make generate and adblog.txt (logcat) (debug menu)
2. made user text editor/log viewer setting persistent
3. cleaned up debug menu a little bit
4. cleaned up project selection menu
5. added standardized input error routine

******
**v 0.9 - September 18, 2011**
******
1. added basic architecture checking, prevent running on PPC Machines
2. added 32-bit support (uses the new architecture checking to setup) and include 32-bit and 64-bit versions of 7za and optipng.
3. only including 32-bit "sox" binary since compiling for 64-bit fails
4. added debug menu with binary paths, version info, etc.
5. added user settable editor for log viewer
6. changed most menu exit keys to "Q"
7. added root directory check on start

******
**v 0.8 - September 18, 2011 (First public release by Jocelyn Mallon)**
******
1. changed $maindir to "PWD -P" since OSX default readlink has no -f option
2. added return to main menu option to project selection menu

******
**v 0.7 - UNRELEASED**
******
1. started adding advanced/comprehensive error checking
2. added preliminary log file support

******
**v 0.6 - UNRELEASED**
******
1. added "keep" folder support to system apk compile routine
2. added no-set-project checking in many places
3. removed outdated linux change-log
4. paranoid checks for directory changes

******
**v 0.5 - UNRELEASED**
******
1. added multiple project support, project selection menu, etc.
2. override OSX built-in rm function with one to move files to ~/.Trash
3. added basic error checking on adb pull

******
**v 0.4 - UNRELEASED**
******
1. removed startup "clean" prompt
2. added comprehensive "clean files/folders" menu

******
**v 0.3 - UNRELEASED - (beginning of changes by Jocelyn Mallon, 2011)**
******
1. cleaned up overall display and colorized interface
2. set script to use OSX default bash environment
3. re-enabled optimize png images and optimize ogg options
4. added z, zp, p options to batch-optimize
5. added batch signing support
6. added option for user to set java heap size and compression level