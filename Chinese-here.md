##如何執行長期CAMx個案之模擬
[CAMx](http://www.camx.com/) 是一常用的光化模式，應用在中尺度~區域尺度空氣品質的模擬。不論是[法規](http://ivy5.epa.gov.tw/epalaw/search/LordiDispFull.aspx?ltype=04&lname=1860)或學術上，常常需要執行全年的模式模擬工作，此處將執行過程所需的前處理與後處理程式、繪圖程式(應用[GrADS](http://cola.gmu.edu/grads/)軟體)、批次檔、設定檔等等，予以彙整編輯加以說明，任何意見及疑問可以與 sinotec2@gmail.com聯繫。

## 目錄 
*     執行系統檔案架構   
*     [輸入檔之預備](https://github.com/sinotec2/camxruns/wiki/Input-files-preparations)
*     [執行批次檔](https://github.com/sinotec2/camxruns/wiki/Running-scripts)    
*     [GrADS圖檔之製作](https://github.com/sinotec2/camxruns/wiki/GrADS-diagrams-of-camxruns)    
*     [結果範例](https://github.com/sinotec2/camxruns/wiki#resultant-graphs-diagrams-and-tables)    

###執行系統檔案架構    
雖然很多檔案本身具有年代的標記，但背景排放檔案的時間解析度顯然無法配合，無法有每一年(月)的檔案，因此執行系統架構乃以年度區分，其下按照IO資料的內容分列於各目錄，看起來如下：    
> emis/   \<- 地面源檔案，與當地污染源有關檔案，此處主要依據[REAS](https://www.nies.go.jp/REAS/)及[TEDS資料庫](http://teds.epa.gov.tw/new_main2-0-1.htm)    
> ICBC/   \<- 初始及邊界條件，應用[Mozart4模式](https://www2.acom.ucar.edu/gcm/mozart)輸出成果    
> input/  \<- 化學參數，均為[CAMx網站](http://www.camx.com/) 提供的內設值。    
> met/    \<- 逐月氣象條件，此處為MM5全年逐月模擬結果轉接而來(mmMM/YYMMdD.??)    
> output/ -> 逐月模擬結果(./conMM/YYMM_ROOT)    
> ptse/   \<- 點污染源排放檔案，依據[TEDS資料庫](http://teds.epa.gov.tw/new_main2-0-1.htm)    
> toms/   \<- [臭氧垂直柱數據資料](http://www.nasa.gov/mission_pages/aura/spacecraft/omi.html)    
> tuv/    \<- tuv光學參數    

檔案系統命名方式，YY為2碼年代、MM為2碼月份01~12、D為模擬範圍層數(台灣為中心1~4層)、ROOT則為個案名稱，應用在排放量與結果檔案之命名。按月份存取的原因，主要是因為[法規](http://ivy5.epa.gov.tw/epalaw/search/LordiDispFull.aspx?ltype=04&lname=1860)要求之最低模擬時間期程，以及成果展現均以月為期程。outputs目錄下除con01~con12為結果產出檔案存放位置之外，還有各季及全年目錄，以方便進行各季及全年結果處理作業:    
> Annual/    
> Autumn/    
> con01/    
> con02/    
...    
> con12/    
> Spring/    
> Summer/    
> Winter/    

各季目錄下以軟連結(soft-links)將季各月結果連結到目錄下、各季定義也是按照[模式規範](http://ivy5.epa.gov.tw/epalaw/search/LordiDispFull.aspx?ltype=04&lname=1860)，春季為MAM、夏季為JJA、秋季為SON、冬季為DJF。如果季節定義有別於此，可以自行增減。   

###結果範例
[Annual Mean of PM2.5 over Taiwan(avrg2grads result)](https://github.com/sinotec2/camxruns/blob/master/31DEC2009PM25_Hs.png)    
[Hourly pairs of observation and simulation O3 of Taiwan EPA stations(ovm2grads_scat result)](https://github.com/sinotec2/camxruns/blob/master/scat_OZN.png)