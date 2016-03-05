##Sidebar Diagnostics Wiki

###FAQ:

Q: I am getting a message that my Performance Counter cache is corrupted. How can I fix this?

* To fix this, you need to run a CMD command as administrator:
    1. Open Start Menu
    2. Search for "Command Prompt"
    3. Right click on "Command Prompt"
    4. Click "Run as Administrator"
    5. Type in this command and press enter: `C:\windows\system32\lodctr /r`
    7. If you receive an error, run this instead: `C:\windows\syswow64\lodctr /r`

Q: Could I help contribute to localizing the app to my language?

* Certainly, please visit [this thread](https://github.com/ArcadeRenegade/SidebarDiagnostics/issues/14#issuecomment-188647586).
* Download the latest Localization.xlsx file that I posted.
* Change the "Text" column to whatever you think it should be for your language.
* Upload your new Localization.xlsx file in a new comment.
* Please include your language (and [culture](https://msdn.microsoft.com/en-us/goglobal/bb896001.aspx) if applicable).

Q: How to fix the sidebar freezing when tethering an Android phone?

* It is a Windows drive issue. Visit [this link](http://forum.xda-developers.com/android/general/fix-usb-tethering-lags-freezes-windows-t3039183) to fix.

Q: Why isn't the sidebar in the correct spot?

* If you are changing your DPI settings, please [view this page.](https://github.com/ArcadeRenegade/SidebarDiagnostics/wiki/DPI-Settings)

Q: How do I pin the app to the taskbar?

* Right click the app's Start Menu or Desktop shortcut and click "Pin to taskbar"
* If you do it any other way, it will be pointing to the wrong version after an update occurs.