*      [avrg2grads jobs](https://github.com/sinotec2/camxruns/wiki/GrAds-diagrams-for-camxruns/_edit#avrg2grads)    
*      [pdf_all](https://github.com/sinotec2/camxruns/wiki/GrAds-diagrams-for-camxruns/_edit#pdf_all)    


###avrg2grads jobs
This tool transform the CAMx AVRG formatted output file into the GrAds .dat file and correlative .ctl file.   
####[avrg2grads.f](https://github.com/sinotec2/camxruns/blob/master/avrg2grads.f)    
The arguments for avrg2grads are AVRG(CAMx result) NSPEC(# of spec in AVRG) HR(average hours in .ctl)   
####batch mode usage   
The batch mode usage of avrg2grads and relavent .gs such as:

> `$for i in 5 6;do **avrg2grads **1309_Hs.S.grd02LD $i 24;done`   
> `$for i in 4G 4C 6C 4C4G 6C4G;do export a=$i'.S.grd02DM';grads -p -b -c 'run ../avrg2grads.gs '$a' O3 31';mv 31DEC2010O3.png 31DEC2010O3_$i.png;done`   
> `$for s in O3D O3_8D PM25D PM10D;do for i in 4G 4C 6C 4C4G 6C4G;do export a=$i'.S.grd02DM';grads -p -b -c 'run ../avrg2grads.gs '$a' '$s' 31';mv '31DEC2010'$s'.png' '31DEC2010'$s'_'$i'.png';done;done`   
> `$for s in PM25D PM10D;do for i in 4G 4C 6C 4C4G 6C4G;do export a=$i'.S.grd02DT';grads -p -b -c 'run ../avrg2grads.gs '$a' '$s' 31';mv '31DEC2009'$s'.png' '31DEC2009'$s'_'$i'.png';done;done`

####
The resultant files are in PNG format and may convert and merge into pdf format by using commands:
> `$convert $j.png $j.pdf`    
> `$pdf_all "$j" $MON$spe`    

where `convert` is the kernel command and `pdf_all` is the pdf_merging script.   
###pdf_all
> `#note! the argument must be quoted as ""`
> `first=1`
> `for i in $(ls  ".pdf"|cut -d'.' -f 1) ;do`
> `if [ "$first" == "1" ]; then`
>         `cp -f $i".pdf" result.pdf`
>         `first=0`
> `else`
>      `gs -dBATCH -dNOPAUSE -q -sDEVICE=pdfwrite -sOutputFile=tmp.pdf result.pdf $i".pdf"`
>      `mv tmp.pdf result.pdf`
> `fi`
> `echo $first"  "$i`
> `done`
> `mv result.pdf .pdf`

