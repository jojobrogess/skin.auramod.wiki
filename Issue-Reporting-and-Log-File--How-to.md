AFAIK I think this skin sets the log level to 1, but you can get more information about how to turn on logging [here](https://kodi.wiki/view/Log_file/Advanced).

Essentially you can create/add this code to your `advancedsettings.xml` file:
```
<advancedsettings>
    <loglevel>2</loglevel>  
</advancedsettings>
```

Which is located here:

Operating system  | Userdata Folder
-- | --
Android | Android/data/org.xbmc.kodi/files/.kodi/userdata/ (see note)
iOS | /private/var/mobile/Library/Preferences/Kodi/userdata/
LibreELEC | /storage/.kodi/userdata/
Linux | ~/.kodi/userdata/
Mac | /Users/<your_user_name>/Library/Application Support/Kodi/userdata/
Nvidia Shield (SMB) | smb://<nvidiashieldurl>/internal/Android/data/org.xbmc.kodi/files/.kodi/userdata
OSMC | /home/osmc/.kodi/userdata/
tvOS | /private/var/mobile/Library/Preferences/Kodi/userdata/
Windows | %APPDATA%\Kodi\userdata
Windows Portable | <Install location chosen by you>\portable_data\userdata\
Windows via Microsoft Store | %LOCALAPPDATA%\Packages\XBMCFoundation.Kodi_4n2hpmxwrvr6p\LocalCache\Roaming\Kodi\
Windows Xbox | %LOCALAPPDATA%\Packages\XBMCFoundation.Kodi_4n2hpmxwrvr6p\LocalCache\Roaming\Kodi\ 

*************************************************************************************************************************************

## Well I feel like it depends on what type of "Kodi" you're using, the normal one or a standalone like libreelec. 

### Depending on your device, logs are located in:

<html><body>
<!--StartFragment--><div style="margin-left: 4em;">

Operating System | File/Folder Path
-- | --
Android | The folder may differ depending on the device: /data/org.xbmc.kodi/cache/temp/kodi.log /sdcard/Android/data/org.xbmc.kodi/files/.kodi/temp/kodi.log /storage/emulated/0/Android/data/org.xbmc.kodi/files/.kodi/temp/kodi.log
CoreELEC | /storage/.kodi/temp/kodi.log
iOS/tvOS | /private/var/mobile/Library/Preferences/kodi.log
LibreElec | /storage/.kodi/temp/kodi.log
Linux | $HOME/.kodi/temp/kodi.log
macOS | /Users/<username>/Library/Logs/kodi.log
Nvidia Shield (SMB) | smb://<nvidiashieldurl>/internal/Android/data/org.xbmc.kodi/files/.kodi/temp/kodi.log
OSMC | /home/osmc/.kodi/temp/kodi.log
Windows | %APPDATA%\Kodi\kodi.log
Windows Portable | <Install location chosen by you>\portable_data\
Windows (UWP) | %LOCALAPPDATA%\Packages\XBMCFoundation.Kodi_4n2hpmxwrvr6p\LocalCache\Roaming\Kodi\kodi.log
Special protocol | special://logpath (this can be used by scripts)


</div>
<p><br>
</p><!--EndFragment-->
</body>
</html>Operating System 	File/Folder Path
Android 	The folder may differ depending on the device:

    /data/org.xbmc.kodi/cache/temp/kodi.log

    /sdcard/Android/data/org.xbmc.kodi/files/.kodi/temp/kodi.log

    /storage/emulated/0/Android/data/org.xbmc.kodi/files/.kodi/temp/kodi.log

**************************************************************************************************************************************

From there you can either upload the file directly to Github or through an online service like:

https://pastebin.com/

And then there are internal addons like: 

https://kodi.wiki/view/Add-on:Kodi_Logfile_Uploader
![ovmfa47](https://user-images.githubusercontent.com/17692472/211703706-6b598a86-bcc3-45c8-a08f-151c01ef52b1.jpeg)

I feel like these are little dumb because I absolutely HATE writing out URL's fully, but your feelings may differ. 

