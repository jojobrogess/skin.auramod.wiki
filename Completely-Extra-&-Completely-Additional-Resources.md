# This Page will consist of RANDOM Resources
Until there is enough of a group to start new pages

*******************************************************************************************************************************************************

## Recommended Skin Development Software:

[Kodi Dev Kit](https://github.com/phil65/kodidevkit)

In order to get everything working you need to manage your Kodi add-ons as a project while havin the add-on root as the only project folder.
To allow JSON-RPC interaction with Kodi you also need to install script toolbox ( https://github.com/phil65/script.toolbox ) as well as activating JSON control via Kodi settings.
Also, don´t forget to set up your KodiDevKit settings!

### Feature list:

##### Kodi Log:

- Open log from command palette
- Jump to code where exception ocurred by pressing shift+enter when line with path is selected


##### Syntax Highlighting:

- Added custom syntax highlighting for
  - Kodi language files
  - Kodi SkinXML files
  - Kodi log files


##### Tooltips:

- Show english translation when label id is selected
- Show additional translation of choice when label id is selected
- Show actual color / color hex / alpha % for all color themes when color is selected
- Show variable content
- Show include content
- Show font tag
- Show constant value
- Show value of selected Kodi InfoLabel in tooltip (by using JSON-RPC)
- Show infos for selected image (image dimensions and file size)
- Show window file name


##### JSON-RPC: (newest script.toolbox version needed)

- Auto-reload skin after saving xml
- Execute builtins from command palette
- Reload skin
- Display Kodi InfoLabel


##### Shortcuts:

- Auto-completion for common Kodi snippets
  - builtins
  - boolean conditions
  - window names
  - include names
  - variable names
  - font names
  - constant names


##### Shortcuts:

- Jump to include (shift+enter)
- Jump to variable (shift+enter)
- Jump to constant (shift+enter)
- Jump to font (shift+enter)
- Jump to label definition (shift+enter)
- Jump to color definition (shift+enter)
- Preview skin image (ctrl+enter)
- Switch xml folder (ctrl+shift+enter)
- Replicate code fragments (and insert asc. number starting with [offset]) (ctrl+shift+x)


##### Fuzzy searches:

- Search through all skin labels
- Search through all textures including preview
- Search through all available fonts
- Search through all translated strings ($LOCALIZE[id]) of currently open file
- Search through all boolean conditions
- Search through all builtins


##### Sanity checks:

- Check for unused includes / invalid include references
- Check for unused variables / invalid variable references
- Check for unused fonts / invalid include font references
- Check for unused labels / invalid label references
- Check for invalid values / structure:
  - invalid nodes
  - invalid attributes
  - invalid attribute values
  - invalid node values
  - invalid multiple nodes
  - check for correct parantheses
  - check "empty" action calls


##### Context menu:

- Move label to language file (creates entry in strings.po using the first free id and replaces selected text with $LOCALIZE[foo])
- Go to Kodi online wiki (opens corresponding online help page, only for control types atm)
- Preview skin image


##### Misc:

- Auto-check skin file on saving
- SkinCheck can also be used from command line with "python script.py PATH_TO_ADDON"
  - requires Python 3.3 interpreter
- Build skin with texturepacker from command palette
- Jump-to-Addon command


##### Remote Actions

- Quick access to common ADB commands:
  - set remote IP
  - connect to remote
  - push add-on to remote
  - pull log from remote
  - clear temp folder on remote
  - pull screenshot from remote
  - reboot remote

___

**Note:** *Sublime Text 2 is not supported.  Also, KodiDevKit takes advantage of certain features of ST3 that have bugs in earlier ST3 releases or were implemented during betas.  For the best experience, use the latest ST3 dev build. Minimum required version is build 3084.*

Available on PackageControl: https://packagecontrol.io/packages/KodiDevKit


*******************************************************************************************************************************************************

## Recommended File Editors:

[Notepad++](https://notepad-plus-plus.org/)
![notepad4ever](https://user-images.githubusercontent.com/17692472/211709530-e2a74d40-6ae3-4849-9415-c10b41e5aad3.png)

[SBT or Sublime Text](https://www.sublimetext.com/)
![og-full](https://user-images.githubusercontent.com/17692472/211709453-e90713e1-15fc-4f0b-b3d5-e86e24daf949.jpg)

*******************************************************************************************************************************************************

### [How to Run Multiple Kodi "Builds" Video](https://www.youtube.com/watch?v=7xivK4kaM58)
 This will allow you to run different builds that have different files installed on the same installation version.

*******************************************************************************************************************************************************

### Kodi in Portable Mode *Only works in Windows
This will allow you to run Kodi in multiple different versions on the same machine.

More information can be found about this here [Portable Mode](https://kodi.wiki/view/Portable_mode), in the Kodi Wiki.



### If you have a requirement to run a different version of Kodi or multiple of the same version without removing your current installation, Kodi has the ability to run in portable mode.

### Follow these steps to install additional Kodi setups on the same computer.

    Download required version of Kodi and run the Installation
    During the installation process you will be prompted to specify the install location. 
    This must be changed from the default location offered.
    Install to a removable USB device, or another folder or hard drive on your computer where standard users have write permission 
        (e.g. not under Program Files)
    Once the Install has finished do not run Kodi until the remainder of these steps have been completed.
    Navigate to where you just installed Kodi and look for the file kodi.exe
    Create a shortcut to kodi.exe. Usually by right clicking on the kodi.exe file and selecting Send to then desktop (create shortcut)
    Right click on the newly created shortcut and select Properties. In Target:, 
    Add the switch ` -p` after kodi.exe. NOTICE the space before the `-`. 
        e.g. `"E:\Kodi\kodi.exe" -p` and save the change (see image)

    Go to your start menu and locate the newly created entry for your portable install (it will be under new name you gave the install). 
    Right click on the Kodi shortcut there (do not run it!), select properties and make the same -p change as above. 
    (Note: In some cases an entry may not be created here.)
    If you intend to only use the shortcut created in the previous step, this step can be skipped.
    [[1]](https://kodi.wiki/view/Portable_mode#cite_note-1)
    Start Kodi (via either the shortcut or the newly modified start menu entry). 
    This will create a portable_data folder within the portable installation folder. 
    This folder is the equivelant of the [Kodi data folder](https://kodi.wiki/view/Kodi_data_folder) created in standard installations.

**Note:** _It is this shortcut that enables Portable Mode. If you create another shortcut and fail to add the -p switch, or start this portable version of Kodi in another manner, then the standard userdata folder will be created which may overwrite your existing installation of Kodi._

![Portable01](https://user-images.githubusercontent.com/17692472/211708494-2bdf9004-d4d9-49df-ab99-bc3632ac6f8c.jpg)


Location of [Kodi data folder](https://kodi.wiki/view/Kodi_data_folder)
    When using Portable Mode, the location of the [Kodi data folder](https://kodi.wiki/view/Kodi_data_folder) is moved into the portable installation folder and named portable_data
    Using the image example, the Kodi data folder will be located in E:\Kodi v18\portable_data


*******************************************************************************************************************************************************

https://kodi.wiki/view/Basic_playlists#Queue_Method

Queue Method

While browsing your library, you have the ability to queue items for playback. These items are added to a temporary playlist.

This temporary playlist can be accessed from the [Sideblade menu](https://kodi.wiki/view/Basic_controls#Sideblade_Menu) and can be further edited and saved as a Basic playlist.

Using this method, Basic Playlists can be created for Music and Videos from either the files or library structure.


![1600px-Music-Playlist04](https://user-images.githubusercontent.com/17692472/217442820-fee9d6ec-34ac-4346-82e1-db36373ae2df.jpg)  Browse your library or browse your folder structure


![1600px-Music-Playlist05](https://user-images.githubusercontent.com/17692472/217442875-9459fd88-c0e9-43b1-9076-d77b1a267b0b.jpg)  Select Go to playlist from the left sideblade menu


![1600px-Music-Playlist06](https://user-images.githubusercontent.com/17692472/217442930-f1fd0219-2479-4c09-834f-40ef7e1438cd.jpg)  The playlist view. Note the combined Movies and Episodes.

Adding Items
    Highlight the item to be added then using one of the following two methods

        Press Q on your keyboard, or
        From the [Context Menu](https://kodi.wiki/view/Basic_controls#Context_Menu) select Queue item

    Repeat as necessary and all items will be added to the temporary playlist.

Accessing the Playlist
    From the [Sideblade menu](https://kodi.wiki/view/Basic_controls#Sideblade_Menu) select Go to playlist
    Once you enter the playlist, the options for editing and saving are similar to the Playlist Editor detailed above.