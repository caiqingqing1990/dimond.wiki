## 内存溢出

查看  YGC 的频率 以及占比
 S0     S1     E      O      P     YGC     YGCT    FGC    FGCT     GCT
  0.00   0.00  60.90  34.01      ?     10    0.093     1    0.036    0.128
  0.00   0.00  60.90  34.01      ?     10    0.093     1    0.036    0.128
  0.00   0.00  60.90  34.01      ?     10    0.093     1    0.036    0.128
  0.00   0.00  60.90  34.01      ?     10    0.093     1    0.036    0.128


## 内存泄漏
jstat -gcutil 9432 1000 300  查看 FGC 的次数 和频率 很高

## 统计信息 可以看到 占用字节
 jmap -histo 9432

## heapdump 
jmap -dump:format=b,file=heap.hprof 9432
只导出存活的
jmap -dump:live,format=b,file=heapLive.hprof 2576  

## threaddump
jstack 2576 > thread.txt

[JVM 工具连接](http://blog.csdn.net/weitry/article/details/53284586)