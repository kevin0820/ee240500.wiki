### Topics
* Cross-compiler tool chains 
* CMake 

### Cross-compiler tool chains
* **Introduction**  

    native toolchain是經常使用在GNU/Linux上的開發工具，這個toolchain可以在workstation上運作，只是對於嵌入式系統來說，受限於它的儲存空間、記憶體大小以及相對於workstation較慢的速度，使得native toolchain比較不會使用在嵌入式系統上，因此cross-compiler也就應運而生。cross-compiler就是可以在某個工作環境產生另一種工作環境可以執行的程式碼的編譯工具，也就是一個跨平台可以使用的編譯器，這種compiler的好處是因為它可以讓相同的程式在不同的環境下編譯，因此藉此可以讓整個編譯過程更有效率。

* **Related parts of our lab**  

    這個lab主要是為ARM安裝cross compiler，使得我們可以在板子上執行ARM的程式。首先安裝 ARM GCC和 g++，接著用lab1的 helloworld.c來進行測試，將 helloworld.c複製到指定地方，然後產生一個ARM executable和複製helloworld_arm到tftp's root folder，最後就可以連上板子，看看是否可以用板子cross-compile出helloworld_arm。
 
* **Questions about the topic or our lab**

   

### CMake
* **Introduction**  



* **Related parts of our lab**  



* **Questions about the topic or our lab**


 