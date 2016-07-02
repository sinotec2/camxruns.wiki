##如何執行長期CAMx個案之模擬
[CAMx](http://www.camx.com/) 是一常用的光化模式，應用在中尺度~區域尺度空氣品質的模擬。不論是法規或學術上，常常需要執行全年的模式模擬工作，此處將執行過程所需的前處理與後處理程式、繪圖程式(應用[GrADS](http://cola.gmu.edu/grads/)軟體)、批次檔、設定檔等等，予以彙整編輯加以說明，任何意見及疑問可以與 sinotec2@gmail.com聯繫。

## 目錄 
*     執行系統檔案架構   
*     [輸入檔之預備](https://github.com/sinotec2/camxruns/wiki/Input-files-preparations)
*     [Running scripts](https://github.com/sinotec2/camxruns/wiki/Running-scripts)    
*     [GrADS diagrams of camxruns](https://github.com/sinotec2/camxruns/wiki/GrADS-diagrams-of-camxruns)    
*     [Resultant graphs, diagrams and tables](https://github.com/sinotec2/camxruns/wiki#resultant-graphs-diagrams-and-tables)    

###Overall view of run stream    
Under the specific year, the structure of IO data directories may be looked like:    
> emis/   \<- area sources    
> ICBC/   \<- initials and boundaries    
> input/  \<- parameters    
> met/    \<- met data(by month, mmMM/YYMMdD.??)    
> output/ -> resultant files(by month, ./conMM/YYMM_ROOT)    
> ptse/   \<- point sources    
> toms/   \<- ozone column data    
> tuv/    \<- tuv parameters    

where YY denoted for 2-digit year, MM denoted for month 01~12, D denoted for domain 1~4, and ROOT denoted the case name root. The output/ may be sub-divided into months and seasons:    
> Annual/    
> Autumn/    
> con01/    
> con02/    
...    
> con12/    
> Spring/    
> Summer/    
> Winter/    

for convenience in post-processings. The seasonal analysis is done by soft-links of months, MAM for Spring, JJA for Summer, SON for Autumn and DJF for Winter.   

### resultant graphs, diagrams and tables
[Annual Mean of PM2.5 over Taiwan(avrg2grads result)](https://github.com/sinotec2/camxruns/blob/master/31DEC2009PM25_Hs.png)    
[Hourly pairs of observation and simulation O3 of Taiwan EPA stations(ovm2grads_scat result)](https://github.com/sinotec2/camxruns/blob/master/scat_OZN.png)