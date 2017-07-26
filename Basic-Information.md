### So, what is this anyway?:

**Q**. I'm having some kind of problem with apkmanager, is there a first-step troubleshooting suggestion?  
**A**. Not really, I haven't really made it that far yet with documentation, etc. That said, I'd suggest trashing the .plist (preferences) file and try again. You can find the plist file here:
```
$HOME/Library/Preferences/com.girlintroverted.apkmanager.plist
```
**Q**. Where did the custom folder icon go with v3.0?  
**A**. Git is retarded when it comes to the OSX 'icon' resource files, so the icon is ignored by the git repository. It is however available here to download on dropbox, just click the link below.

![apk manager folder icon](http://i.imgur.com/TbqfN.jpg)  
[apk_manager_folder_icon.zip](http://dl.dropbox.com/u/9401664/APK%20Manager/apk_manager_folder_icon.zip)

**Q**. So How does APK Manager work anyway?  
**A**. Uhm, this might be a long answer.

The first thing to know is that APK Manager is by itself, just a poorly written, horribly organized, utterly massive (~4500+ lines) shell script to automate other tools. All it does is present these tools in a prettier (well, in my opinion) interface.

So what other tools does APK Manager use to function?

<table>
    <tr>
        <td> 1. <a href="http://code.google.com/p/android-apktool/">apktool by brut.all </a></td>
        <td> 2. <a href="http://code.google.com/p/smali/">smali and baksmali by jesusfreke </a></td>
    </tr>
        <td> 3. <a href="http://code.google.com/p/dex2jar/">dex2jar by pxb1988 </a></td>
        <td> 4. <a href="http://java.decompiler.free.fr/?q=jdgui">JD-GUI by Emmanuel Dupuy </a></td>
    </tr>
    <tr>
        <td> 5. <a href="http://developer.android.com/sdk/index.html">adb, aapt, zipalign, ddms, draw9patch </a></td>
        <td> 6. <a href="http://p7zip.sourceforge.net/">p7zip (unix port of 7za/7zip) </a></td>
    </tr>
    <tr>
        <td> 7. <a href="http://optipng.sourceforge.net/">optipng </a></td>
        <td> 8. <a href="http://pmt.sourceforge.net/pngcrush/">pngcrush </a></td>
    </tr>
    <tr>
        <td> 9. <a href="http://advsys.net/ken/utils.htm">pngout </a></td>
        <td> 10. <a href="http://sox.sourceforge.net/">sox (Sound Exchange) </a></td>
    </tr>
    <tr>
        <td> 11. <a href="http://www.java.com/en/download/faq/develop.xml">java (run jar files, jarsigner) </a></td>
        <td> 12. signapk.jar (author unknown?) </td>
    </tr>
</table>

Ok, so since APK Manager is just an automation script for other tools, it has to actually have those tools, and know where they reside on disk. It accomplishes this one of two ways:

1. Using programs/binaries installed via [**Homebrew**](http://mxcl.github.com/homebrew/).
2. Using a selection of binaries I personally compiled, and some downloaded from within the script (pngout, dex2jar) on first use.

Why two different methods? Well, for one, Homebrew is insanely awesome, and every mac power user should be using it. Its a small, fast, safe package manager for OSX, that builds the majority of its packages from source, against standard OSX libraries on your computer. This means they'll be smaller, faster, and better optimized than the pre-compiled binaries. Plus it uses /usr/local for its prefix, and /usr/local/bin is included in the global $PATH variable by default on OSX.

However, Homebrew has a drawback though, and it can be a big one. It requires the Xcode command line tools to function. For most users, this means a ~2GB+ install of [Xcode from the Mac App Store](http://itunes.apple.com/us/app/xcode/id497799835?mt=12).

So, for people that either can't, or don't want to install Xcode & Homebrew, the pre-compiled option still exists.

And because of that, APK Manager has a fixed directory structure **(./other, ./other/bin, ./other/lib, ./other/apktool, ./other/dex2jar)** that it adds to your $PATH variable while its running. (For anyone concerned, shell scripts run in their own sub-process, and can't set global environment variables. So when APK Manager exits, its directories get wiped from $PATH)

**Q**. Ok, why the long explanation again?  
**A**. Mostly to segue into the next section, ;)

Basically, in order for the main APK Manager script (./other/main.sh) to function, it has to both know where itself and all required programs physically reside on disk, and it does this by referencing the location to itself inside the script. So when you first run APKManager.app (or first launch ./other/main.sh from the command line) it saves the directory where it found itself 'maindir' into the com.girlintroverted.apkmanager.plist file and then recalls this on ever subsequent run. So if 'maindir' can't be found, then APK Manager can't setup your path for ./other/lib, ./other/bin, etc. and won't function.

In the future, I'll probably try and just bury all files inside APKManager.app, and reference everything based on the location of APKManager.app but I didn't want to drag out the wait for v3.0 release any longer than I already have.

For additional information, please ([**see 'advanced/nerd info' section**](https://github.com/jocelynmallon/apkmanager/wiki/Advanced-Nerd-info).)