# Table of Contents

- [Programs-to-Install](#Programs-to-Install)
  * [Scoop](#Scoop)
- [Visual-Studio-Code-Setup](#Visual-Studio-Code-Setup)
  * [Extensions](#Extensions)
  * [Repository-cloning](#Repository-cloning)
  * [Guide-folder-setup-and-building](#Guide-folder-setup-and-building)

<!-- toc -->

# Programs-to-Install
 
## Scoop

**In order to make installing the dependencies easy, [Scoop](https://scoop.sh/) will be used to acquire cmake.**

**Head on to [scoop.sh](https://scoop.sh/) and navigate to the bottom of the page where install instructions for scoop are located:**   
<img src="https://i.imgur.com/ojAYsNx.gif" alt="scoop-page" width="700">

**Open up powershell:**   
![Powershell start](https://i.imgur.com/iOH3crx.png)
![scoop install command](https://i.imgur.com/TnpNXtK.gif)

**Now use scoop to install cmake, ninja, and vulkan:**   
<img src="https://i.imgur.com/sYr6kol.png" alt="scoop cmake and ninja" width="1000">   
![img](https://i.imgur.com/bfW6S0C.png)
**IMPORTANT: Scoop does not setup the VULKAN_SDK enviornmental path, use the following command in powershell to specify it:**   
For User:   
`[Environment]::SetEnvironmentVariable("VULKAN_SDK", "$env:USERPROFILE/scoop/apps/vulkan/current/", "User")`
For System (All users):   
`[Environment]::SetEnvironmentVariable("VULKAN_SDK", "$env:USERPROFILE/scoop/apps/vulkan/current/", "Machine")`
![img](https://i.imgur.com/BqGLDQX.png)
**You should now have a os level environment variable set:**   
![img](https://i.imgur.com/a43m2Jt.png)

**For visual studio go to [code.visualstudio.com](https://code.visualstudio.com/) and download/install the latest stable build, or use scoop:**   
![scoopbuckets](https://i.imgur.com/Jy76erf.png)
![scoop vscode](https://i.imgur.com/mrxT8mh.png)

# Visual-Studio-Code-Setup

## Extensions

**Open visual studio code and navigate to the extensions view:**   
![img](https://i.imgur.com/YZ1l7Bo.png)  
[Gif](https://i.imgur.com/S9O15A0.gif)

**Add the following cmake extensions:**   
![cmake extensions](https://i.imgur.com/3OfsB5B.png)   
[Gif](https://i.imgur.com/4wflypY.gif)

**If you want to use git from vs code, add the following extension:**   
![vscode git](https://i.imgur.com/bB3VD8E.gif)

**A C/C++ compiler will be needed:**   
![img](https://i.imgur.com/Ou1mOuj.png)

## Repository-cloning

**Clone the vaulted thermals repository (https://github.com/Ed94/VaultedThermals) within vs code.**   
![img clone](https://i.imgur.com/JDtyDvu.png)   
![img](https://i.imgur.com/rJOVLZ6.png)

**Open the folder to the repository:**  
![img](https://i.imgur.com/CJW5f0A.png)   
![img](https://i.imgur.com/3o39KrY.png)   

**We also need to initialize the submodules (cloning the repo does not clone them):**    
![img](https://i.imgur.com/G7WGAVV.png)   

[Gif](https://i.imgur.com/88qDJsu.gif)

## Guide-folder-setup-and-building

**From here go to the guides folder by pressing file->open folder:**   
![img](https://i.imgur.com/qGWQUmJ.png)   
![img](https://i.imgur.com/enEYbK7.png)   

**Don't forget to allow configuration:**  
![img](https://i.imgur.com/8I5vEx8.png)   
[Gif](https://i.imgur.com/4VWdJr2.gif)

**Set your build target, and then build:**   
![img](https://i.imgur.com/lVkp74H.png)   
![img](https://i.imgur.com/HP9hqXg.png)   
![img](https://i.imgur.com/SyAQK7f.png)   
[Gif](https://i.imgur.com/Xua4T54.gif)

**Your good to go! Select your executable and run!:**   
![img](https://i.imgur.com/yPxqDU3.png)   
![img](https://i.imgur.com/vrnXfg5.png)   
![Done!](https://i.imgur.com/jtq1B10.gif)