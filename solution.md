## In Search of the Four Kings

(fig.1) game #11853 solver log

```
 depth=  1  score=113 168 121  stats[mid]=    0     0  stk=    1  p=     1  cnt=     9
 depth=  2  score=109 168 121  stats[mid]=    0     0  stk=    8  p=     9  cnt=    70
 depth=  3  score=106 168 121  stats[mid]=    0     0  stk=   42  p=    51  cnt=   398
 depth=  4  score=103 168 121  stats[mid]=    0     0  stk=  179  p=   230  cnt=  1813
 depth=  5  score=100 168 120  stats[mid]=    0     0  stk=  667  p=   897  cnt=  4518
 depth=  6  score= 91 112 120  stats[mid]=  157   131  stk= 1475  p=  2372  cnt=  9094
 depth=  7  score= 82 104 113  stats[mid]=  507   437  stk= 2134  p=  4506  cnt= 14297
 depth=  8  score= 77 101 105  stats[mid]=  791   737  stk= 2013  p=  6519  cnt= 14411
 depth=  9  score= 72  98 102  stats[mid]=  894  1071  stk= 2323  p=  8842  cnt= 16521
 depth= 10  score= 70  90  99  stats[mid]=   85    32  stk= 2394  p= 11236  cnt= 19903
 depth= 11  score= 68  77  91  stats[mid]=  494   758  stk= 2079  p= 13315  cnt= 23382
 depth= 12  score= 66  72  78  stats[mid]=  642  1040  stk= 2074  p= 15389  cnt= 26559
 depth= 13  score= 63  67  73  stats[mid]= 1694  1522  stk= 2486  p= 17875  cnt= 32338
 depth= 14  score= 59  64  68  stats[mid]= 1634  3881  stk= 2832  p= 20707  cnt= 41644
 depth= 15  score= 55  62  65  stats[mid]= 2474  3524  stk= 2131  p= 22838  cnt= 33944
 depth= 16  score= 52  59  63  stats[mid]= 1993  1919  stk= 3623  p= 26461  cnt= 59025
 depth= 17  score= 37  55  60  stats[mid]= 1361  1466  stk= 3780  p= 30241  cnt= 60036
 depth= 18  score= 35  51  56  stats[mid]= 1404  2442  stk= 3172  p= 33413  cnt= 51083
 depth= 19  score=  0  50  52  stats[mid]= 1123  1206  stk= 2633  p= 36046  cnt= 11602

0:123 1:120 2:112 3:110 4:106 5:103 6:103 7:90 8:80 9:75 10:74 11:69 12:67 13:65 14:64 15:62 16:53 17:38 18:37
```

`stk` is the count of how may layout entries are on the stack. `p` is the size of the position hash. This includes the stack. `cnt` is how many new layouts were created with the current `stk` of entries and placed on nextstack with the keys staged. `depth` is the current level of the `search()`. Each time the `stack` is exhausted, the depth is increased and the next level of search begins. `score` shows the loscore, midscore and hiscore of all the candidate entries on the nextstack. `stats[mid]` shows how many entries were at the cutoff  score (midscore) of the 2000 low score limit for nextstack. The second column shows the number of entries that didn't make the cut for the next higher score (midscore+1). 

Examining depth=17 show that the current `stk` of 3780 entries, being used by the current search, generated 60036 new layouts. The mid`score` cut-off to qualify for the position hash is 55. In the last line of the log, notice the list of key:value pairs and locate the entry 17:38. The 38 is the score the solution had at depth 17 and is only one above the loscore of 37. Also note that the `stk` count at depth=18 is only 3172, so that means that (60036 - 3172) = 56864 entries did not qualify for the position hash.


--------

11853,19,2,w7,

No | SN^ | Move | To | Autopaly to home
---:| --- | --- | --- |:---: 
 1|5a|TS|f|AD
 2|7b|6C|f|AH-2H;AS
 3|12|JS|QD|
 4|27|QD-JS|KC|2D
 5|2h|3D|h|
 6|8c|7S|f|
 7|8d|8S|f|AC-4C;3H;2S
 8|85|9C|TD|4D-5D;3S-4S
 9|32|8C|e|4H-5H
10|d3|8S|9H|
11|4d|KS|f|5C-6C
12|42|7H|8C|
13|6h|7C|h|
14|68|JC|e|
15|58|TD-9C|JC|
16|6b|JD|f|6D-7D;5S-6S
17|17|TH|JS|8C;6H-9H;7S-8S
18|72|KC-TH|e|
19|7c|TC|f|8D-KD;9C-KC;TH-KH;9S-KS
^Standard Notation


[« Create an Entry Key](entry.md)
[« It All Depends on the Star Routine](star.md)
