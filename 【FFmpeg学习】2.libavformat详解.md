Libavformat是一个用来处理各种媒体容器格式的库。

它有两个主要的目的：
* 解封装（demuxing）：将媒体文件拆分成复合流（component streams）；
* 封装（muxing）：解封装的逆向过程；将提供的媒体数据写入特定的格式容器；

它还有一个引用 lavf_io “IO module”可以支持一系列数据协议的接入（例如：file，tcp，http以及其他）。
在使用