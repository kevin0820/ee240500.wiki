### Topics
* Network file systems 

### Network file systems 
* **Introduction**  
 
    Network File System他最大的功能就是可以讓不同的機器、不同的作業系統，藉由網路分享彼此個別的檔案，因此它就像是一個檔案伺服器一樣。這個伺服器可以讓我們將遠端NFS伺服器所分享的directory，掛載到本地端的機器當中，使得遠端主機的directory，就好像自己磁碟的一個分割槽一樣。因此只要權限對了、足夠了，我們就可以看到NFS伺服器所分享的directory裡面的資料，而且也可以執行複製、移動等等磁碟或是檔案相關的指令。
 
* **Related parts of our lab**  

    這個lab我們首先要安裝一個NFS的伺服器，然後使用NFS上的directory來當作是Nitrogen6X的root file system，接著用這個rootfs去做開機的動作。
 
* **Questions about the topic or our lab**

    目前沒有問題。
