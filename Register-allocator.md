Compiler optimization

### Graph Coloring

  * live range
  * interfere graph
  * coalesce
  * $O(n^2)$

### Linear Scan

  * [Linear Scan Register Allocation](https://www2.seas.gwu.edu/~hchoi/teaching/cs160d/linearscan.pdf), MASSIMILIANO POLETTO and VIVEK SARKAR
  * $O(n)$
  * live intervals

```rb
LinearScanRegisterAllocation
  active <- {}
  foreach live interval i, in order of increasing start point
    ExpireOldIntervals(i)
    if length(active) == R then
      SpillAtInterval(i)
    else
      register[i] <- a register removed from pool of free registers
      add i to active, sorted by increasing end point

ExpireOldIntervals(i)
  foreach interval j in active, in order of increasing end point
    if endpoint[j] >= startpoint[i] then  # > が正しい気がする。
      return
    remove j from active
    add register[j] to pool of free registers

SpillAtInterval(i)
  spill <- last interval in active
  if endpoint[spill] > endpoint[i] then
    register[i] <- register[spill]
    location[spill] <- new stack location
    remove spill from active
    add i to active, sorted by increasing end point
  else
    location[i] <- new stack location
```


  * [Linear Scan Register Allocation for the Java HotSpot™ Client Compiler](http://www.christianwimmer.at/Publications/Wimmer04a/Wimmer04a.pdf), Christian Wimmer  
  * [Linear Scan Register Allocation on SSA Form](http://www.christianwimmer.at/Publications/Wimmer10a/Wimmer10a.pdf), Christian Wimmer, Michael Franz
  * [Improvements to Linear Scan register allocation](https://llvm.org/ProjectsWithLLVM/2004-Fall-CS426-LS.pdf)
    * IRの1命令を4つのスロット：load, use, def, storeに分けて、live rangeを調べる
    * Spill用レジスタを予め確保しない
    * Spillレジスタのロード／ストアを命令と融合


### Second Chance Binpacking

.
