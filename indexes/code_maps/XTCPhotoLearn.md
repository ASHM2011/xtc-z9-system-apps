# CODE_MAP · XTCPhotoLearn

- 包名：`com.xtc.photolearn`
- 版本：`12.8.80.Develop_Qcom_AW_PhotoLearn_J305_G7bf954e3` ｜ 应用名：拍立查
- 源码目录：`sys/XTCPhotoLearn/sources`
- java 文件数：4695

## 入口 / 组件
- **LAUNCHER Activity**：`com.xtc.photolearn.module.view.activity.HomeActivity`

### activity（18）
- 导出：1，其中无权限保护：1
- `com.xtc.ui.widget.selfstart.SelfStartActivity`
- `com.xtc.ui.widget.privacy.PrivacyUriActivity`
- `com.xtc.architecture.mvp.PermissionListActivity`
- `com.xtc.photolearn.module.view.activity.CollectPageDetailsActivity`
- `com.xtc.photolearn.module.view.activity.CollectListenEndActivity`
- `com.xtc.photolearn.module.view.activity.CollectListenDetailsActivity`
- `com.xtc.photolearn.module.view.activity.CollectListenSelectActivity`
- `com.xtc.photolearn.module.view.activity.CollectListenCompleteActivity`
- `com.xtc.photolearn.module.view.activity.CollectListenWordsActivity`
- `com.xtc.photolearn.module.view.activity.CollectionActivity`
- `com.xtc.photolearn.module.view.activity.options.ReadCountActivity`
- `com.xtc.photolearn.module.view.activity.options.ReadGapActivity`
- `com.xtc.photolearn.module.view.activity.options.ReadSequenceActivity`
- `com.xtc.photolearn.module.view.activity.options.PronunciationActivity`
- `com.xtc.photolearn.module.view.activity.options.DictationSettingActivity`
- `com.xtc.photolearn.module.view.activity.TextInputActivity`
- `com.xtc.photolearn.module.view.activity.HomeActivity` [exported] actions=MAIN
- `com.xtc.photolearn.module.view.activity.AboutPhotoLearnActivity`

### service（2）
- 导出：1，其中无权限保护：1
- `com.xtc.bigdata.collector.exception.CrashIntentService`
- `com.xtc.photolearn.VoiceAssistant.VoiceAssistantService` [exported] actions=directive

### receiver（2）
- 导出：2，其中无权限保护：2
- `com.xtc.bigdata.monitor.receiver.MonitorStartReceiver` [exported] actions=watchdogs,ACTION_CHANGE_REGION
- `com.xtc.photolearn.receiver.PhotoLearnImReceiver` [exported] actions=data

### provider（1）
- 导出：1，其中无权限保护：1
- `com.xtc.dns.provider.HttpDnsContentProvider` [exported]

## 包结构（Top 25）
- `android.support.v4`：440
- `com.bumptech.glide`：288
- `com.xtc.ui`：262
- `android.support.v7`：177
- `com.xtc.photolearn`：163
- `rx.internal.operators`：163
- `com.j256.ormlite`：159
- `com.google.protobuf`：151
- `com.qiniu.android`：151
- `org.conscrypt`：123
- `com.airbnb.lottie`：108
- `com.xtc.im`：98
- `com.xtc.utils`：98
- `kotlin.collections`：98
- `com.xtc.httplib`：93
- `com.xtc.bigdata`：92
- `com.xtc.ultraframework`：90
- `kotlin`：90
- `kotlin.jvm.internal`：80
- `com.google.gson`：73
- `rx.internal.util`：68
- `com.xtc.compliance`：56
- `com.youdao.sdk`：56
- `com.xtc.assistantapi`：55
- `com.xtc.resource`：54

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
- `com.baidu.paddle.lite.demo.ocr.OCRPredictorNative`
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
- `com.github.library.callback.MyAnimatorUpdateListener`
- `com.github.library.indicator.ApayIndicator`
- `com.google.gson.internal.PreJava9DateFormatProvider`
- `com.google.gson.reflect.TypeToken`
- `com.google.gson.stream.JsonToken`
- `com.j256.ormlite.stmt.PreparedUpdate`
- `com.j256.ormlite.stmt.UpdateBuilder`
- `com.j256.ormlite.stmt.mapped.MappedUpdate`
- `com.j256.ormlite.stmt.mapped.MappedUpdateId`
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

