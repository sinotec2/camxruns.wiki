## Running CAMx in the long term
[CAMx](http://www.camx.com/) is one of the meso- to regional-scale air quality model. The annual running jobs are usually required by regulatory or academic purposes. The job descriptions are provided here. The implementation included preparation of input files, running scripts, post-processing of outputs and making graphs(sp. [GrADS](http://cola.gmu.edu/grads/) diagrams) and tables of comparisons. Any questions and comments are welcomed to be sent to <sinotec2@gmail.com>.        

#### [(Chinese here)](https://github.com/sinotec2/camxruns/wiki/Chinese-here)    

## table of contents 
* Overall view of run stream   
* [Input files preparation](https://github.com/sinotec2/camxruns/wiki/Input-files-preparations)
* [Running scripts](https://github.com/sinotec2/camxruns/wiki/Running-scripts)    
* [GrADS diagrams of camxruns](https://github.com/sinotec2/camxruns/wiki/GrADS-diagrams-of-camxruns)    
* [Resultant graphs, diagrams and tables](https://github.com/sinotec2/camxruns/wiki#resultant-graphs-diagrams-and-tables)    

### Overall view of run stream    
Under the directory for specific year, the structure of IO data directories may be looked like:    
> [emis](https://github.com/sinotec2/camxruns/wiki/emis)/   \<- area sources    
> ICBC/   \<- initials and boundaries    
> input/  \<- parameters    
> met/    \<- met data(by month, mmMM/YYMMdD.??)    
> output/ -> resultant files(by month, ./conMM/YYMM_ROOT)    
> ptse/   \<- point sources    
> toms/   \<- ozone column data    
> tuv/    \<- tuv parameters    

where YY denoted for 2-digit year, MM denoted for month 01 to 12, D denoted for domain 1 to 4, and ROOT denoted the case name root. The output/ may be sub-divided into months and seasons:    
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