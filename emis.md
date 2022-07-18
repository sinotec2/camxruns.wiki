# 排放量準備相關程式
排放量原始資料庫在空間分布、時間變化、污染項目成分、以及檔案格式等等，都需要進一步處理。處理的原則詳參過去的報告，如[中興社研究報告](https://github.com/sinotec2/camxruns/wiki/emis/_edit#1%E6%9B%A0%E6%B0%B8%E9%8A%93%E7%8E%8B%E5%98%89%E5%BC%98%E9%99%B3%E6%80%A1%E4%BC%B62000)或[工業局報告](https://github.com/sinotec2/camxruns/wiki/emis/_edit#2%E7%B6%93%E6%BF%9F%E9%83%A8%E5%B7%A5%E6%A5%AD%E5%B1%802001)，此處乃針對程式與作業系統界面進一步介紹。    
## 一、	TEDS高空點源    
### (一)點源資料庫系統的轉換    
點源的處理相對較為單純，先將TEDS改成ASCII的TXT檔，再使用[pt-emis.f]()程式處理即可。其結果包括fortBE.14(CAMx的輸入檔)、GRNDPOIN.BIN地面點源([emteds.f](https://github.com/sinotec2/camxruns/wiki/emis#%E4%B8%89--emtedsf)的輸入檔之一)、PTSOURCE.BIN(基準排放量的暫存檔，可用以添加或減少污染源)，以及PT-CAMX.dat (SURFER貼圖用)。    
點源亦可以用到空污費排放量 ，目前只有S/N，其處理包括CEMS、檢測與係數法三者，有不同的時間變化頻率。目前尚未使用空污費VOCs排放量的程式。    
### (二)後處理及檢視軟體-SURFER    
目前除了計算過程可以使用SURFER製圖進行二維分布的檢視之外(前述PT-CAMX.dat)，其他軟體並不能直接適用，必須藉助轉接程式。    
PT-CAMX.dat的格式為典型的X,Y,PT_emis(L)，L依序為PNSC及9個VOCs碳鍵等13項成份，單位為g-mole/DAY。進入SURFER之後必須以class-post方式貼圖，並調整間距以求得最好的效果。    
### (三)轉成地面源檔案格式以VERDI檢視    
新版VERDI可以接受所有CAMx(沿襲早期UAM)[格式](https://github.com/sinotec2/camxruns/wiki/CAMx(UAM)%E7%9A%84%E6%AA%94%E6%A1%88%E6%A0%BC%E5%BC%8F)的檔案，因此也包括了地面源檔案，為將點源檔案轉成面源檔案，可以利用 pt2em.f來轉換，其用法為pt2em fort14(點源檔案) fort13(結果之面源檔)，就可以順利應用VERDI來檢視點源排放量之二維空間位置與時間變化的合理性。    
由於CAMx並不使用fort14或fort13的網格設定與逐時IJ等變動，而在VERDI檢視個別檔案或在轉檔時，則必須有這些設定，因此必須在產生fort14之前，就將網格與各點源之IJ準備好，否則無法檢視。    
[camxproj.txt](https://github.com/sinotec2/camxruns/blob/master/camxproj.txt)也必須和資料檔在同一個目錄下，VERDI在讀資料的時候會同步讀取地圖投影的設定，若沒有檔案，VERDI會內設為美國本土之底圖。其他VERDI的應用可以參考[使用手冊](https://zh.scribd.com/doc/252853249/Verdi-3-User-Guide-and-Tutorial)的介紹。  
### 二、 UTM與LAMBERT座標轉換    
(一)	求得LAMBERT投影中心點經緯度的UTM座標值(或相反)    
(二)	由該中心點求得每一點之相對座標值(LAMBERT也是等間距網格系統)，加上中心點的UTM即可得到每一格點的UTM值。    
(三)	求得左下角原點之UTM值。    
(四)	已知UTM，扣除原點UTM，再除以網格間距，即為LAMBERT系統的位置。    
## 三、	TEDS面源資料庫系統的轉換    
傳統上TEDS檔案是以資料庫格式對外提供，早期以dbf格式，後期以ms EXCEL工作表格式，因此需先另存成ASCII之TXT檔，以利程式讀取。TEDS檔案分別以面源、線源、以及地面點源等類別分別存檔，因此須逐檔處理，其結果再以fortran程式進行整併與轉換。   
### (一)	[voc-a.f](https://github.com/sinotec2/camxruns/blob/master/voc-a.f)    
由面源的NSC(National Source Categories)找到[SPECIATE](https://www3.epa.gov/ttnchie1/software/speciate/)資料庫中的[profile number](https://github.com/sinotec2/camxruns/blob/master/V_PROFIL.TAB)(指定關係在[ASSIGN-A.txt](https://github.com/sinotec2/camxruns/blob/master/ASSIGN-A.TXT)檔案中設定),計算[各成分](https://github.com/sinotec2/camxruns/blob/master/V_PROFIL.TXT)的莫耳排放量，轉換為[碳鍵成分](https://github.com/sinotec2/camxruns/blob/master/CBM.DAT)，最後彙總結果為3Km解析度網格化之排放量檔案，共有13項模式所需物質，檔案將在[emteds.f](https://github.com/sinotec2/camxruns/wiki/emis/_edit#%E4%B8%89--emtedsf)中予以合併。    
### (二)	[pol-l.f](https://github.com/sinotec2/camxruns/blob/master/voc-l.fhttps://github.com/sinotec2/camxruns/blob/master/pol-l.f)及[voc-l.f](https://github.com/sinotec2/camxruns/blob/master/voc-l.f)    
分別計算PNSC與VOCs等污染成分之排放量，並且存留道路種類之標籤，以套用不同的時間變化。若是要對不同縣市、車種進行管制，須在此階段計算。最後同樣也彙總為3Km解析度網格化道路上之排放量檔案，其結果檔案也將在[emteds.f](https://github.com/sinotec2/camxruns/wiki/emis/_edit#%E4%B8%89--emtedsf)中予以合併。    
### (三)	[emteds.f](https://github.com/sinotec2/camxruns/blob/master/emteds.f)    
整併面源(與生物源-有季節性)、線源以及地面點源之排放量(在[emteds.inp](https://github.com/sinotec2/camxruns/blob/master/emteds.inp)檔案內指定檔名路徑)，並按81/27/9/3公里解析度輸出成fortBE.113(粗網格)~fortBE.413(細網格)。縣市與特定區域關閉敏感性的排放量檔案之處理，將在此處進行，各類型污染源的時間變化特性，也在整併前加入。    
## 四、REAS資料之轉換    
[REAS](https://www.nies.go.jp/REAS/) 提供了東亞地區空污排放之推估結果，以經緯度0.5X0.5的解析度，儲存各年度高估(Predicted Failure Case PFC)、低估(Predicted Successful Case PSC)與中估值(reference)等三種情境，排放量項目則包括了SO2等26項 ，排放量的單位則為公噸/年。    
以SO2為例，其[2010年中估值](http://www.jamstec.go.jp/frsgc/research/d4/grid/future/SO2/SO2_EM_TOTAL_2010_REF.0.5x0.5.gz)的表頭如下表範例，其後的資料段，格式及資料內容詳如表頭第7行粗體字：    
```
>10    
SO2 emission on 0.5 degree by 0.5 degree grid    
SO2_EM_TOTAL_2010_REF.0.5x0.5    
SO2[t/yr],2010,annual,0.5 degree by 0.5 degree    
Total (Asian region)    
min : 0.1342E-05 max : 0.9772E+06 sum : 0.5017E+08    
**Format:2F8.2,E14.7(longitude id, latitude id, annual emission value)**    
Comments    
  This file was created for FRCGC/RIHN.    
  Contact tohara@nies.go.jp;kurokawa@fip.fujitsu.com    
```

讀取程式(寫出SURFER .grd檔以及台灣地區範圍點之座標，後者會用到[dict.txt](https://github.com/sinotec2/camxruns/blob/master/dict.txt))，可以參考[readSOx.f](https://github.com/sinotec2/camxruns/blob/master/readSOx.f)    
### (一)	網格系統之轉換    
REAS資料含蓋東亞大部份地區(from 50oN to 10oS in latitude and from 60oE to 150oE in longitude)以經緯度座標，TEDS座標則以TWD97-TM2 121中央經線為該網格點左下角座標。CAMx則考量整合東亞排放量，選擇LCP座標系統。因此TEDS須進行座標平移，REAS也須整併。在台灣地區部分，以TEDS資料庫數據取代。
由於CAMx模式的網格系統嚴守母網格的界限，不允許以母網格三分之一~二格之起始點，因此必須以MM5的座標系統為主要的架構。先以[`readv3`](http://www2.mmm.ucar.edu/mm5/On-Line-Tutorial/utilities/utilities1.htm)等工具，將TERRAIN.DOMAN?內容讀成CAMx格點經緯度檔案，再依序先定位REAS網格中心點之座標，定位出其在9 Km CAMx網格系統之位置，以直角座標系統格線切割分配REAS不規則形之網格排放量，再漸次合併到27~81Km網格系統。如此不但可以保持質量守衡，不同層次之網格系統，也不會發生變形與排放量空間分布型態有不一致的情形發生。    
由於REAS沒有點源數據，乃取網格總排放量之部分設為點源排放，按SO2/NO2之合計排放量賦予典型煙囪高度 及其他排放數據，以增加大型污染源跨域傳輸之能力。        
### (二)	排放量及位置的繪圖與確認    
繪圖時須先將前述REAS整併過後的txt文字檔，接以surfer進行class-post，可以達到最直接的效果。    
也可以寫成netCDF檔案，再應用其他可以接受nc格式之軟體繪圖。轉接程式可以參考[txt-nc.f](https://github.com/sinotec2/camxruns/commit/eea89ac46180993451881b4f011e9c109fc8ce5c)。    
由於terr?.dat乃以台灣為子午線，為一等間距網格之扇形區域，然而在[meteoInfo](https://github.com/sinotec2/camxruns/wiki/emis/_edit#%E5%9B%9B--meteoinfo)的繪圖過程中，卻僅以最左側經線為指北之子午線，因此圖形發生旋轉，且4層巢狀網格系統偏轉的幅度各不相同。        
### (三)	VOCs的轉換    
CB6的VOCs物質成份較之前為多，大多可以直接對應REAS的排放物種。26種排放物質中，僅有丙烷、丁烷、其他烷(假設為丁烷)等，為3PAR/4PAR，丙烯為1PAR+1OLE。其他醛假設0.8的乙醛及0.2的甲醛。    
對照表同樣以疏鬆矩陣記憶其對照關係。由於此轉換並不會做很多次，同時txt的順序內容也不致改善，因此以一[csv](https://github.com/sinotec2/camxruns/blob/master/REAS-CB06.csv)記錄此疏鬆矩陣內容。    
### (四)	轉換為CAMx排放檔([UAM格式](https://github.com/sinotec2/camxruns/wiki/CAMx(UAM)%E7%9A%84%E6%AA%94%E6%A1%88%E6%A0%BC%E5%BC%8F))     
由於REAS只有東亞、華南及福建等三層網格，先利用[`ems1-3`](https://github.com/sinotec2/camxruns/commit/8cdc931c0d808f7cc1b5295be1061a63acf1d8fb)將其轉成CAMx排放檔，待TEDS處理好了之後([emteds.f](https://github.com/sinotec2/camxruns/wiki/emis#%E4%B8%89--emtedsf))，再以[`ems1-4`](https://github.com/sinotec2/camxruns/commit/fb6076fc4af79025b64dac2243e3fb18fef4574b)程式予以整併。    

## 五、	排放量之顯示及確認    
排放量雖然是二維具有時間變化之資料檔，其維度相對單純，然而因為物質種類非常龐雜，同時也有不同來源(一般要求點、線、面源區分，就個案可能會探討特定污染源種類之排放量分布)，在顯示上並不是很容易。實務上可以使用SURFER、MeteoInfo以及VERDI進行處理與展示，說明如下：    
### (一)	CAMxDESK    
好處是可以將等值線和排放量圖疊在一起討論，然而沒有持續更新，已經無法使用了。    
### (二)	SURFER    
最後報告品質之製圖，還是以SURFER為主力，不論是UTM或者是經緯度都可以良好顯示。只是投影座標若是非等間距，可能在class-post顯示時會呈現非密合的扇形分布，不會自行校正。    
### (三)	[VERDI](https://www.cmascenter.org/verdi/)    
可以直接讀取CAMX地面源([UAM]格式(https://github.com/sinotec2/camxruns/wiki/CAMx(UAM)%E7%9A%84%E6%AA%94%E6%A1%88%E6%A0%BC%E5%BC%8F))，因此可以做為偵錯使用，點源檔案則須進行檔案格式轉換。由於可以選擇以線性、對數、或非等間距方式繪圖，可以簡省調整排放量間距的時間，同時掌握高值、中值、以及低排放量的數據品質。一般排放量數據大多以RASTER圖型方式呈現，在VERDI軟體稱之為TILE GRAPH。    
### (四)	[MeteoInfo](http://www.meteothinker.com/)    
該系統以LATLON相等度數之座標系統為主，其餘系統會有偏斜或旋轉，繪圖過程中，僅以最左側經線為指北之子午線，因此圖形發生旋轉，且4層巢狀網格系統偏轉的幅度各不相同，不適合不同層次巢狀網格的套疊。因此最好方式是處理成.grd檔，再運用其強大的圖層功能，做一整合的展現。    
## 參考文獻    
### 1.曠永銓﹑王嘉弘﹑陳怡伶,2000    
[空氣污染排放總量及背景空氣品質預測](http://www.sinotech.org.tw/eip/front/bin/ptlist.phtml?Category=100316)，SEC::O:\PROJECT\6109X\6109x期末，第三章    
### 2.經濟部工業局,2001    
工業局結案資料02.29   九十一年度專案計畫執行成果報告–(三)[反應性污染物及衍生性懸浮微粒空氣品質管理第三年度報告，第五章。中興公司技術文件](http://tdoc/TechDoc/tree/index1.asp))