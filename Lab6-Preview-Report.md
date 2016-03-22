### Topics
* Root file system build tools 

### Root file system build tools
* **Introduction**  

    一個 file sysytem是每一種系統皆必須有的，包括嵌入式系統。只不過嵌入式系統的存取空間有限，無法建立太大的file sysytem，因此如何建立精簡的 file sysytem是非常重要的。然而建立file sysytem是非常繁瑣的，所以這就是為什麼我們要使用file system building tool的原因了。它可以幫助我們自動的下載、配置、編譯和安裝所有的組件，也因此簡化了整個建置過程。

  *  Yocto由Linux基金會於2010年推出，這個project的目標在於創造出可以提供嵌入式linux發行版的軟體工具，以改善軟體發展流程。它提供跨平台工具以及建置流程，因此有利於快速的開發Linux嵌入式系統。

 
* **Related parts of our lab**  

    在這個lab當中，我們要使用Yocto來建構一個新的root file system。過程首先須使用git來取得source code，接著建置image，這需要花很長的一段時間。等到完成之後，就可以取得Yocto-built images，接著準備新的kernal(使得我們可以藉由tftpboot使用kernal)和 rootfs (將/mnt/rfs連上新的rootfs)，並且加入一些套件(ex:ssh)。等到所有的步驟都完成之後就可以連上板子測試我們新的root file system了。

* **Questions about the topic or our lab**

    不太清楚git和repo是什麼?
