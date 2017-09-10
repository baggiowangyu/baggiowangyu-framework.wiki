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


lavf_options 传递配置信息给（解）封装器；它可能使用avoptions机制去设置lavf封装器和解封装器。
一般（格式独立）的libavformat配置由AVFormatContext来提供，他们在用户程序在一个分配了内存空间的AVFormatContext或通过调用avformat_get_class()函数得到的AVClass结构上调用av_opt_next()/av_opt_find()来检查这些配置。
当且仅当AVInputContext::priv_class或AVOutputContext::priv_class对应的域非空时，私有的（特殊格式）设置由AVFormatContext::priv_data提供。
进一步的设置，当AVClass不为空时，可以由AVFormatContext::pb “输入/输出上下文”来提供。


### URL相关
libavformat的URL字符串由一个“协议头”，一个“:”和一个协议相关字符串组成。不使用协议头和冒号“:”来表示本地文件是支持的，但是不提倡。推荐使用“file:”用作本地文件的协议头。

协议字符串不从没有检查过的、不受信任的源处获得，这是非常重要的。

注意：有一些协议是非常强大的，允许接入到本地和远程文件，目前为止它们中的一部分可以连接到本地音频设备和视频设备上。


### lavf_decoding 解封装
解封装器读取一个媒体文件并且将它分解成大块数据。
一个AVPacket（包）包含了一个或更多的属于一个基本流的编码帧。
在lavf API中，avformat_open_input()函数用于打开一个文件，av_read_frame()函数用于读取一个单独的包，最后调用avformat_close_input()函数清理资源。


lavf_decoding_open 操作一个媒体文件
打开一个文件至少需要它的URL，URL作为参数传入avformat_open_input()函数，具体代码可参考下面：

        const char *url = "file:in.mp3";
        AVFormatContext *s = NULL;
        int ret = avformat_open_input(&s, url, NULL, NULL);
        if (ret < 0)
            abort();

上面的代码试图申请一个AVFormatContext，打开指定文件（自动识别格式）并且读取头部，导出信息，并存储到变量s中。
有些格式没有头部或者没有存储足够的信息，所以推荐调用avformat_find_stream_info()函数尝试读取并且解码少量帧来寻找丢失的信息。

在一些情况下