*      [等值圖(avrg2grads jobs)](https://github.com/sinotec2/camxruns/wiki/GrAds-diagrams-of-camxruns#shaded-diagramavrg2grads-jobs)    
*      [時序圖(ovm2grads jobs)](https://github.com/sinotec2/camxruns/wiki/GrAds-diagrams-of-camxruns#time-series-diagramovm2grads-jobs)    
*      [散布圖(ovm2grads_scat)](https://github.com/sinotec2/camxruns/wiki/GrAds-diagrams-of-camxruns#scatter-diagramovm2grads_scat)    
*      [English here]()

***

###等值圖(avrg2grads jobs)    
基本上，作業流程為：資料轉換(準備.dat及.ctl)→準備.gs→執行繪圖批次檔→整併圖檔成為pdf。依序說明如下：    
 formatted output file into the GrADS .dat file and correlative .ctl file.   
####[avrg2grads.f](https://github.com/sinotec2/camxruns/blob/master/avrg2grads.f)    
CAMx模式輸出結果即使經後處理(整併VOCs、PM10及PM2.5項目)，仍然不能直接用以繪製GrADS圖形，因為GrADS(.dat檔)有其自訂資料格式，並不接受CAMx的 AVRG格式。除此之外，GrADS使用的座標系統是經緯度，不接受其他的座標系統，時間表示方式也與一般不同，因此需進行轉換。    
avrg2grads程式需要三個引數，分別是AVRG檔名(CAMx結果), iSPEC(欲繪製的空氣品質項目在AVRG檔案內的順序，可經由`pick`指令先行得知) iHR(小時數，.ctl內需要知道每2筆數據之間是以多長時間作間隔頻率)。   
####[avrg2grads.gs](https://github.com/sinotec2/camxruns/blob/master/avrg2grads.gs)    
此一通用之GrADS程式有三個引數，與前述程式類似，但需要輸入完整的檔案及空氣品質項目變數名稱.   
1.    欲繪製的圖檔(.ctl)同前述CAMx結果AVRG格式的檔名字根   
2.    欲繪製污染物項目(與.ctl檔案內相同的明名稱，不是順序)    
3.    欲繪製哪一天(01~31)    
####batch mode usage   
因指令相對單純，直接在命令列上鍵入即可。例如:
>for i in 5 6;do   
`[avrg2grads](https://github.com/sinotec2/camxruns/blob/master/avrg2grads.f)` 1309_Hs.S.grd02LD $i 24;   
done   
>for i in 4G 4C 6C 4C4G 6C4G;do    
   export a=$i'.S.grd02DM';    
       `grads` -p -b -c 'run ../[avrg2grads.gs](https://github.com/sinotec2/camxruns/blob/master/avrg2grads.gs) '$a' O3 31';    
       mv 31DEC2010O3.png 31DEC2010O3_$i.png;    
   done   

####convert and merge PNG's
如果逐時繪製地面濃度等值圖，全年下來檔案個數就很可觀了，再加上不同污染項目，檔案管理會是一個問題。此時可以應用convert和gs兩個指令：
> `$convert $j.png $j.pdf`    
> `$pdf_all "$j" $MON$spe`    

where `convert` is the linux kernel command and [`pdf_all`](https://github.com/sinotec2/camxruns/blob/master/pdf_all) is the pdf_merging script.   

###time series diagram(ovm2grads jobs)    
Time series of air quality observation and simulation pairs    
####[ovm2grads.f](https://github.com/sinotec2/camxruns/blob/master/ovm2grads.f)    

####successive excution(ovm2grads_all)    
*    Using [`pick`](https://github.com/sinotec2/camxruns/blob/master/pick_avrg.f) to get the beginning and ending time/date and pass them into GrADS .ctl file.    
*    `/cluster/bld/grads-2.0.2/bin/stnmap` is version and machine dependent
*    after the epa.ctl file is done, `spec_all` must be used to generate the time series diagrams.    

> for MP in {01..12};do    
> cd 'con'$MP    
> ln -f ../cwb_epa.csv cwb_epa.csv    
> FILE=10$MP"_Hs.S.grd02"    
> export YN=\``pick` $FILE|grep dates|awk '{print }'|cut -c 1-2\`    
> export MN=\``pick` $FILE|grep dates|awk '{print }'|cut -c 3-4\`    
> export DN=\``pick` $FILE|grep dates|awk '{print }'|cut -c 5-6\`    
> export HN=\``pick` $FILE|grep times|awk '{print }'|cut -c 1-2\`    
> export MON=\`[`name_of_month`](https://github.com/sinotec2/camxruns/blob/master/name_of_month) $MN\`    
> `ovm2grads` > ovm2grds.result    
> export TIM=\`cat ovm2grds.result|tail -n1|awk '{print }'\`    
> export frq=\`cat ovm2grds.result|tail -n1|awk '{print }'\`    
> test $TIM -eq 746 && TIM="745"    
> cp ../[epa.ctl.BLK](https://github.com/sinotec2/camxruns/blob/master/epa.ctl.BLK) epa.ctl    
> for cmd in "s/YN/"$YN/ "s/MON/"$MON/ "s/DN/"$DN/ "s/HN/"$HN/ "s/TIM/"$TIM/ "s/frq/"$frq/ ;do    
> sed -i $cmd epa.ctl    
> done    
> echo $MP    
> `/cluster/bld/grads-2.0.2/bin/stnmap` -i epa.ctl |grep Invalid    
> cd ..    
> done    

Since the month name in GrADS is in 3-digit form (jan, feb,... dec), we need a tiny tool [`name_of_month`](https://github.com/sinotec2/camxruns/blob/master/name_of_month) to do the transformations.

####[spec.gs](https://github.com/sinotec2/camxruns/blob/master/spec.gs.BLK)    
The following assignment of air quality species is substituted by calling script.    
> 3 SPE=****spe****    

**spe** may be so2 cmo ozn pmt nox p25 no2 voc, according to epa.ctl variance names.    
####spec_all    
Script for seccessive generation of time series plots of air quality.    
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

###scatter diagram(ovm2grads_scat)    
Scatter diagram of air quality observation and simulation pairs are plotted as a scatter diagram. The data flow is very similar to `ovm2grads`, but slightly different in the output files. The grads data files (.dat) for species may be different in length due to missing data. Since the time sequence is not mentioned in plotting process, only data values are output. The variance name is stored in the file name(both .dat and .ctl files)    
####ovm2grads_scat.f    
Each species of air quality is stored into specific output files which names are such as ovm2grads_**SPE**.dat and scat_**SPE**.ctl, where **SPE** may be SO2, CMO ... or NMH.    
####scat.gs
Slightly different as spec.gs in structure, the **spe** is looping for different species names in the .gs not in script. Only name of month is substituted. The following generic script is controlling the plotting process.    
####scat_all    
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


