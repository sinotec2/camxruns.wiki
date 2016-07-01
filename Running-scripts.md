
***
##newCAMx.bs    
The following script will help doing the monthly excecution of CAMx. The script is with 4 arguments:    
1.0 or 1 for restart CAMx(if 0, CAMx will begins from an clean status, if 1 is the case, last month results.)    
2.beginning YR (2 digits)    
3.month MM(2 digits,will direct to different directory of met. files)    
4.root of CAMx run(will direct to different source file(s))    
> \#new CAMx.in T/F YY MM ROOT    
> MM=$3    
> M1=\`expr$3 - 1\`    
> test $M1 -eq 00 && M1="12"    
> YB=$2    
> test $M1 -eq 12 && YB=\`expr $2 - 1\`    
> test $M1 -lt 10 && M1="0"$M1    
> test $YB -lt 10 && YB="0"$YB    
> DB=\`days_of_month $M1\`    
> DE=\`days_of_month $MM\`    
> cp [CAMx.in.BLANK](https://github.com/sinotec2/camxruns/blob/master/CAMx.in.BLANK) CAMx.in    
> test $1 -eq 1 && \`sed -i '9s/LRST/true/'  CAMx.in\`    
> test $1 -eq 0 && \`sed -i '9s/LRST/false/' CAMx.in\`    
> for cmd in "s/YY/"/ "s/MM/"/ "s/MM/"/ "s/ROOT/"/ "s/YB/"$YB/ \    
>  "s/M1/"$M1/ "s/M1/"$M1/ "s/DB/"$DB/ "s/DE/"$DE/ ;do    
> sed -i $cmd CAMx.in    
> done    
> camx600i    
> exit 0    

##Successive runs
The monthy runs will be ended at 20:00 in the last day and shifted to the new month. By following script the iteration will be done for a whole year.
> nohup newCAMx.bs 0 10 01 $1   
> for mm in {02..12};do   
> nohup newCAMx.bs 1 10 $mm $1   
> done    

***




