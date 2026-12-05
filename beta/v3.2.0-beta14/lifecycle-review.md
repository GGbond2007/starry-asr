# beta14 语音识别服务生命周期修复

项目基线为 beta13 / versionCode 195。本次生产源码只替换 OfflineRecognitionService.java，并递增版本至 beta14 / 196。用户词典、提示词、无障碍语音输入服务、识别引擎实现、配置、Manifest 和文件转写均不修改。

## 已确认的代码问题

旧版跨会话共享 recording/cancelled/audioRecord，循环未核验会话身份；cancel 在 300ms 后释放全局录音器并回调 error，可能与新一轮录音交错。负 AudioRecord.read 返回会无限重试。SDK accept 在采集线程执行时，延迟可能阻止录音线程走到 finally。短音频提前返回、晚到初始化、旧 results/RMS 和延迟前台操作也有资源或会话边界缺口。endOfSpeech 等到最终文本修正后才发，录音通知同时维持到结果返回。

## 修复

每次请求独立持有 callback、generation、状态与 AudioRecord。短帧非阻塞采集与串行流式 SDK 工作线程分离；采集结束先释放录音器并通知结束讲话，再等待 SDK/LLM。停止会有界排空缓冲，精确保存尾帧到批量 PCM、流式及原有分段路径，不进行静音剪裁。取消、客户端断开、解绑、销毁均按会话清理。旧任务无法操作新资源或返回旧结果；已有 Sherpa 重启规避仅作用于匹配的旧会话代际。

API31+同步创建带调用方 AttributionSource 的 Context，并通过公开的 AudioRecord.Builder.setContext 使用；旧系统保留原构造。归属创建失败时直接报权限错误，不回退到不带归属的录音。回调失联时，若尚未终态且仍拥有当前会话，立即通过 error 让框架清理；cancel 不发送 error，因为框架会自行重置。

## 官方依据

AOSP RecognitionService 源码：https://android.googlesource.com/platform/frameworks/base/+/master/core/java/android/speech/RecognitionService.java

- dispatchCancel 在 onCancel 返回后调用 dispatchClearCallback。
- Callback.error/results 排队 MSG_RESET，endOfSpeech 本身不清理会话或开始的数据交付标记。
- createContext 识别调用方 nextAttributionSource；已创建调用方上下文时，checkPermissionAndStartDataDelivery 将录音归属交由具体录音器负责。
- getAttributionContextForCaller 不是 SDK 公共方法。本项目只使用 compileSdk34 android.jar 已核对的公开 API：getCallingAttributionSource、ContextParams.Builder、Context.createContext、AudioRecord.Builder.setContext。

## 验证边界

实际修改后的服务源码与 Android/引擎桩共同编译，37 个测试在独立 JVM 进程运行，完整结果见 lifecycle-tests.json。包括逐实例单次释放、精确尾帧、初始化与 stop/cancel 交错、SDK accept/close 堵塞时的麦克风释放、LLM 等待、过期结果、客户端失联、解绑销毁、旧前台/Sherpa 回调、API35调用归属/API23旧路径、权限失败、空读健康超时和持续静音 PCM 不被截断。

5 秒健康超时只针对连续没有返回任何音频字节；静音 PCM 仍是正常数据，无总录音时长上限。没有这次故障的现场日志，也未直接装机运行第三方应用做端到端复现，不将桩测试当真机测试。硬件驱动的原生 start/stop/release 延迟、调用方根本不发送 stop/cancel、系统图标的历史展示策略仍需真机观察。