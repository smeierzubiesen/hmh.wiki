# Initial Setup
> DRAFT

This requires a few things.

 - Get yourself the latest version of GNU Emacs and unpack it somewhere easy to remember.

 - [Optional] Make a directory somewhere, where your project is going to live.  
eg: In my case I have created a Github Directory within my "My Documents" Folder.

 - Checkout the source code into this directory, thus creating a sub-directory (*default*: /hmh)
 - Visit the misc/ directory to adapt a few [[scripts|edit-scripts]].
 - [Optional] Install Conemu and use the following tasks:  
`cmd.exe /k "%ConEmuBaseDir%\DevEnv.cmd"  -new_console:a`  
`git-cmd.exe --no-cd --command=usr/bin/bash.exe -l -i -cur_console:a -cur_console:d:C:\Users\smeierzubiesen\Documents\GitHub\hmh`