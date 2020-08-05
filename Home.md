## 记录

### NEON运行无法提升效率的一些了解
- 问题：效率无法提升，无法跑出指定的结果
- 原因：当前CPU不支持。在Features中得到CPU特性为**AArch64**，**AArch64**是ARMv8的一种执行状态，而NEON要求为**ARMv7-A**

```
130|meizu16sPro:$ cat /proc/cpuinfo
Processor	: AArch64 Processor rev 14 (aarch64)
processor	: 0
BogoMIPS	: 38.40
Features	: fp asimd evtstrm aes pmull sha1 sha2 crc32 atomics fphp asimdhp cpuid asimdrdm lrcpc dcpop
CPU implementer	: 0x51
CPU architecture: 8
CPU variant	: 0xd
CPU part	: 0x805
CPU revision	: 14

```

- 什么样的CPU架构支持**NENO**？
        - neon：是一个指令集，需要CPU支持
	- NEON技术仅仅适用于**ARM Cortex-A系列处理器**
	- 而ARM Cortex-A系列处理器**基于ARMv7-A架构**
	- **ARM Cortex-A系列处理器**：Cortex-A5, Cortex-A7，Cortex-A8, Cortex-A9, Cortex-A15
	- [NEON简单介绍](https://www.cnblogs.com/mfrbuaa/p/4009360.html)

- Android 目前支持的7种CPU架构：
	- armeabi、armeabi-v7a、**arm64-v8a**、x86、x86_64、mips、mips64

- 市场占有率：
	- arm64-v8a: 目前主流版本
	- armeabi-v7a: 一些老旧的手机
	- x86 / x86_64: x86 架构的手机都会包含由 Intel 提供的称为 Houdini 的指令集动态转码工具，实现对 arm .so 的兼容，再考虑 x86 1% 以下的市场占有率，x86 相关的两个 .so 也是可以忽略的
	- armeabi /mips / mips64: NDK 以前支持 ARMv5 (armeabi) 以及 32 位和 64 位 MIPS，但 NDK r17 已不再支持，极少用于手机可以忽。

``` 
x86 / x86_64/armeabi/mips / mips6 的架构，基本可以不不考虑了，它们的占有量应
很少很少了，arm64-v8a作为最新一代架构，应该是目前的主流，armeabi-v7a只存在少部分
老旧手机。
```

- 项目适配原则：
	- 低CPU架构手机运行只适配高CPU架构的app会崩溃
		- armeabi-v7a 手机运行 arm64-v8a的APP
	- 高CPU架构手机运行低CPU架构的APP正常
		- arm64-v8a 手机运行 armeabi-v7a的APP

- 参考：
        - [为何大厂APP如微信、支付宝、淘宝、手Q等只适配了armeabi-v7a/armeabi？](https://juejin.im/post/6844904148589084680)
	- [Google解析cpu_features](https://github.com/google/cpu_features)
	- [官网hello-neon](https://github.com/android/ndk-samples/tree/master/hello-neon) 
	- [**NDK r17c** 开始取消了对 ARMv5 (armeabi)、MIPS 和 MIPS64 的支持](https://developer.android.com/ndk/downloads/revision_history)
	- [清单，为什么armeabi设备不支持armeabi-v7a app?](https://blog.csdn.net/u011733020/article/details/84107354)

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