## 记录

## 重要链接
### 音频增益
- android实例:[webrtc_apm](https://github.com/xiongziliang/webrtc_apm)
	- 结论：
		- 提供音频增益agc、降噪ns、回声消除aec、等示例；
		- 采样率仅支持“32000”、“16000”,且buf有指定长度，为160或者320，暂未发现支持44100hz
		- 相关模块从webRTC中提取
- 相关技术 **WebRTC**：
	- webrtc是谷歌收购并开源的一个支持实时音视频对话的技术
	- [Webrtc 研究：Android编译](https://www.jianshu.com/p/299fdd112d59) 
	- android实例:[starrtc-android-demo](https://github.com/starrtc/starrtc-android-demo)

- 相关技术 **Zoom**：
	- 与WebRTC都属于视频会议、实时音视频通话
	- “为什么Zoom不使用WebRTC?”
		- Zoom Web客户端中使用“WebSockets来传输数据”


### MVP-Clean
- [Google 官方](https://github.com/googlesamples/android-architecture/tree/todo-mvp-clean/)
- 对上面一篇的中文解释[Android MVP-clean 基础概念的理解](https://www.jianshu.com/p/552c3a1c5fe5)
- [3分钟理解android-architecture 之 todo-mvp-clean](https://www.jianshu.com/p/e0258ce7d392)
- [在抛弃 MVP-Clean 后，我自主设计并开源了 Viabus 架构](https://yq.aliyun.com/articles/646281)
- [MVP模式和Clean模式](https://www.cnblogs.com/wenjiang/p/7681349.html)

### MediaCodec
- [解码aac文件到AudioTrack进行播放](https://github.com/taehwandev/MediaCodecExample)
- [使用MediaCodec实现PCM文件格式编码（压缩）成AAC格式](https://blog.csdn.net/u012173922/article/details/79034688)(`TODO: 验证生成的aac存在问题`)
- [音视频学习系列第（七）篇---MediaCodec的使用](https://www.jianshu.com/p/faef71d56067)(简介比较清楚，架构介绍)
- [Android平台MediaCodec避坑指北](https://www.jianshu.com/p/5d62a3cf0741)

### JNI
- [JNI tips](https://developer.android.com/training/articles/perf-jni#faq-how-do-i-share-raw-data-with-native-code)
- [JNI开发中，你需要知道的一些建议](https://www.jianshu.com/p/09effb7ecde4)(对`JNI tips`的一篇比较好的翻译)
- [googlesamples android-ndk](https://github.com/googlesamples/android-ndk)