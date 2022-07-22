- [shaded diagram(avrg2grads jobs)](https://github.com/sinotec2/camxruns/wiki/GrAds-diagrams-of-camxruns#shaded-diagramavrg2grads-jobs)    
- [time series diagram(ovm2grads jobs)](https://github.com/sinotec2/camxruns/wiki/GrAds-diagrams-of-camxruns#time-series-diagramovm2grads-jobs)    
- [scatter diagram(ovm2grads_scat)](https://github.com/sinotec2/camxruns/wiki/GrAds-diagrams-of-camxruns#scatter-diagramovm2grads_scat)    
- [Chinese here](https://github.com/sinotec2/camxruns/wiki/GrADS%E5%9C%96%E6%AA%94%E4%B9%8B%E8%A3%BD%E4%BD%9C)

***

### shaded diagram(avrg2grads jobs)
This tool transforms the CAMx AVRG formatted output file into the GrADS .dat file and correlative .ctl file.   
#### [avrg2grads.f](https://github.com/sinotec2/camxruns/blob/master/avrg2grads.f)    
The arguments for avrg2grads are AVRG(CAMx result) NSPEC(# of spec in AVRG) HR(average hours in .ctl)   
#### [avrg2grads.gs](https://github.com/sinotec2/camxruns/blob/master/avrg2grads.gs)    
It's a GrADS script with 3 arguments.   
1.    the .dat(.ctl) file name root    
2.    the speciese name(accordace with .ctl file)    
3.    the plotting date(01~31)    
#### batch mode usage   
The batch mode usage of avrg2grads and relavent [avrg2grads.gs](https://github.com/sinotec2/camxruns/blob/master/avrg2grads.gs) such as:

```bash
>for i in 5 6;do   
`avrg2grads` 1309_Hs.S.grd02LD $i 24;   
done   
>for i in 4G 4C 6C 4C4G 6C4G;do    
   export a=$i'.S.grd02DM';    
       `grads` -p -b -c 'run ../avrg2grads.gs '$a' O3 31';    
       mv 31DEC2010O3.png 31DEC2010O3_$i.png;    
   done   
```
#### convert and merge PNG's
The resultant files are in PNG format and may convert and merge into pdf format by using commands:

```bash
> `$convert $j.png $j.pdf`    
> `$pdf_all "$j" $MON$spe`    
```

where `convert` is the linux kernel command and [`pdf_all`](https://github.com/sinotec2/camxruns/blob/master/pdf_all) is the pdf_merging script.   

### time series diagram(ovm2grads jobs)    
Time series of air quality observation and simulation pairs    
#### [ovm2grads.f](https://github.com/sinotec2/camxruns/blob/master/ovm2grads.f)    

#### successive excution(ovm2grads_all)    
- Using [`pick`](https://github.com/sinotec2/camxruns/blob/master/pick_avrg.f) to get the beginning and ending time/date and pass them into GrADS .ctl file.    
- `/cluster/bld/grads-2.0.2/bin/stnmap` is version and machine dependent
- after the epa.ctl file is done, `spec_all` must be used to generate the time series diagrams.    

```bash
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
```

Since the month name in GrADS is in 3-digit form (jan, feb,... dec), we need a tiny tool [`name_of_month`](https://github.com/sinotec2/camxruns/blob/master/name_of_month) to do the transformations.

#### [spec.gs](https://github.com/sinotec2/camxruns/blob/master/spec.gs.BLK)    
The following assignment of air quality species is substituted by calling script.    

```bash
> 3 SPE=****spe****    
```
**spe** may be so2 cmo ozn pmt nox p25 no2 voc, according to epa.ctl variance names.    
#### spec_all    
Script for seccessive generation of time series plots of air quality.    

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
Scatter diagram of air quality observation and simulation pairs are plotted as X and Y variables respectively. The data flow is very similar to `ovm2grads`, but slightly different in the output files. The grads data files (.dat) for species may be different in length due to missing data. Since the time sequence is not mentioned in plotting process, only data values are output. The variance name is stored in the file name(both .dat and .ctl files)    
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

