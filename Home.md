### The Forgotten Server Wiki

**[Tutorial](https://docs.otland.net/ots-guide/)**: Guide to setting up and maintaining an Open Tibia server
* [Running your first OT Server (Windows)](https://docs.otland.net/ots-guide/running-your-first-ot-server)
* [Running your first ubuntu linux OT](https://docs.otland.net/ots-guide/running-your-first-linux-web-and-otserver)
* [General purpose guide for the Lua scripting language](https://stigmax.gitbook.io/lua-guide/)

**[[Compiling]]**: Compile the source code into an executable file to run the server
* [[Any Linux or Mac OS X (with vcpkg, recommended)|Compiling-on-Linux-&-Mac-OS-X-(vcpkg)]]
* [[Windows (with vcpkg)|Compiling-on-Windows-(vcpkg)]]
* [[Windows (with TFS SDK - until 2018-06-16 / 335e373)|Compiling-on-Windows]]

**[[Using system packages]]**
* [[Arch Linux|Compiling-on-Arch-Linux]]
* [[CentOS|Compiling-on-CentOS]]
* [[Debian GNU/Linux|Compiling-on-Debian GNU-Linux]]
* [[Fedora|Compiling-on-Fedora]]
* [[FreeBSD|Compiling-on-FreeBSD]]
* [[Gentoo|Compiling-on-Gentoo]]
* [[Mac OS X|Compiling-on-Mac-OS-X]]
* [[Ubuntu|Compiling-on-Ubuntu]]

If your server crashes, you might want to [[compile debug binaries|Compiling-debug-binaries-in-cmake]] to retain symbols and figure out what happens behind a segmentation fault. 

**[Scripting](wiki/Script-Interface)**: The scripting interface in TFS is supported by the Lua language where you can customize the server with scripts.
* [[actions|Interface:Actions]]  
* [[chat channels|Interface:Chat Channel Events]]  
* [[creature scripts|Interface:Creature Events]]  
* [[global events|Interface:Global Events]]  
* [[monster|Interface:Monster Events]]  
* [[movements|Interface:Movements]]  
* [[NPC|Interface:NPCs]]  
* [[raids|Interface:Raids]]  
* [[talk actions|Interface:Talkactions]]  
* [[weapons|Interface:Weapons]]  
The scripting system is also supercharged with our [[Revscriptsys|Revscriptsys]] system. Which is like a mod file where you can use the above interfaces without registering the files through XML. You can also bundle multiple interfaces together into one file. 

**Changelogs**: 
* [[1.4|Changelog-1.4]]  
* [[1.3|Changelog-1.3]]  
* [[1.2|Changelog-1.2]]  
* [[1.1|Changelog-1.1]]  
* [[1.0|Changelog-1.0]]  

**[[Roadmap for future versions|Roadmap]]**