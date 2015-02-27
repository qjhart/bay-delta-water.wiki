## Processing Steps

The 

```{bash}
declare -a parms=(ETo Rso K Rso Rnl Tn Tx U2 day_dew_pnt_ns); printf "%s," ${parms[*]} | sed -e s/,$//; for y in `seq 2007 2014`; do for d in $(seq `date --date="${y}-04-01" +%j` `date --date="${y}-11-01" +%j`); do m=`date --date="${y}-01-01 - 1 days + $d days" --iso`;  echo $m; in=`printf "%s@${m}," ${parms[*]} | sed -e s/,$//`; r.stats -1 -g -n fs=',' input=${in} | sed -e "s/^/${m},/"; done; done > ~/bay-delta-weather.csv
```

To recover the elevation and pyschometric_constant

```{bash}
declare -a parms=(Z psychrometric_constant); printf "%s," ${parms[*]} | sed -e s/,$//; in=`printf "%s@2km," ${parms[*]} | sed -e s/,$//`; r.stats -1 -g -n fs=',' input=${in} > ~/2km.csv
```
