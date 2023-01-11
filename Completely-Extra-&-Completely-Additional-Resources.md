# Recommended File Editors:

[Notepad++](https://notepad-plus-plus.org/)
![notepad4ever](https://user-images.githubusercontent.com/17692472/211709530-e2a74d40-6ae3-4849-9415-c10b41e5aad3.png)

[SBT or Sublime Text](https://www.sublimetext.com/)
![og-full](https://user-images.githubusercontent.com/17692472/211709453-e90713e1-15fc-4f0b-b3d5-e86e24daf949.jpg)



*******************************************************************************************************************************************************

# [How to Run Multiple Kodi "Builds" Video](https://www.youtube.com/watch?v=7xivK4kaM58)
 This will allow you to run different builds that have different files installed on the same installation version.

*******************************************************************************************************************************************************

# Kodi in Portable Mode *Only works in Windows
This will allow you to run Kodi in multiple different versions on the same machine.

More information can be found about this here [Portable Mode](https://kodi.wiki/view/Portable_mode), in the Kodi Wiki.



## If you have a requirement to run a different version of Kodi or multiple of the same version without removing your current installation, Kodi has the ability to run in portable mode.

### Follow these steps to install additional Kodi setups on the same computer.

    Download required version of Kodi and run the Installation
    During the installation process you will be prompted to specify the install location. This must be changed from the default location offered. Install to...
        A removable USB device, or
        Another folder or hard drive on your computer where standard users have write permission (e.g. not under Program Files)
    Once the Install has finished do not run Kodi until the remainder of these steps have been completed.
    Navigate to where you just installed Kodi and look for the file kodi.exe
    Create a shortcut to kodi.exe. Usually by right clicking on the kodi.exe file and selecting Send to then desktop (create shortcut)
    Right click on the newly created shortcut and select Properties. In Target:, add the switch -p after kodi.exe i.e. "E:\Kodi\kodi.exe" -p and save the change (see image)
    Go to your start menu and locate the newly created entry for your portable install (it will be under new name you gave the install). Right click on the Kodi shortcut there (do not run it!), select properties and make the same -p change as above. Note: In some cases an entry may not be created here. If you intend to only use the shortcut created in the previous step, this step can be skipped.[[1]](https://kodi.wiki/view/Portable_mode#cite_note-1)
    Start Kodi (via either the shortcut or the newly modified start menu entry). This will create a portable_data folder within the portable installation folder. This folder is the equivelant of the [Kodi data folder](https://kodi.wiki/view/Kodi_data_folder) created in standard installations.

**Note:** _It is this shortcut that enables Portable Mode. If you create another shortcut and fail to add the -p switch, or start this portable version of Kodi in another manner, then the standard userdata folder will be created which may overwrite your existing installation of Kodi._

![Portable01](https://user-images.githubusercontent.com/17692472/211708494-2bdf9004-d4d9-49df-ab99-bc3632ac6f8c.jpg)


Location of [Kodi data folder](https://kodi.wiki/view/Kodi_data_folder)
    When using Portable Mode, the location of the [Kodi data folder](https://kodi.wiki/view/Kodi_data_folder) is moved into the portable installation folder and named portable_data
    Using the image example, the Kodi data folder will be located in E:\Kodi v18\portable_data