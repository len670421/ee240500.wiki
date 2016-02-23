# Lab1 Preview Report 
### Topics
* Introduce Booting process of an embedded system board
* Introduce OS kernel and file system

### Introduce Booting process of an embedded system board
* **Introduction**  
首先，我們要先安裝Kermit(一種用於計算機資料交換傳輸的協議，亦即一種一致交換格式)。
再來，在板子Nitrogen6X上安裝 U boot(bootloader(啟動程式)的一種，常用於嵌入式系統)，
進而去改寫或讀取板子的Flash記憶體。
* **Related parts of our lab**  
在這堂課中，我們需要先裝設一些軟體去啟動板子。  
* **Questions about the topic or our lab**
為甚麼是選擇 U boot 而不是其他的 bootloader 來操作?   

### Introduce OS kernel and file system
* **Introduction**  
OS kernel是一個計算機程式，用來管理輸入/輸出從請求的軟體，並將其轉換為數據處理的指令中央處理單元和其他電子元件的計算機。OS kernel是現代計算機的一個基本組成部分的操作系統。
file system則是用來管理一個系統所有資料的儲存與讀取。少了他，所有資料將變成一團無法分割與判斷的資料團。
* **Related parts of our lab**  
在本實驗步驟1.4中，我們將從SD卡上讀取kernal 和 rootf file system,並以前幾步驟安裝的 U boot開啟。
* **Questions about the topic or our lab**
一般除了透過SD卡,還有哪些方法安裝kernal 和 rootf file system呢?

  