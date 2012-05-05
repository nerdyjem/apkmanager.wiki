###Source to APKManager.app

So, in an attempt to make sure people don't somehow screw up the APKManager.app file (because honestly, its something I'd probably wind up doing myself) I've saved the applet **'run only'** from within AppleScript Editor.

However, I understand this can be distressing for some people, so here is the source-code for the applet, try it out yourself if you want!  
([or grab the source .scpt file here on google drive](https://docs.google.com/file/d/0BxBFVjJQRATdTHMyQmFrbHJISXM/edit).)

    to getApkmFolder()
        set tempFolder to choose folder with prompt "APK Manager OSX -- Please select the location of the main  \"apkmanager\" folder"
        set tempTwo to get (POSIX path of tempFolder)
        set apkmFolder to do shell script "dirname \"" & tempTwo & "other\""
        do shell script "defaults write com.girlintroverted.apkmanager maindir \"" & apkmFolder & "\""
    end getApkmFolder
    
    to makeExecutable(mainDir)
        try
            do shell script "chmod -R ug+x \"" & mainDir & "\""
        on error
            do shell script "defaults write com.girlintroverted.apkmanager maindir ERROR"
            display dialog "APK Manager encountered an error trying make directory executable, pleeas try again."
        end try
    end makeExecutable
    
    to runApkm(mainDir)
        tell application "Terminal"
            try
                activate
                set newTab to do script ""
                set number of columns of newTab to 100
                set number of rows of newTab to 39
                set title displays shell path of newTab to false
                set title displays device name of newTab to false
                set title displays custom title of newTab to true
                set custom title of newTab to "APK Manager"
                do script "if [ $(command -v apkm) ]; then apkm; else \"" & mainDir & "other/main.sh\"; fi; exit" in    newTab
            on error
                do shell script "defaults write com.girlintroverted.apkmanager maindir ERROR"
                display dialog "APK Manager encountered an error trying to launch the shell script, please try again."
                do script "exit" in newTab
            end try
        end tell
    end runApkm
    
    to setMainDir()
        set mainDir to do shell script "defaults read com.girlintroverted.apkmanager maindir"
        return mainDir
    end setMainDir
    
    on run
        set prefFolderPath to path to preferences folder as text
        set prefFileName to "com.girlintroverted.apkmanager.plist"
        set prefFilePath to prefFolderPath & prefFileName
        repeat
            try
                get prefFilePath as alias
                set plistExist to "true"
            on error
                set plistExist to "false"
            end try
            if plistExist is "false" then
                getApkmFolder()
            else
                if plistExist is "true" then
                    try
                        set mainDir to setMainDir()
                        if mainDir is "ERROR" then
                            getApkmFolder()
                            set mainDir to setMainDir()
                        end if
                        makeExecutable(mainDir)
                        runApkm(mainDir)
                    on error
                        getApkmFolder()
                        set mainDir to setMainDir()
                        makeExecutable(mainDir)
                        runApkm(mainDir)
                    end try
                    exit repeat
                end if
            end if
        end repeat
    end run 