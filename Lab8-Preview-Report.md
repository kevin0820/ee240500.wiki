### Topics
* Linux device driver 
* GPIO and I2C 

### Linux device driver
* **Introduction**  

    device driver(裝置驅動程式)，是一個允許高階電腦軟體與硬體互動的程式。這種程式建立了一個硬體與硬體之間或是硬體與軟體之間溝通的介面，並經由主機板上的匯流排或其它溝通子系統與硬體形成連接的機制，如此一來也使得硬體裝置間的資料交換不再是個不可能的任務。

    * Linux device driver大致上可以分為三種類型，分別是「character device」、「block device」以及「network device」。
          1. character device為字元設備，其主要以一連串的字元來傳送資料，例如鍵盤、滑鼠等等。
          2. block device為區塊設備，是可以用來隨機存取的資料設備，例如CD-ROM等等。
          3. network device則是網路設備，其使用網路這個媒介來傳送data。

* **Related parts of our lab**  

    這次的lab我們會使用到scull driver，包括在PC上compile scull driver以及在Nitrogen6X板子上測試driver。而scull driver為character device，其作用為讓使用者可以把一塊記憶區當成字元裝置來使用，也就是他所驅動的目標裝置是一塊記憶區。除此之外，它也不需依賴任何的特殊硬體，也就是說它只要有linux平台就可以編譯和執行了。

* **Questions about the topic or our lab**

    目前沒有問題。 

### GPIO and I2C
* **Introduction**  

    * GPIO，通用型之輸入輸出（General Purpose I/O）的簡稱，顧名思義就是透過I/O腳來執行訊號的輸入或輸出，一般來說，I/O腳的定義都是數位的，也就是只有0與1兩種狀態。其接腳可以讓使用者由程式自由控制使用，PIN腳依現實考量可作為通用輸入（GPI）、通用輸出（GPO）或是通用輸入與輸出（GPIO）。
    * I2C（Inter-Integrated Circuit）是一種串列通訊匯流排，由飛利浦公司在1980年代為了讓主機板、嵌入式系統或手機可以用來連接低速週邊裝置而研發發展。
 
* **Related parts of our lab**  

    這次的lab我們學習了Nitrogen6X板子上的GPIO用法，包括如何設定GPIO的I/O direction以及如何連接button和LED，以此來測試GPIO的I/O。 

* **Questions about the topic or our lab**

    目前沒有問題。

