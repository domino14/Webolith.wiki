```
sqlite> .headers on
sqlite> .mode csv
sqlite> .output 7.csv
sqlite> select alphagram Alphagram, ('q' || (difficulty-1)) quantile from alphagrams where length = 7;
```

and same for 8s.