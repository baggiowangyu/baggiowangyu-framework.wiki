我们在下载FFmpeg的SDK之后，会发现FFmpeg里面有几个导出库文件：
* **libavformat：**用于各种视音频封装格式的生成和解析，包括获取解码所需信息，以生成解码上下文结构和读取视音频帧等功能；视音频的格式解析协议，为libavcodec分析码流提供独立的音频或视频码流源；
* **livavcodec：**用于各种类型声音/图像编解码；该库是视音频编解码的核心，实现了市面上可见的绝大部分解码器的功能；libavcodec库被其他各大解码器，如：ffdshow、Mplayer等所引用；
* **libavdevice：**硬件采集、加速、显示；操作计算机中常用的音视频捕获或输出设备，如：ALSA、AUDIO_BEOS、JACK、OSS、1394、VFW等。
* **libavfilter：**
* **libavutil：**
* **libavresample：**
* **libswscale：**
* **libswresample：**
* **libpostproc：**（同步、）
* **ffmpeg：**项目的主程序，可用于格式转换、解码、电视卡即时编码等；
* **ffserver：**一个HTTP多媒体实时广播串流服务器
* **ffplay：**一个简单的媒体播放器，使用ffmpeg库解析和解码，通过SDL显示。