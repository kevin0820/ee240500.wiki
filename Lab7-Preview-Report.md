### Topics
* Source code debugger 
* System emulator (e.g., QEMU) 

### Source code debugger
* **Introduction**  

    Debugger，指的是一種用於偵錯其它程式的電腦程式工具。Debugger能夠讓程式碼在指令組模擬器（ISS）中檢查code的執行運行狀況，藉此以便程式開發者除錯。因此當開發的進度遇到瓶頸或找不出哪裡有問題的時候，這項技術對於程式的開發絕對是一大助益。以下介紹GDB這個debugger:

    * GDB(GNU Debugger縮寫)，是GNU軟體系統中的標準debugger，其具備有各種偵錯功能，能針對電腦程式的執行進行追蹤與警告，使得使用GDB的除錯人員可以檢視及修改程式的內部變數值。除此之外，GDB也具有遠端偵測功能，此種模式多半是在為嵌入式系統進行偵錯時使用。所謂遠端操作指的是GDB在一部機器內執行，而要進行偵錯的程式則是在另一部機器上執行，接著欲偵錯的機器上會再加裝一個名為「Stub」的小程式，該程式能夠與另一端的GDB程式溝通，溝通的路徑可以是兩部機器間的串接式接線（Serial Cable），也可以是支援TCP/IP協定傳輸的各種網路，在TCP/IP網路及協定上再加搭傳輸GDB專有的除錯操作用通訊協定，如此便能進行遠端偵錯。

 
* **Related parts of our lab**  

    這個lab使用GDB於PC上對程式(helloworld.c)進行debug。其步驟包括安裝GDB以及compile和run helloworld.c，檢視其是否可以運作，接著則在GDB上執行一連串的commands進行debug，包含可以設置breakpoint(br)或是顯示出變數的值(p)等等。詳細內容如教學網頁上所示。
 
* **Questions about the topic or our lab**

    目前沒有問題。
  

### System emulator (e.g., QEMU)
* **Introduction**  



* **Related parts of our lab**  



* **Questions about the topic or our lab**


    