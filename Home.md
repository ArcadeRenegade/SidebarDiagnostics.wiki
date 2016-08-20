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
* If you are still getting the message. Please follow the steps in this article:
    * https://support.microsoft.com/en-us/kb/2554336

Q: I get an error when re-installing the app.

* There may be a .sys file in the install directory that has an exclusive lock on it.
* Please restart your PC and try the install again.

Q: Sidebar freezes when tethering an Android phone.

* It is a Windows driver issue. Visit [this link](http://forum.xda-developers.com/android/general/fix-usb-tethering-lags-freezes-windows-t3039183) to fix.

Q: Could I help contribute to localizing the app to my language?

* Please visit the [Sidebar Localization repository](https://github.com/ArcadeRenegade/SidebarLocalization).

1. Clone it using git.
1. Translate the middle text column.
1. Add your [culture ID](https://msdn.microsoft.com/en-us/goglobal/bb896001.aspx) in the file name.
1. Submit pull requests for your changes.

#### OR

1. Download Localization.en.csv.
1. Translate the middle text column.
1. Upload it in a comment to [this thread](https://github.com/ArcadeRenegade/SidebarDiagnostics/issues/14).
1. Mention your culture and [culture ID](https://msdn.microsoft.com/en-us/goglobal/bb896001.aspx) in your comment.

Q: Why isn't the sidebar in the correct spot?

* If you are changing your DPI settings, please [view this page.](https://github.com/ArcadeRenegade/SidebarDiagnostics/wiki/DPI-Settings)

Q: How do I pin the app to the taskbar?

* Right click the app's Start Menu or Desktop shortcut and click "Pin to taskbar"
* If you do it any other way, it will be pointing to the wrong version after an update occurs.