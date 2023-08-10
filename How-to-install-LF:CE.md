# Installation of Source SDK Base 2013 Multiplayer and GitHub Desktop

***Note:*** To install the mod using LFCEDownloader please refer to [this][new_wiki] --> [New Tutorial][new_wiki]

***Note 2:*** People coming from EF2/TF2:I, yeah idk use this motherfucking wiki.


This is a very basic explanation on how to install LF:CE via Github Desktop (recommended) 

To start, first download and install Github Desktop from [here](https://desktop.github.com/) and also install [Source SDK 2013 MP](steam://install/243750) you can copy and paste "steam://install/243750" into a new tab to automatically start the install. THIS ALSO REQUIRES TF2 TO BE INSTALLED

----

Alternatively, you could install Source SDK Base 2013 Multiplayer (and Singleplayer) through Steam.

First, go to the "Library" tab, then click on "Games" with the down arrow to the right.

![Screenshot_select-area_20230707163214](https://github.com/Lambdagon/tf_coop_lambda/assets/102203580/49ddb2d3-ca30-4db2-8f2f-383e15ef622a)
 
Secondly, check the "Tools" category

![Screenshot_select-area_20230707163613](https://github.com/Lambdagon/tf_coop_lambda/assets/102203580/b753d395-b822-41d5-bf6b-dea93efc41d4)

Then, scroll down till you see Source SDK Base 2013 Multiplayer

![Screenshot_select-area_20230707164052](https://github.com/Lambdagon/tf_coop_lambda/assets/102203580/32eea4c1-83b6-4cfb-8f9d-92acb5346a7a)

The "Source SDK Base 2013 Singleplayer" one is the Singleplayer version of Source SDK Base 2013 and is only used for Singleplayer mods.
LF:CE and LFE are multiplayer mods, so we pick Source SDK Base 2013 Multiplayer.

Once, your at its page click on the "Install" button. Make sure you have enough space for it.

![Screenshot_select-area_20230707164551](https://github.com/Lambdagon/tf_coop_lambda/assets/102203580/5f4c2c03-8c6c-4b0f-b9f7-555bcda943bb)

When your at the Install window, check or uncheck some of them if you want or don't want a shortcut to the game/tool, then select which drive you want to install the game/tool.

![Screenshot_select-area_20230707164921](https://github.com/Lambdagon/tf_coop_lambda/assets/102203580/a23778de-4b8d-4543-a861-22c586b0e617)


Don't worry, it might also work when your "sourcemods" directory, the Team Fortress 2 game directory and the Source SDK 2013 Multiplayer game directory are on the seperate drive.

Once finished, run Source SDK Base 2013 Multiplayer at once then set your settings to your likings.

(sorry no screenshot)

----

# Installation of the mod
Once GitHub Desktop is installed and make sure you are signed in to your GitHub account. If you do not have an account create one.

Next, go to [the repository](https://github.com/Lambdagon/tf_coop_lambda) and click on the "<> Code" button, then click "Open with Github Desktop"

![image](https://github.com/Lambdagon/tf_coop_lambda/assets/76018445/8620bea5-3258-4dc3-a965-e91c219df6da)

If it is done correctly Github Desktop will open and ask where to clone. set the "Local Path" to "C:\Program Files (x86)\Steam\steamapps\sourcemods\tf_coop_lambda" then click "clone"

![image](https://github.com/Lambdagon/tf_coop_lambda/assets/76018445/236febb7-c6e8-4a19-99f1-967115bc47f4)

Restart Steam then check your library for "Lambda Fortress: Community Edition"

# Install the mod with Git
This part give a basic explanation on how to install the mod with Git (the command line tool)
( WAIT BEFORE YOU PROCEED YOU MUST DO THIS STEP!!!! )

Install Git to your Windows Machine. https://git-scm.com/download/win

----

First, open your terminal in my case its Windows Terminal.

![image](https://github.com/Lambdagon/tf_coop_lambda/assets/102203580/7e6cf8aa-1d00-4a65-b3e5-18523bdbeb54)

If you use a Linux Distribution, you can use GNOME Terminal on pre-installed GNOME DE distro, Konsole on pre-installed KDE Plasma distro, Deepin Terminal on deepin and some distros that can install Deepin Desktop Environment and others.

Make sure to install git with "sudo apt / apt-get install git", "sudo pacman -S git", "sudo dnf install git" and pretty much what package manager your using.


Next, change your terminal's directory to the Steam sourcemods path.

Windows: C:\Program Files (x86)\Steam\steamapps\sourcemods
Linux: ./home/user/.local/Steam/steamapps/sourcemods
Mac: idk

Mine is installed on the D:\ drive meaning its installed on a seperate drive.

![image](https://github.com/Lambdagon/tf_coop_lambda/assets/102203580/237679ee-dc7d-4f3b-ba9d-ab7568ea3a69)

Then, type "**git clone https://github.com/Lambdagon/tf_coop_lambda**"

![image](https://github.com/Lambdagon/tf_coop_lambda/assets/102203580/cc778410-4142-40a8-9ec8-bc5eb59391cb)

Wait for the process to finish.

![image](https://github.com/Lambdagon/tf_coop_lambda/assets/102203580/bc46fbbf-03e7-4688-a978-62bec8bd82b3)

When the process is finished, git will exit and returns to the terminal process (ex. cmd, powershell, bash, zsh & sh)

![image](https://github.com/Lambdagon/tf_coop_lambda/assets/102203580/9ec93932-534b-4300-bb05-8626d71e8579)

All files will be successfully downloaded, restart Steam then the mod will appear on the library.

![image](https://github.com/Lambdagon/tf_coop_lambda/assets/102203580/ae6da9ae-3de2-4a44-b95f-bb02a27f2f0c)

![image](https://github.com/Lambdagon/tf_coop_lambda/assets/102203580/383f76ae-3e29-4976-8e64-94702cea7da5)

Click the "Play" button and have fun!

(last edited: August 10, 2023)

[new_wiki]: https://github.com/Lambdagon/tf_coop_lambda/wiki/How-to-install-LF:CE-(New)
