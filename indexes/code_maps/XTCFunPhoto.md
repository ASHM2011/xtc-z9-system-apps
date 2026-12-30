# CODE_MAP · XTCFunPhoto

- 包名：`com.xtc.funphoto`
- 版本：`7.4.50.Develop_AW_FunPhoto_J252_Gfb3ce4d` ｜ 应用名：爱趣拍
- 源码目录：`sys/XTCFunPhoto/sources`
- java 文件数：10738

## 入口 / 组件
- **LAUNCHER Activity**：`com.xtc.funphoto.module.main.MainActivity`

### activity（23）
- 导出：13，其中无权限保护：13
- `com.xtc.utils.imagepick.view.ImagePickActivity`
- `com.xtc.ui.widget.selfstart.SelfStartActivity`
- `com.xtc.ui.widget.privacy.PrivacyUriActivity`
- `com.xtc.architecture.mvp.PermissionListActivity`
- `com.xtc.funphoto.photobooth.view.PhotoboothActivity`
- `com.xtc.funphoto.funvideo.module.view.PointVideoActivity` [exported]
- `com.xtc.funphoto.funvideo.module.view.EditVideoActivity` [exported]
- `com.xtc.funphoto.funvideo.module.view.ModelVideoActivity` [exported] actions=FUN_VIDEO
- `com.xtc.funphoto.funvideo.module.view.FunVideoActivity` [exported] actions=FUN_VIDEO_RECORD
- `com.xtc.funphoto.module.cartoon.view.CartoonActivity` [exported]
- `com.xtc.funphoto.module.doublepk.view.DoublePkActivity` [exported]
- `com.xtc.funphoto.module.facecrop.view.FaceCropActivity` [exported]
- `com.xtc.funphoto.module.facescore.view.FaceScoreActivity` [exported]
- `com.xtc.funphoto.module.futurelooks.view.FutureLooksActivity` [exported]
- `com.xtc.funphoto.module.hairstyle.view.HairStyleActivity` [exported]
- `com.xtc.funphoto.module.main.MainActivity` [exported] actions=MAIN,VIEW
- `com.xtc.funphoto.share.ShareActivity` [exported]
- `com.xtc.funphoto.module.main.AboutFunphotoActivity`
- `com.xtc.funphoto.module.segment.SegmentModelActivity`
- `com.xtc.funphoto.module.segment.SegmentEntryActivity` [exported] actions=SEGMENT
- `com.xtc.funphoto.module.segment.SegmentPhotoActivity`
- `com.xtc.funphoto.module.segment.SegmentEditActivity`
- `com.xtc.funphoto.module.segment.SegmentVideoTestActivity`

### service（8）
- 导出：2，其中无权限保护：2
- `com.xtc.model.common.download.ModelDownloadService`
- `com.xtc.bigdata.collector.exception.CrashIntentService`
- `com.xtc.downloadlib.service.NetworkMonitorService` [exported]
- `com.google.android.datatransport.runtime.scheduling.jobscheduling.JobInfoSchedulerService` [perm=BIND_JOB_SERVICE]
- `com.google.android.datatransport.runtime.backends.TransportBackendDiscovery`
- `com.xtc.update.download.DownloadService`
- `com.xtc.funphoto.funvideo.serve.FunVideoDownloadService`
- `com.xtc.funphoto.VoiceAssistant.VoiceAssistantService` [exported] actions=directive

### receiver（4）
- 导出：2，其中无权限保护：2
- `com.google.android.datatransport.runtime.scheduling.jobscheduling.AlarmManagerSchedulerBroadcastReceiver`
- `com.xtc.nsfw.receiver.NsfwImReceiver` [exported] actions=data
- `com.xtc.funphoto.receiver.FunPhotoImReceiver` [exported] actions=data
- `com.xtc.bigdata.monitor.receiver.MonitorStartReceiver` actions=watchdogs,ACTION_CHANGE_REGION

### provider（3）
- 导出：2，其中无权限保护：2
- `androidx.startup.InitializationProvider`
- `com.xtc.dns.provider.HttpDnsContentProvider` [exported]
- `com.xtc.funphoto.funvideo.provider.FunVideoProvider` [exported]

## 包结构（Top 25）
- `com.google.common`：619
- `com.google.android`：510
- `com.xtc.funphoto`：340
- `autovalue.shaded.com`：292
- `com.bumptech.glide`：288
- `com.xtc.ui`：263
- `kotlinx.coroutines.flow`：236
- `com.google.mediapipe`：226
- `org.jcodec.codecs`：223
- `com.googlecode.mp4parser`：221
- `org.checkerframework.checker`：218
- `org.jcodec.containers`：212
- `com.xtc.media`：206
- `com.j256.ormlite`：179
- `com.alibaba.fastjson`：172
- `androidx.core.view`：171
- `rx.internal.operators`：163
- `com.google.protobuf`：156
- `com.qiniu.android`：151
- `kotlinx.coroutines`：142
- `com.xtc.utils`：129
- `org.conscrypt`：123
- `com.coremedia.iso`：114
- `org.mp4parser.aspectj`：113
- `androidx.appcompat.widget`：108

## 关注类（按名字命中支付/安全/上传/安装/连接等关键词，前 60）
- `androidx.appcompat.widget.ShareActionProvider`
- `androidx.constraintlayout.motion.widget.DesignTool`
- `androidx.core.app.OnMultiWindowModeChangedProvider`
- `androidx.core.app.OnNewIntentProvider`
- `androidx.core.app.OnPictureInPictureModeChangedProvider`
- `androidx.core.content.ContentProviderCompat`
- `androidx.core.content.FileProvider`
- `androidx.core.content.OnConfigurationChangedProvider`
- `androidx.core.content.OnTrimMemoryProvider`
- `androidx.core.location.LocationCompat`
- `androidx.core.location.LocationListenerCompat`
- `androidx.core.location.LocationManagerCompat`
- `androidx.core.location.LocationRequestCompat`
- `androidx.core.net.DatagramSocketWrapper`
- `androidx.core.os.CancellationSignal`
- `androidx.core.provider.FontProvider`
- `androidx.core.view.ActionProvider`
- `androidx.core.view.MenuProvider`
- `androidx.core.view.ViewPropertyAnimatorUpdateListener`
- `androidx.core.view.accessibility.AccessibilityNodeProviderCompat`
- `androidx.core.view.accessibility.AccessibilityRecordCompat`
- `androidx.fragment.app.BackStackRecord`
- `androidx.lifecycle.HasDefaultViewModelProviderFactory`
- `androidx.lifecycle.ViewModelProvider`
- `androidx.loader.content.AsyncTaskLoader`
- `androidx.loader.content.ModernAsyncTask`
- `androidx.recyclerview.widget.AdapterListUpdateCallback`
- `androidx.recyclerview.widget.AsyncDifferConfig`
- `androidx.recyclerview.widget.AsyncListDiffer`
- `androidx.recyclerview.widget.AsyncListUtil`
- `androidx.recyclerview.widget.BatchingListUpdateCallback`
- `androidx.recyclerview.widget.ListUpdateCallback`
- `androidx.startup.InitializationProvider`
- `autovalue.shaded.com.google$.common.collect.C$Synchronized`
- `autovalue.shaded.com.google$.common.primitives.C$UnsignedBytes`
- `autovalue.shaded.com.google$.common.primitives.C$UnsignedInts`
- `autovalue.shaded.com.google$.common.primitives.C$UnsignedLongs`
- `autovalue.shaded.com.google$.escapevelocity.C$TokenNode`
- `autovalue.shaded.org.checkerframework$.framework.qual.C$TypeUseLocation`
- `com.alibaba.android.mnnkit.monitor.LogInfo`
- `com.alibaba.android.mnnkit.monitor.MNNMonitor`
- `com.alibaba.fastjson.parser.JSONToken`
- `com.alibaba.fastjson.parser.deserializer.ExtraTypeProvider`
- `com.alibaba.fastjson.serializer.ASMSerializerFactory`
- `com.alibaba.fastjson.support.jaxrs.FastJsonProvider`
- `com.aliyun.sls.android.sdk.core.AsyncTask`
- `com.aliyun.sls.android.sdk.core.auth.CredentialProvider`
- `com.aliyun.sls.android.sdk.core.auth.FederationToken`
- `com.aliyun.sls.android.sdk.core.auth.HmacSHA1Signature`
- `com.aliyun.sls.android.sdk.core.auth.PlainTextAKSKCredentialProvider`
- `com.aliyun.sls.android.sdk.core.auth.StsTokenCredentialProvider`
- `com.bumptech.glide.load.resource.gif.GifBitmapProvider`
- `com.bumptech.glide.manager.ConnectivityMonitor`
- `com.bumptech.glide.manager.ConnectivityMonitorFactory`
- `com.bumptech.glide.manager.DefaultConnectivityMonitor`
- `com.bumptech.glide.manager.DefaultConnectivityMonitorFactory`
- `com.bumptech.glide.manager.NullConnectivityMonitor`
- `com.bumptech.glide.signature.ApplicationVersionSignature`
- `com.bumptech.glide.signature.EmptySignature`
- `com.bumptech.glide.signature.MediaStoreSignature`

