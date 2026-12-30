# CODE_MAP · XTCVideoChat

- 包名：`com.xtc.videochat`
- 版本：`7.1.08.Develop_AW_VideoChat_J696_Gd2e550e` ｜ 应用名：视频通话
- 源码目录：`sys/XTCVideoChat/sources`
- java 文件数：4528

## 入口 / 组件
- LAUNCHER Activity：无（系统服务型/无界面，或静态注册被剥离）

### activity（11）
- 导出：3，其中无权限保护：3
- `com.xtc.ui.widget.selfstart.SelfStartActivity`
- `com.xtc.ui.widget.privacy.PrivacyUriActivity`
- `com.xtc.compliance.permission.view.manage.ManagePermissionActivity` actions=ACTION_MANAGE_PERMISSION
- `com.xtc.compliance.permission.view.request.RequestPermissionActivity` actions=ACTION_REQUEST_PERMISSION
- `com.xtc.videochat.newModule.ChatCallPermissionActivity`
- `com.xtc.videochat.permission.PermissionActivity`
- `com.xtc.videochat.module.ParameterActivity` [exported] actions=ParameterActivity
- `com.xtc.videochat.newModule.VoiceChatMainActivity`
- `com.xtc.videochat.module.VideoChatMainActivity`
- `com.xtc.videochat.newModule.StartChatCallActivity` [exported] actions=START_CHAT_CALL
- `com.xtc.videochat.module.StartVideoChatActivity` [exported] actions=START_VIDEO_CHAT

### service（3）
- 导出：1，其中无权限保护：1
- `com.xtc.bigdata.collector.exception.CrashIntentService`
- `com.xtc.videochat.service.KeepAliveService`
- `com.xtc.videochat.VoiceAssistant.VoiceAssistantService` [exported] actions=directive

### receiver（3）
- 导出：3，其中无权限保护：3
- `com.xtc.bigdata.monitor.receiver.MonitorStartReceiver` [exported] actions=watchdogs,ACTION_CHANGE_REGION
- `com.xtc.videochat.receiver.VideoChatMainReceiver` [exported] actions=BATTERY_CHANGED,KILL_APP,BT_SHUT_DOWN
- `com.xtc.videochat.receiver.VideoChatImReceiver` [exported] actions=data

### provider（1）
- 导出：1，其中无权限保护：1
- `com.xtc.dns.provider.HttpDnsContentProvider` [exported]

## 包结构（Top 25）
- `com.netease.nrtc`：413
- `com.tencent.liteav`：304
- `b.c.a`：236
- `com.j256.ormlite`：179
- `b.h.z`：158
- `com.qiniu.android`：151
- `b.b.a`：140
- `io.agora.base`：135
- `io.agora.rtc2`：126
- `org.conscrypt`：123
- `a.b.f`：118
- `b.a.a`：106
- `a.b.g`：104
- `com.xtc.ultraframework`：104
- `b.f.a`：101
- `d.a`：91
- `com.xtc.videochat`：81
- `com.google.gson`：73
- `b.h.o`：68
- `okhttp3`：51
- `b.h.c`：44
- `com.xtc.funlist`：40
- `b.h.g`：38
- `g.o.e`：36
- `a.b.c`：34

## 关注类（按名字命中支付/安全/上传/安装/连接等关键词，前 60）
- `com.google.gson.internal.PreJava9DateFormatProvider`
- `com.google.gson.reflect.TypeToken`
- `com.google.gson.stream.JsonToken`
- `com.google.webp.libwebpJNI`
- `com.j256.ormlite.sqlcipher.DatabaseEncrypted`
- `com.j256.ormlite.stmt.PreparedUpdate`
- `com.j256.ormlite.stmt.UpdateBuilder`
- `com.j256.ormlite.stmt.mapped.MappedUpdate`
- `com.j256.ormlite.stmt.mapped.MappedUpdateId`
- `com.netease.nrtc.base.JniUtils`
- `com.netease.nrtc.base.jni.JniCommon`
- `com.netease.nrtc.base.profiler.CpuMonitor`
- `com.netease.nrtc.engine.rawapi.RtcAuthEncryptType`
- `com.netease.nrtc.engine.rawapi.RtcServerRecordMode`
- `com.netease.nrtc.sdk.video.CameraCapturer`
- `com.netease.nrtc.utility.NativeVersion`
- `com.netease.nrtc.video.VideoNative`
- `com.netease.nrtc.video.codec.WrappedNativeFrame`
- `com.netease.nrtc.video.render.NativeVideoRenderer`
- `com.netease.nrtc.voice.VoiceEngineNative`
- `com.qiniu.android.collect.UploadInfoReporter`
- `com.qiniu.android.dns.Record`
- `com.qiniu.android.dns.RecordSorter`
- `com.qiniu.android.http.dns.HttpDns`
- `com.qiniu.android.http.metrics.UploadMetrics`
- `com.qiniu.android.http.metrics.UploadRegionRequestMetrics`
- `com.qiniu.android.http.metrics.UploadSingleRequestMetrics`
- `com.qiniu.android.http.metrics.UploadTaskMetrics`
- `com.qiniu.android.http.networkStatus.UploadServerNetworkStatus`
- `com.qiniu.android.http.request.IUploadRegion`
- `com.qiniu.android.http.request.IUploadServer`
- `com.qiniu.android.http.request.UploadRequestInfo`
- `com.qiniu.android.http.request.UploadRequestState`
- `com.qiniu.android.http.serverRegion.UploadDomainRegion`
- `com.qiniu.android.http.serverRegion.UploadServer`
- `com.qiniu.android.http.serverRegion.UploadServerFreezeManager`
- `com.qiniu.android.http.serverRegion.UploadServerFreezeUtil`
- `com.qiniu.android.storage.BaseUpload`
- `com.qiniu.android.storage.ConcurrentResumeUpload`
- `com.qiniu.android.storage.FileRecorder`
- `com.qiniu.android.storage.FormUpload`
- `com.qiniu.android.storage.PartsUpload`
- `com.qiniu.android.storage.PartsUploadPerformer`
- `com.qiniu.android.storage.PartsUploadPerformerV1`
- `com.qiniu.android.storage.PartsUploadPerformerV2`
- `com.qiniu.android.storage.Recorder`
- `com.qiniu.android.storage.UpCancellationSignal`
- `com.qiniu.android.storage.UpToken`
- `com.qiniu.android.storage.UploadBlock`
- `com.qiniu.android.storage.UploadData`
- `com.qiniu.android.storage.UploadInfo`
- `com.qiniu.android.storage.UploadInfoV1`
- `com.qiniu.android.storage.UploadInfoV2`
- `com.qiniu.android.storage.UploadManager`
- `com.qiniu.android.storage.UploadOptions`
- `com.qiniu.android.storage.UploadSource`
- `com.qiniu.android.storage.UploadSourceFile`
- `com.qiniu.android.storage.UploadSourceStream`
- `com.qiniu.android.storage.UploadSourceUri`
- `com.qiniu.android.storage.serverConfig.ServerConfigMonitor`

