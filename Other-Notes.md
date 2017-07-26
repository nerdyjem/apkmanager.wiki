### Other Notes:

APK Manager for Mac OS X was written and designed for my own personal use, and originally configured solely for light text, on a dark terminal background. Over the course of its release history, I built in the option to set dark/black text with light backgrounds. However it does not actually change the background color you have set in your default terminal application.

For anyone that might want it, I've included the default configuration file for how I personally setup Terminal.app. To use this configuration, simply double click the **"JocelynCustom.terminal"** file in the apkmanager directory to add the settings to Terminal, then open Terminal Preferences and on the "Startup" tab, select the top option:

    "On startup, open: New window with settings:"

and from the dropdown menu, select:

    "JocelynCustom"

Please note, the included terminal configuration file uses the font [**"BitSreams Vera Sans Mono"**](http://www.dafont.com/bitstream-vera-mono.font) This is among the absolute best fixed-width fonts and is freely available online (and is also allowed to be freely redistributed.) I have included the font in this download, please install it by launching Apple's included "Font Book" application, selecting "File" then "add fonts" and navigate to the folder:

    apkmanager/bitstream_vera_mono

And follow the on screen prompts to install the font.

Also note, if you choose not to use the included "JocelynCustom" terminal settings, you will likely still need to resize your terminal window to avoid scrolling apkmanager. This can be done by increasing the default number of rows and columns for your default terminal view to at least:

**100 Columns**  
**39 Rows**

This is set in Terminal > Preferences > Settings then select your default settings from the list on the right and switch to the "window" sub-tab

*(Please note, if you run APKManager.app, then the default columns and rows will be set automatically at every launch.)*