### Topics
* Cross-compiler tool chains 
* CMake 

### Cross-compiler tool chains
* **Introduction**  

    native toolchain是經常使用在GNU/Linux上的開發工具，這個toolchain可以在workstation上運作，只是對於嵌入式系統來說，受限於它的儲存空間、記憶體大小以及相對於workstation較慢的速度，使得native toolchain比較不會使用在嵌入式系統上，因此cross-compiler也就應運而生。cross-compiler就是可以在某個工作環境產生另一種工作環境可以執行的程式碼的編譯工具，也就是一個跨平台可以使用的編譯器，這種compiler的好處是因為它可以讓相同的程式在不同的環境下編譯，因此藉此可以讓整個編譯過程更有效率。

* **Related parts of our lab**  

    這個lab主要是為ARM安裝cross compiler，使得我們可以在板子上執行ARM的程式。首先安裝 ARM GCC和 g++，接著用lab1的 helloworld.c來進行測試，將 helloworld.c複製到指定地方，然後產生一個ARM executable和複製helloworld_arm到tftp's root folder，最後就可以連上板子，看看是否可以用板子cross-compile出helloworld_arm。
 
* **Questions about the topic or our lab**

    $PRJROOT和$PRJSRC的用意是什麼?

### CMake
* **Introduction**  

    CMake(cross platform make的縮寫)是一個跨平台自動化的建構系統。他並不直接建構出終端的軟體，而是依照平台和編譯器所產生的標準建構檔，然後再依照一般的建置方式使用。而可以支援多種不同的平台與編譯器則是它的重要特色。

* **Related parts of our lab**  

    這個lab我們要做一個新的root file system，使它包含 OpenCV，並將這個新的file system放到板子上執行。而我們即是用CMake將 OpenCV設置成auto cross-compile。

* **Questions about the topic or our lab**

    目前沒有問題。
 