###  Topics
* 	Booting process of an embedded system board
* 	OS kernel and file system

###  Booting process of an embedded system board
* 	**Introduction**
        
    這個實驗講了兩種Nitrogen6X不同的開機方式。首先需要安裝kermit。這是用來負責軟體series和network之間的連結。接著則需要安裝和更新U-boot到 Nitrogen6X上，這個過程需要先使用一個 imx_usb_loader的工具，讓板子上執行U-boot，用這個U-boot從SD卡讀寫U-boot binary到Flash裡。再來則將所需的檔案下載到 SD卡上，在執行這個過程需前先將 SD卡分割成適當的區域。然後就可以將 SD卡裝回板子上，轉換成新的U-boot。接下來就可以安裝TFTP server和連結U-boot的網路了。之後我們將所需的檔案下載和解壓縮到 SD卡裡，這個過程需要事先將 SD卡分割成適當的區域，包括kernel和rootfs的區域，然後將檔案放到相對應的區域。接著則將 SD卡插回板子上，在按下 reset鍵，看看板子是否可以成功開機。而最後就可以設定板子的IP和gateway以及check是否連線成功了。而第二種方法則是用TFTP server去下載kernel和rootfs，然後用這個去開機。其步驟包括下載一些到板子的DRAM裡，然後再去做連線。

* 	**Related parts of our lab**

    因為在之後的實驗都需要用到Nitrogen6X，因此如何將Linux嵌入Nitrogen6X是我們應該要有的最重要的基本功。

* 	**Questions about the topic or our lab**

    除了這個lab的開機方法之外，還有其他的方法嗎?這些方法又有什麼共同或是差異之處?

### OS kernel and file system
* 	**Introduction**

    **OS kernel**為作業系統的核心，用來管理硬體資源或是驅動一些程式等等。這有點像人的大腦，因此它是整個系統的核心之處。 
    
    **file system**則是負責控制檔案資料或是一些程式的存取等等。有了file system可以使得我們在尋找一些檔案資料時變得更容易。


* 	**Related parts of our lab**

    因為我們之後的實驗都需要用到這塊板子，因此了解這個技巧可以幫助我們學會如何操控這塊板子。

* 	**Questions about the topic or our lab**

    kernel和file system它背後的基本架構是什麼?它們之間的關係又是如何?