# CODE_MAP · XTCIntelligentIdentify

- 包名：`com.xtc.intelligentIdentify`
- 版本：`6.5.51.Develop_Qcom_AW_IntelligentIdentify_J290_G377fb6f` ｜ 应用名：智能识物
- 源码目录：`sys/XTCIntelligentIdentify/sources`
- java 文件数：5029

## 入口 / 组件
- **LAUNCHER Activity**：`com.xtc.intelligentidentify.module.main.view.activity.MainActivity`

### activity（6）
- 导出：1，其中无权限保护：1
- `com.xtc.ui.widget.selfstart.SelfStartActivity`
- `com.xtc.ui.widget.privacy.PrivacyUriActivity`
- `com.xtc.architecture.mvp.PermissionListActivity`
- `com.xtc.intelligentidentify.module.main.view.activity.InitPermissionActivity`
- `com.xtc.intelligentidentify.module.main.view.activity.MainActivity` [exported] actions=MAIN,VIEW,smart
- `com.xtc.intelligentidentify.module.main.view.activity.AboutIntelligentIdentifyActivity`

### service（3）
- 导出：2，其中无权限保护：2
- `com.xtc.bigdata.collector.exception.CrashIntentService`
- `com.xtc.downloadlib.service.NetworkMonitorService` [exported]
- `com.xtc.intelligentidentify.VoiceAssistant.VoiceAssistantService` [exported] actions=directive

### receiver（2）
- 导出：2，其中无权限保护：2
- `com.xtc.bigdata.monitor.receiver.MonitorStartReceiver` [exported] actions=watchdogs,ACTION_CHANGE_REGION
- `com.xtc.intelligentidentify.receiver.IntelligentIdentifyImReceiver` [exported] actions=data

### provider（1）
- 导出：1，其中无权限保护：1
- `com.xtc.dns.provider.HttpDnsContentProvider` [exported]

## 包结构（Top 25）
- `android.support.v4`：440
- `com.bumptech.glide`：289
- `com.xtc.ui`：262
- `com.baidu.tts`：227
- `com.j256.ormlite`：179
- `android.support.v7`：177
- `rx.internal.operators`：163
- `com.google.protobuf`：151
- `com.qiniu.android`：151
- `org.conscrypt`：123
- `com.xtc.intelligentidentify`：109
- `com.airbnb.lottie`：108
- `com.xtc.utils`：104
- `com.xtc.im`：101
- `kotlin.collections`：99
- `com.xtc.httplib`：93
- `com.xtc.bigdata`：92
- `com.xtc.ultraframework`：90
- `kotlin`：90
- `kotlin.jvm.internal`：80
- `com.google.gson`：73
- `rx.internal.util`：68
- `kotlin.sequences`：67
- `android.support.design`：64
- `android.support.transition`：57

## 关注类（按名字命中支付/安全/上传/安装/连接等关键词，前 60）
- `android.support.v4.animation.AnimatorProvider`
- `android.support.v4.animation.AnimatorUpdateListenerCompat`
- `android.support.v4.animation.GingerbreadAnimatorCompatProvider`
- `android.support.v4.animation.HoneycombMr1AnimatorCompatProvider`
- `android.support.v4.app.BackStackRecord`
- `android.support.v4.content.AsyncTaskLoader`
- `android.support.v4.content.FileProvider`
- `android.support.v4.content.ModernAsyncTask`
- `android.support.v4.media.VolumeProviderCompat`
- `android.support.v4.media.VolumeProviderCompatApi21`
- `android.support.v4.net.DatagramSocketWrapper`
- `android.support.v4.os.AsyncTaskCompat`
- `android.support.v4.os.AsyncTaskCompatHoneycomb`
- `android.support.v4.os.CancellationSignal`
- `android.support.v4.os.CancellationSignalCompatJellybean`
- `android.support.v4.view.ActionProvider`
- `android.support.v4.view.AsyncLayoutInflater`
- `android.support.v4.view.ViewPropertyAnimatorUpdateListener`
- `android.support.v4.view.accessibility.AccessibilityNodeProviderCompat`
- `android.support.v4.view.accessibility.AccessibilityNodeProviderCompatJellyBean`
- `android.support.v4.view.accessibility.AccessibilityNodeProviderCompatKitKat`
- `android.support.v4.view.accessibility.AccessibilityRecordCompat`
- `android.support.v4.view.accessibility.AccessibilityRecordCompatIcs`
- `android.support.v4.view.accessibility.AccessibilityRecordCompatIcsMr1`
- `android.support.v4.view.accessibility.AccessibilityRecordCompatJellyBean`
- `android.support.v7.util.AsyncListUtil`
- `android.support.v7.util.BatchingListUpdateCallback`
- `android.support.v7.util.ListUpdateCallback`
- `android.support.v7.widget.ShareActionProvider`
- `com.baidu.tts.client.model.RecordData`
- `com.baidu.tts.loopj.AsyncHttpClient`
- `com.baidu.tts.loopj.AsyncHttpRequest`
- `com.baidu.tts.loopj.AsyncHttpResponseHandler`
- `com.baidu.tts.loopj.DataAsyncHttpResponseHandler`
- `com.baidu.tts.loopj.FileAsyncHttpResponseHandler`
- `com.baidu.tts.loopj.LogInterface`
- `com.baidu.tts.loopj.MySSLSocketFactory`
- `com.baidu.tts.loopj.RangeFileAsyncHttpResponseHandler`
- `com.baidu.tts.loopj.SaxAsyncHttpResponseHandler`
- `com.baidu.tts.loopj.SyncHttpClient`
- `com.bumptech.glide.load.resource.gif.GifBitmapProvider`
- `com.bumptech.glide.manager.ConnectivityMonitor`
- `com.bumptech.glide.manager.ConnectivityMonitorFactory`
- `com.bumptech.glide.manager.DefaultConnectivityMonitor`
- `com.bumptech.glide.manager.DefaultConnectivityMonitorFactory`
- `com.bumptech.glide.manager.NullConnectivityMonitor`
- `com.bumptech.glide.signature.ApplicationVersionSignature`
- `com.bumptech.glide.signature.EmptySignature`
- `com.bumptech.glide.signature.MediaStoreSignature`
- `com.bumptech.glide.util.FixedPreloadSizeProvider`
- `com.bumptech.glide.util.ViewPreloadSizeProvider`
- `com.google.gson.internal.PreJava9DateFormatProvider`
- `com.google.gson.reflect.TypeToken`
- `com.google.gson.stream.JsonToken`
- `com.j256.ormlite.sqlcipher.DatabaseEncrypted`
- `com.j256.ormlite.stmt.PreparedUpdate`
- `com.j256.ormlite.stmt.UpdateBuilder`
- `com.j256.ormlite.stmt.mapped.MappedUpdate`
- `com.j256.ormlite.stmt.mapped.MappedUpdateId`
- `com.qiniu.android.collect.UploadInfoReporter`

