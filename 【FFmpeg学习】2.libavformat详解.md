Libavformat是一个用来处理各种媒体容器格式的库。


它有两个主要的目的：
* 解封装（demuxing）：将媒体文件拆分成复合流（component streams）；
* 封装（muxing）：解封装的逆向过程；将提供的媒体数据写入特定的格式容器；


它还有一个引用 lavf_io “IO module”可以支持一系列数据协议的接入（例如：file，tcp，http以及其他）。
在使用libavformat之前，我们需要调用av_register_all()来注册所有支持的封装器（muxers）、解封装器（demuxers）和协议栈（protocols）。
即时我们确认不使用libavformat的网络功能，我们也应该调用avformat_network_init()函数。


一个被支持的输入格式应该被AVInputFromat结构体所描述。相反的一个输出格式也应该被一个结构体——AVOutputFormat所描述。
我们可以通过调用av_iformat_next()函数和av_oformat_next()函数来枚举所有注册过的输入/输出格式。
协议层不在公开的API中，所以我们只能通过调用avio_enum_protocols()函数来获取被支持的协议的名字。


lavf主结构AVFormatContext既被封装过程使用，也被解封装过程使用。它输出了所有关于文件被读写的信息。
像所大多数Libavformat结构体一样，它的大小并不是公开API的一部分，所以它不能在栈空间中被分配，也不能通过av_malloc()函数直接分配。
我们使用acformat_alloc_context()函数来创建一个AVFormatContext结构体（其它函数，例如avformat_open_input()也能为我们实现这一功能）。


最重要的是，一个AVFormatContext结构包含：
* AVFormatContext::iformat 引用表示“输入”，AVFormatContext::oformat引用表示“输出”。它既可以自动检测，又可以是用户设置的；但是“输出”总是被用户设置的；
* AVFormatContext::streams 引用表示AVStream结构的数组，表示了存储在文件中的所有的基本流信息。AVStreams通常是指这个数组的索引；
* AVFormatContext::pb 引用表示“输入/输出上下文”。它要么被lavf打开，要么在输入时被用户设置。作为输出的时候总是被用户设置（除非我们正在处理一个AVFMT_NOFILE格式）；