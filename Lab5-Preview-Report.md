### Topics
* Accelerometers
* Web framework like ruby on rails, django, etc. 

### Accelerometers
* **Introduction**  

    Accelerometers是用來測量加速度的裝置，相對於遠距離的感應測量裝置，Accelerometers的測量主要是根據儀器的自身運動來得到最後的觀測數據。其應用包刮用於現代汽車的安全氣囊系統上，藉由偵測碰撞發生時車輛突然的減速度，作為是否要啟動安全氣囊的依據。除此之外，最近也有研究認為Accelerometers也可以運用在定位方面，藉由它檢測到的資料數據來判斷所在的正確位置。

* **Related parts of our lab**  

    這個lab使用三軸Accelerometers來獲取外界的數據。過程包括因為之後我們需要使用到html的檔案，因此我們必須先在板子上安裝httpd server。接下來這是用板子連接Accelerometers，然後藉由板子來讀取Accelerometers的資料，包括x、y、z軸的加速資料以及對於z軸的傾斜角度等等。除此之外，這個lab也介紹了如何使用瀏覽器來觀測Accelerometers所收集到的數據。

* **Questions about the topic or our lab**

    目前沒有問題。

### Web framework like ruby on rails, django, etc.
* **Introduction**  
   
    Web framework是一種電腦軟體框架，用來支援動態網站、網路應用程式及網路服務的開發。這種框架的特色是它有助於減輕網頁開發時共通性活動的工作負荷，像是許多框架提供資料庫存取介面、標準樣板以及會話管理等等，因此可以提升程式碼的可再使用性。接下來簡單介紹Ruby on Rails以及Django:
    
    * Ruby on Rails是一種結合Ruby語言與Rails平台的一種網頁程式語言，Ruby語言以自然、簡潔、快速著稱，全面支援物件導向的程式設計，而Rails則是Ruby廣泛應用方式之一，在Rails平台上設計出一套獨特的MVC開發架構，採取Model、View和Control分離的開發方式，不但減少了開發中的問題，更簡化了許多繁複的動作。

    * Django是一個開放原始碼的Web應用框架，由Python寫成。採用了MVC的軟體設計模式，即Model、View和Control。其主要的特色就是可以使得開發複雜的、資料庫驅動的網站變得簡單。

    其中上文提到的MVC是軟體工程中的一種軟體架構模式，把軟體系統分為三個基本部分：模型（Model）、視圖（View）和控制器（Controller）。

    * Model用於封裝與應用程式的業務邏輯相關的資料。
    * View可以使得實作資料有目的的被顯示。
    * Controller可以到到不同層面間的組織作用，用於控制應用程式的流程。



* **Related parts of our lab**  

    這個lab我們使用了kl25_sensors.c這個程式來擷取accelerometers所偵測到的資料，並且使用sensors-RGraph.html這個javascript來顯示出動態的圖表。過程包括下載一個資料夾(包含kl25_sensors.c、sensors-RGraph.html以及用來顯示圖表的library)，接著重新compile kernel然後用這個新的kernel去幫板子開機，然後就可以連接accelerometers與板子，並且cross-compile kl25_sensors.c到板子上，如此只要執行kl25_sensors.c，就可以看到accelerometers所偵測到的資料了。而要將accelerometers所偵測到的資料以圖表的方式顯示出來則是要藉由Firefox伺服器來開啟URL，這個時候就需要靠sensors-RGraph.html來載入圖表資料，在這之前必須先在板子上安裝httpd server，因此我們應該要對Web Framework有所了解。

* **Questions about the topic or our lab**

    目前沒有問題。