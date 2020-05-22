
***
## `newCAMx.bs`    
The following script will help doing the monthly excecutions of CAMx. The script is with 4 arguments:    
1.0 or 1 for restart CAMx(if 0, CAMx will begins from an clean status, if 1 is the case, last month results.)    
2.beginning year (2 digits)    
3.month MM(2 digits,will direct to different directory of met. files)    
4.root of CAMx run(will direct to different source file(s))    
A ["BLANK" CAMx.in file](https://github.com/sinotec2/camxruns/blob/master/CAMx.in.BLANK) is copied to working directory and substitutions are `sed`'ed for certain items to fit the desired running. The other unchanged setting may not be touched for comparison purpose. Lastly, the main execution file `camx600i` is version and machine dependent and must be prepared beforehand.
> \#new CAMx.in T/F YY MM ROOT    
> MM=$3    
> M1=\`expr$3 - 1\`    
> test $M1 -eq 00 && M1="12"    
> YB=$2    
> test $M1 -eq 12 && YB=\`expr $2 - 1\`    
> test $M1 -lt 10 && M1="0"$M1    
> test $YB -lt 10 && YB="0"$YB    
> DB=\`[`days_of_month`](https://github.com/sinotec2/camxruns/blob/master/days_of_month) $M1\`    
> DE=\`[`days_of_month`](https://github.com/sinotec2/camxruns/blob/master/days_of_month) $MM\`    
> cp [CAMx.in.BLANK](https://github.com/sinotec2/camxruns/blob/master/CAMx.in.BLANK) CAMx.in    
> test $1 -eq 1 && \`sed -i '9s/LRST/true/'  CAMx.in\`    
> test $1 -eq 0 && \`sed -i '9s/LRST/false/' CAMx.in\`    
> for cmd in "s/YY/"/ "s/MM/"/ "s/MM/"/ "s/ROOT/"/ "s/YB/"$YB/ \    
>  "s/M1/"$M1/ "s/M1/"$M1/ "s/DB/"$DB/ "s/DE/"$DE/ ;do    
> sed -i $cmd CAMx.in    
> done    
> `camx600i`    
> exit 0    

[`days_of_month`](https://github.com/sinotec2/camxruns/blob/master/days_of_month) is a tiny script to obtain the number of days for specific month.    

##Successive runs
The monthly runs will be ended at 20:00 in the last day and shifted to the new month. By following script the successive executions are done for a whole year.
> nohup newCAMx.bs 0 10 01 $1   
> for mm in {02..12};do   
> nohup [`newCAMx.bs`](https://github.com/sinotec2/camxruns/wiki/Running-scripts#newcamxbs) 1 10 $mm $1   
> done    

##Checking the proceeding of running    
Since the standard outputs are tedious and rapid-changing, specially tool `gtime` is useful to check the execution status:
> [kuang@master 2010]$ cat `gtime`    
tail -n1000 $1/nohup.out |grep "Date/time:"     

where the only one argument($1) is the working directory, and the result may like:    
>[kuang@master 2010]$ !gt    
`gtime` .    
Date/time: 10/04/30 19:00:00    
Date/time: 10/04/30 19:12:00    
Date/time: 10/04/30 19:24:00    
Date/time: 10/04/30 19:36:00    
Date/time: 10/04/30 19:48:00    
Date/time: 10/04/30 20:00:00    

***




