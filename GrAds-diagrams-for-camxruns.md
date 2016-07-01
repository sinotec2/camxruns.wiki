##avrg2grads
This tool transform the CAMx AVRG formatted output file into the GrAds .dat file and correlative .ctl file.   
The arguments for 
The batch mode usage of avrg2grads and relavent .gs such as:

> `$for i in 5 6;do **avrg2grads **1309_Hs.S.grd02LD $i 24;done`   
> `$for i in 4G 4C 6C 4C4G 6C4G;do export a=$i'.S.grd02DM';grads -p -b -c 'run ../avrg2grads.gs '$a' O3 31';mv 31DEC2010O3.png 31DEC2010O3_$i.png;done`   
> `$for s in O3D O3_8D PM25D PM10D;do for i in 4G 4C 6C 4C4G 6C4G;do export a=$i'.S.grd02DM';grads -p -b -c 'run ../avrg2grads.gs '$a' '$s' 31';mv '31DEC2010'$s'.png' '31DEC2010'$s'_'$i'.png';done;done`   
> `$for s in PM25D PM10D;do for i in 4G 4C 6C 4C4G 6C4G;do export a=$i'.S.grd02DT';grads -p -b -c 'run ../avrg2grads.gs '$a' '$s' 31';mv '31DEC2009'$s'.png' '31DEC2009'$s'_'$i'.png';done;done`

The resultant files are in PNG format and may convert and merge into pdf format by using commands:
