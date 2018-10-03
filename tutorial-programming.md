# Programming Environments, Version Control, and Unix

To start, make sure [Rasware] is installed and configured on Linux or OSX.

If you're on a Windows system, you can [dual boot Linux](https://itsfoss.com/guide-install-linux-mint-16-dual-boot-windows/), run a [Linux VM](https://itsfoss.com/install-linux-in-virtualbox/), or install the [Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/install-win10).

## Unix
The Unix terminal extremely powerful (not to be confused with windows' CMD, which is absolute garbage). Since OSX is Unix-based, these commands will also work on OSX.
- ```ls```: list current directory
- ```cd "folder"```: Change directory to a target folder. If the folder starts with '/', then the folder to switch to is an absolute filepath relative to the root folder of the machine. Otherwise, the folder is relative to the current folder.
- ```cd ..```: Change to the parent directory of the current working directory.
- ```mkdir "folder"```: create a new folder
- ```rm "file"```: Remove a file
- ```rmdir "directory"```: Remove a directory
- ```rm -r "file"```: Remove a file or directory recursively - removes all contents of the file

## Text Editors
In order to write code, check out a text editor, such as (in order of difficulty):
- [Sublime Text](https://www.sublimetext.com/) - Has point-and-click operation. This is my personal recommendation since it has a python API and a large collection of plugins that can add the extensive keyboard shortcuts used by more sophisticated editors (sublime-emacs)
- Emacs (```sudo apt-get install emacs```)
- Vi/Vim (```sudo apt-get install vim```; should come pre-installed on most distributions of Linux)

## Git/GitHub

