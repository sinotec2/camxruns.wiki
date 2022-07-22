- [English here](https://github.com/sinotec2/camxruns/wiki/GrADS-diagrams-of-camxruns)
- [等值圖(avrg2grads jobs)](https://github.com/sinotec2/camxruns/wiki/GrAds-diagrams-of-camxruns#shaded-diagramavrg2grads-jobs)    
- [時序圖(ovm2grads jobs)](https://github.com/sinotec2/camxruns/wiki/GrAds-diagrams-of-camxruns#time-series-diagramovm2grads-jobs)    
- [散布圖(ovm2grads_scat)](https://github.com/sinotec2/camxruns/wiki/GrAds-diagrams-of-camxruns#scatter-diagramovm2grads_scat)    

---

### 等值圖(avrg2grads jobs)    
基本上，GrADS圖檔的作業流程為：資料轉換(準備.dat及.ctl)→準備.gs→執行繪圖批次檔→整併圖檔成為pdf。依序說明如下：    
  
#### [avrg2grads.f](https://github.com/sinotec2/camxruns/blob/master/avrg2grads.f)    
CAMx模式輸出結果即使經後處理(整併VOCs、PM10及PM2.5項目)，仍然不能直接用以繪製GrADS圖形，因為GrADS(.dat檔)有其自訂資料格式，並不接受[CAMx的格式](https://github.com/sinotec2/camxruns/wiki/CAMx(UAM)%E7%9A%84%E6%AA%94%E6%A1%88%E6%A0%BC%E5%BC%8F)。除此之外，GrADS使用的座標系統是經緯度，不接受其他的座標系統，時間表示方式也與一般不同，因此需進行轉換。    
avrg2grads程式需要三個引數，分別是AVRG檔名(CAMx結果), iSPEC(欲繪製的空氣品質項目在AVRG檔案內的順序，可經由[`pick AVRG`](https://github.com/sinotec2/camxruns/blob/master/pick_avrg.f)指令先行得知) iHR(小時數，.ctl內需要知道每2筆數據之間是以多長時間作間隔頻率)。   
#### [avrg2grads.gs](https://github.com/sinotec2/camxruns/blob/master/avrg2grads.gs)    
此一通用之GrADS程式有三個引數，與前述程式類似，但需要輸入完整的檔案及空氣品質項目變數名稱.   
1.    欲繪製的圖檔(.ctl)同前述CAMx結果AVRG格式的檔名字根   
2.    欲繪製污染物項目(與.ctl檔案內相同的明名稱，不是順序)    
3.    欲繪製哪一天(01~31)
    
#### batch mode usage   
因指令相對單純，直接在命令列上鍵入即可。例如:

```bash
>for i in 5 6;do   
`[avrg2grads](https://github.com/sinotec2/camxruns/blob/master/avrg2grads.f)` 1309_Hs.S.grd02LD $i 24;   
done   
>for i in 4G 4C 6C 4C4G 6C4G;do    
   export a=$i'.S.grd02DM';    
       `grads` -p -b -c 'run ../[avrg2grads.gs](https://github.com/sinotec2/camxruns/blob/master/avrg2grads.gs) '$a' O3 31';    
       mv 31DEC2010O3.png 31DEC2010O3_$i.png;    
   done   
```

#### convert and merge PNG's
如果逐時繪製地面濃度等值圖，全年下來檔案個數就很可觀了，再加上不同污染項目，檔案管理會是一個問題。此時可以應用`convert`和`gs`兩個指令予以轉換再整併：

```bash
> `$convert $j.png $j.pdf`    
> `$pdf_all "$j" $MON$spe`    
```
[`pdf_all`](https://github.com/sinotec2/camxruns/blob/master/pdf_all)是應用`gs`的批次檔，而`convert`和`gs`則都是linux系統一般常見的指令。   

### 時序圖(ovm2grads jobs)    
測站點位置模擬結果與實測值的比較，在模式模擬作業品質的確認程序中是很重要的，對於長期模擬更是如此。經由先前執行的[AvrgvsObs.f](),程式會將每一站同一時間的所有觀測與模擬值列成一個大表(ovm.dat)，ovm2grads程式則將其轉成GrADS點狀資料格式，再以月為單位，繪製每一個測站的時序圖。    
作業流程為：資料轉換(準備.dat及.ctl)→準備.gs→執行繪圖批次檔→整併圖檔成為pdf。依序說明如下：
#### [ovm2grads.f](https://github.com/sinotec2/camxruns/blob/master/ovm2grads.f)    
GrADS平面資料檔與點狀資料檔的格式有很大的差異，主要在於存取的方式，前者為：    

```bash
>      OPEN(12,file='...',action='write',form='unformatted',access='direct',    
     & recl=NOXG*NOYG,status='unknown')    
```
，檔案是以批次記錄方式直接存取，一個recl長度設成平面所有格點數。後者則為循序存取：    

```bash
>      open(21,file='stn2grads.dat',form='unformatted',    
     &status='unknown' ,access='stream')    
```

二者不能互用。此外在資料內容上也有很大的差異:    

```bash
>     nlev=1    
      nflag=1    
      Atime=0    
      itime=0    
      ifreq=3    
      DO it=1,ntime,ifreq    
      DO JS=1,NST    
      if(lstn(js).eq.0)cycle    
      write(stn,'(I3.3,A4)')isq(JS)!,A4(JS)    
      !if(it.eq.1)print*,stn    
      write(21)stn,y(JS),x(JS),Atime,nlev,nflag,((var(i,j,js,it),i=1,2),j=1,8)    
      ENDDO ! LOOP FOR STATION    
      write(21)stn,0.0,0.0,0.0,0,0    
      itime=itime+1    
      ENDDO !LOOP FOR DAY    
99    print*,itime, ifreq    
```
第三，雖然GrADS可以在.ctl檔案內指定二進位檔是大端序檔案(byteswapped)，或是小端序檔案(內設)，前述avrg2grads即在程式中將byteswapped寫入.ctl檔案。然而在處理測站測值資料檔過程中，因必須使用stmap程式處理測站座標，因此資料檔必須以小端序方式儲存，ovm2grads程式不可以用`ifort -convert big_endian`編譯。    

#### successive excution(ovm2grads_all)    
- 批次檔應用 [`pick`](https://github.com/sinotec2/camxruns/blob/master/pick_avrg.f)指令取得檔案的起迄日期及時間，並將此二資訊傳到GrADS .ctl檔內。    
- `/cluster/bld/grads-2.0.2/bin/stnmap` 會在GrADS編譯時同時產生，注意，該程式只讀取小端序檔案。    
- 一旦 epa.ctl修正好 ,可以使用`spec_all` 產生所有空氣品質項目的時序圖。    

```bash
> for MP in {01..12};do    
cd 'con'$MP    
ln -f ../cwb_epa.csv cwb_epa.csv    
FILE=10$MP"_Hs.S.grd02"    
export YN=\``pick` $FILE|grep dates|awk '{print }'|cut -c 1-2\`    
export MN=\``pick` $FILE|grep dates|awk '{print }'|cut -c 3-4\`    
export DN=\``pick` $FILE|grep dates|awk '{print }'|cut -c 5-6\`    
export HN=\``pick` $FILE|grep times|awk '{print }'|cut -c 1-2\`    
export MON=\`[`name_of_month`](https://github.com/sinotec2/camxruns/blob/master/name_of_month) $MN\`    
`ovm2grads` > ovm2grds.result    
export TIM=\`cat ovm2grds.result|tail -n1|awk '{print }'\`    
export frq=\`cat ovm2grds.result|tail -n1|awk '{print }'\`    
test $TIM -eq 746 && TIM="745"    
cp ../[epa.ctl.BLK](https://github.com/sinotec2/camxruns/blob/master/epa.ctl.BLK) epa.ctl    
for cmd in "s/YN/"$YN/ "s/MON/"$MON/ "s/DN/"$DN/ "s/HN/"$HN/ "s/TIM/"$TIM/ "s/frq/"$frq/ ;do    
sed -i $cmd epa.ctl    
done    
echo $MP    
`/cluster/bld/grads-2.0.2/bin/stnmap` -i epa.ctl |grep Invalid    
cd ..    
done    
```

由於GrADS程式內的月份表示方式是3碼(jan, feb,... dec)必須另建立一對照關係的小程式[`name_of_month`](https://github.com/sinotec2/camxruns/blob/master/name_of_month)來進行轉換。

#### [spec.gs](https://github.com/sinotec2/camxruns/blob/master/spec.gs.BLK)    
在gs模版中第3行有變數****spe****必須先行替換，這樣才能繪製不同空氣品質項目的時序圖。        

```bash
> 3 SPE=****spe****    
```
****spe**** 可以置換成 so2 cmo ozn pmt nox p25 no2 voc等等，配合epa.ctl檔案內的變數名稱而定。    

#### spec_all    
此批次檔繪製全年各月、所有污染項目之時序圖，並將其編排成pdf檔案：    

```bash
> for i in {01..12};do    
> cd con$i    
> export MON=\``name_of_month` $i\`    
> for spe in so2 cmo ozn pmt nox p25 no2 voc;do    
> cp ../spec.gs.BLK spec.gs    
> for cmd in 3s/****spe****/$spe/ ;do    
> sed -i $cmd spec.gs    
> done    
> rm ?.pdf    
> `grads` -b -p -c 'run spec.gs'    
> for j in {1..6};do    
> convert $j.png $j.pdf    
> mv $j.png $spe"_"$j.png    
> done    
> `pdf_all` "?" $MON$spe    
> done    
> cd ..    
> done    
```

### scatter diagram(ovm2grads_scat)    
Scatter diagram of air quality observation and simulation pairs are plotted as a scatter diagram. The data flow is very similar to `ovm2grads`, but slightly different in the output files. The grads data files (.dat) for species may be different in length due to missing data. Since the time sequence is not mentioned in plotting process, only data values are output. The variance name is stored in the file name(both .dat and .ctl files)    

#### ovm2grads_scat.f    
Each species of air quality is stored into specific output files which names are such as ovm2grads_**SPE**.dat and scat_**SPE**.ctl, where **SPE** may be SO2, CMO ... or NMH.    

#### scat.gs
Slightly different as spec.gs in structure, the **spe** is looping for different species names in the .gs not in script. Only name of month is substituted. The following generic script is controlling the plotting process.    
#### scat_all

```bash    
>[kuang@master con10]$ cat ../scat_all    
for mn in {01..12};do    
cd con$mn    
`ovm2grads_scat    `
cp ../scat.gs.BLK scat.gs    
export name=`name_of_month $mn`    
TE=$MD    
for cmd in "s/\$MON/"$name"/" ;do    
sed -i $cmd scat.gs    
done    
`grads `-b -p -c 'run scat.gs'    
for i in SO2 CMO OZN PMT P25 NO2 NMH;do    
convert scat_$i.png scat_$i.pdf    
done    
`pdf_all `"scat_*" scat$name    
cd ..    
done    
pdf_all "con??/scat???" scat
```

