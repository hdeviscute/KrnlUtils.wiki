# About KRNL Utils
<details>
<summary>Click Here</summary>
This project was NOT MADE BY ANY KRNL DEVELOPER

I created KRNL Utils to put some stuff that may be usefull for some people in KRNL, too i made it so that i can put KRNL for Linux inside of it and KRNL for MacOS
</details>

# Troubleshooting
<details>
<summary>Click Here</summary>
<details>
<summary>How to fix KRNL not starting</summary>
To fix this you need to install dotnet472 and vcrun2019 with winetricks

vcrun2019 can be easily installed by using the arguments "install vcrun"

dotnet472 can be easily installed by using the arguments "install dotnet"

to install both use "install dependencies"
</details>
<details>
<summary>How to fix stuck at correct key/Checking dependencies</summary>
If krnl is stuck at correct key/checking dependencies is recommended creating a new wineprefix
</details>
<details>
<summary>How to fix wrong wineprefix/Roblox not opened</summary>
This is probably because you used the wrong WINEPREFIX, just put the correct wineprefix name
</details>
</details>
# How to install
<details>
<summary>How to download</summary>

To download execute the next script

`cd $HOME && wget https://raw.githubusercontent.com/SimpIyDeveIoper/KrnlUtils/main/Installer.sh > /dev/null && sudo sh Installer.sh && sudo chmod +x /bin/krnlutils`

With that script executed you will be able to use the command `krnlutils` to open krnl utils

</details>
<details>
<summary>How to uninstall</summary>
Run 

`rm $HOME/Installer.sh && sudo rm /bin/krnlutils`
</details>
<details>

<summary>How to update</summary>
To update run the next script 

`sudo rm /etc/krnlutils.py && rm $HOME/Installer.sh && sudo rm /bin/krnlutils`

Then execute the download script again
</details>
<details>
<summary>How to run</summary>
See how to download

Too you need python3 to run this
</details>

# Support
<details>
<summary>Click Here</summary>
To get support is recommended to make an issue in the issues page or go to the official krnl server and go to the channel get-krnl-help
</details>

# Changelogs
Edited a lot rn too i made a better attacher and executer for console