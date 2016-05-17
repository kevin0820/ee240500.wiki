### Topics
* Short range and low power wireless protocols 
* AT commands 

### Short range and low power wireless protocols
* **Introduction**  

    ZigBee是一種短距離低功耗的無線通訊協定，最早係由美國Honeywell公司所提出，於1998年開始構思與發展，推出一種能夠自我組網的無線點對點網路標準，其所成立的ZigBee Alliance商業組織，於2001年向電機電子工程師學會提案納入IEEE 802.15.4標準規範之中，並於2005年正式發布ZigBee 1.0的工業規範，自此ZigBee漸漸成為各業界共通的低速短距無線通訊技術之一。其優點包括低耗電、低成本、低複雜度、安裝快速、、安全，可支援大量網路節點等等。

* **Related parts of our lab**  

   在這次的lab當中，我們要學習如何用ZigBee在device之間的進行通訊，如此一來，我們不需要使用實體的線也可以和其它的device傳遞訊息。
 
* **Questions about the topic or our lab**

    目前沒有問題。
 

### AT commands
* **Introduction**  

    AT commands的中譯為海斯命令集。原本是為了海斯智慧300數據機而開發的一種命令語言。這些命令集是由許多短的字串所組成長的命令，用於代表撥號、掛號以及改變通訊參數的動作。大部分的數據機都跟隨著海斯命令集所制定的規則。而AT commands大致上可以被區分為四個群組，分別是:
    1.	基本指令集：一個大寫字元跟著一個數值，例如：M1。
    2.	延伸指令集：一個"&"以及一個大寫字元跟著一個數值，這是基本指令集的延伸，例如：&M1。
    3.	特殊指令集：通常用一個倒斜線（"\"）或一個百分比符號（"%"）；這很廣泛使用在數據機製造廠商。
    4.	暫存器指令集：Sr＝n，其中r代表的是暫存器的編號，而n則是代表要指定給暫存器的數值。


* **Related parts of our lab**  

    在這次的lab當中，我們要使用AT commands來設定與配置Xbee的一些內容，並且熟悉它的一些基本操作。

* **Questions about the topic or our lab**

    還是不太清楚AT commands如何運用。
   