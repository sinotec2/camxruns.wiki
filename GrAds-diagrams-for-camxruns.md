*      [avrg2grads jobs](https://github.com/sinotec2/camxruns/wiki/GrAds-diagrams-for-camxruns/_edit#avrg2grads)    
*      [ovm2grads](https://github.com/sinotec2/camxruns/wiki/GrAds-diagrams-for-camxruns/_edit#ovm2grads)    
*      [ovm2grads_scat](https://github.com/sinotec2/camxruns/wiki/GrAds-diagrams-for-camxruns/_edit#ovm2grads_scat)    


***

###avrg2grads jobs
This tool transforms the CAMx AVRG formatted output file into the GrAds .dat file and correlative .ctl file.   
####[avrg2grads.f](https://github.com/sinotec2/camxruns/blob/master/avrg2grads.f)    
The arguments for avrg2grads are AVRG(CAMx result) NSPEC(# of spec in AVRG) HR(average hours in .ctl)   
####[avrg2grads.gs](https://github.com/sinotec2/camxruns/blob/master/avrg2grads.gs)    
It's a GrAds script with 3 arguments.   
1.    the .dat(.ctl) file name root    
2.    the speciese name(accordace with .ctl file)    
3.    the plotting date(01~31)    
####batch mode usage   
The batch mode usage of avrg2grads and relavent [avrg2grads.gs](https://github.com/sinotec2/camxruns/blob/master/avrg2grads.gs) such as:

>`for i in 5 6;do `  
`avrg2grads 1309_Hs.S.grd02LD $i 24;`   
`done`   
>`for i in 4G 4C 6C 4C4G 6C4G;do`    
   `export a=$i'.S.grd02DM';`    
       `grads -p -b -c 'run ../avrg2grads.gs '$a' O3 31';`    
       `mv 31DEC2010O3.png 31DEC2010O3_$i.png;`    
   `done`   

####convert and merge PNG's
The resultant files are in PNG format and may convert and merge into pdf format by using commands:
> `$convert $j.png $j.pdf`    
> `$pdf_all "$j" $MON$spe`    

where `convert` is the linux kernel command and [`pdf_all`](https://github.com/sinotec2/camxruns/blob/master/pdf_all) is the pdf_merging script.   

###ovm2grads jobs    
Time series of air quality observation and simulation pairs    
####ovm2grads_scat    
Scatter diagram of air quality observation and simulation pair    

***
