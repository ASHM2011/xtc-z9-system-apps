# CODE_MAP · XTCVAssistant

- 包名：`com.xtc.vassistant`
- 版本：`1.9.01.Develop_AW_Vassistant_J378_G2f40ec0` ｜ 应用名：天才助手
- 源码目录：`sys/XTCVAssistant/sources`
- java 文件数：8547

## 入口 / 组件
- **LAUNCHER Activity**：`com.xtc.vassistant.ui.MainActivity`

### activity（21）
- 导出：9，其中无权限保护：9
- `com.xtc.web.client.activity.WebViewActivity` [exported] actions=browser
- `com.xtc.web.core.jump.JumpManager` [exported]
- `com.xtc.ui.widget.selfstart.SelfStartActivity`
- `com.xtc.ui.widget.privacy.PrivacyUriActivity`
- `com.xtc.vassistant.memory.view.TextEditingActivity`
- `com.xtc.vassistant.card.activity.PoemDetailActivity`
- `com.xtc.vassistant.card.activity.WordDetailActivity`
- `com.xtc.vassistant.memory.PictureViewerActivity`
- `com.xtc.vassistant.memory.MemoryDetailActivity`
- `com.xtc.vassistant.memory.MemoryListActivity`
- `com.xtc.vassistant.theme.PreviewVideoActivity`
- `com.xtc.vassistant.theme.ThemeMainActivity` [exported] actions=deeplink
- `com.xtc.vassistant.words_game.ChallengeFinishActivity`
- `com.xtc.vassistant.activity_central.ActivityCentralActivity` [exported] actions=deeplink
- `com.xtc.vassistant.skill_central.SkillDetailActivity`
- `com.xtc.vassistant.skill_central.SkillCentralActivity` [exported] actions=deeplink
- `com.xtc.vassistant.setting.AboutAssistantActivity`
- `com.xtc.vassistant.setting.HistorySelectActivity` [exported] actions=deeplink
- `com.xtc.vassistant.setting.SettingActivity` [exported] actions=SettingActivity,deeplink
- `com.xtc.vassistant.recognition.RecognitionActivity` [exported] actions=RecognitionActivity
- `com.xtc.vassistant.ui.MainActivity` [exported] actions=MAIN,MainActivity,ActivationActivity

### service（6）
- 导出：4，其中无权限保护：4
- `com.xtc.bigdata.collector.exception.CrashIntentService`
- `com.xtc.downloadlib.service.NetworkMonitorService` [exported]
- `com.xtc.vassistant.theme.ThemeResourceManageService`
- `com.xtc.vassistant.recognition.RecognitionService` [exported] actions=APP_SHORTCUT,START_SCREEN_RECOGNITION
- `com.xtc.vassistant.native_directive.RecognitionAssistantService` [exported] actions=directive
- `com.xtc.vassistant.service.KeepAliveService` [exported] actions=service

### receiver（4）
- 导出：2，其中无权限保护：2
- `com.xtc.bigdata.monitor.receiver.MonitorStartReceiver` [exported] actions=watchdogs,ACTION_CHANGE_REGION
- `com.xtc.xtcoco.CodeCoverageReceiver` [exported] actions=ec
- `com.xtc.vassistant.notification.NotificationReceiver`
- `com.xtc.vassistant.net.im.PushReceiver` actions=data

### provider（7）
- 导出：4，其中无权限保护：4
- `ru.noties.jlatexmath.JLatexMathInitProvider`
- `androidx.lifecycle.ProcessLifecycleOwnerInitializer`
- `com.xtc.xtcoco.EcFileProvider` [exported]
- `com.xtc.dns.provider.HttpDnsContentProvider` [exported]
- `com.xtc.web.core.provider.JumpContentProvider` [exported]
- `com.xtc.vassistant.provider.VAssistantProvider` [exported]
- `androidx.core.content.FileProvider`

## 包结构（Top 25）
- `e.g.a`：601
- `e.g.b`：326
- `com.xtc.vassistant`：316
- `com.xtc.ui`：263
- `e.d.a`：259
- `com.google.common`：215
- `e.h.a`：214
- `com.j256.ormlite`：179
- `e.m.y`：168
- `com.google.android`：166
- `rx.internal.operators`：164
- `e.b.a`：155
- `org.scilab.forge`：154
- `com.qiniu.android`：151
- `h.a.a`：145
- `com.xtc.web`：140
- `org.conscrypt`：123
- `j.a`：116
- `com.vivo.speechsdk`：115
- `e.e.a`：114
- `kotlinx.coroutines.flow`：112
- `e.g.c`：110
- `e.a.a`：99
- `com.xtc.httplib`：96
- `com.xtc.bigdata`：92

## 关注类（按名字命中支付/安全/上传/安装/连接等关键词，前 60）
- `androidx.appcompat.widget.ShareActionProvider`
- `androidx.constraintlayout.motion.widget.DesignTool`
- `androidx.core.content.ContentProviderCompat`
- `androidx.core.content.FileProvider`
- `androidx.core.location.LocationManagerCompat`
- `androidx.core.net.DatagramSocketWrapper`
- `androidx.core.os.CancellationSignal`
- `androidx.core.provider.FontProvider`
- `androidx.core.view.ActionProvider`
- `androidx.core.view.ViewPropertyAnimatorUpdateListener`
- `androidx.core.view.accessibility.AccessibilityNodeProviderCompat`
- `androidx.core.view.accessibility.AccessibilityRecordCompat`
- `androidx.fragment.app.BackStackRecord`
- `androidx.lifecycle.HasDefaultViewModelProviderFactory`
- `androidx.lifecycle.ViewModelProvider`
- `androidx.lifecycle.ViewModelProviders`
- `androidx.loader.content.AsyncTaskLoader`
- `androidx.loader.content.ModernAsyncTask`
- `androidx.media.VolumeProviderCompat`
- `androidx.recyclerview.widget.AdapterListUpdateCallback`
- `androidx.recyclerview.widget.AsyncDifferConfig`
- `androidx.recyclerview.widget.AsyncListDiffer`
- `androidx.recyclerview.widget.AsyncListUtil`
- `androidx.recyclerview.widget.BatchingListUpdateCallback`
- `androidx.recyclerview.widget.ListUpdateCallback`
- `com.google.android.exoplayer2.drm.DecryptionException`
- `com.google.android.exoplayer2.extractor.flv.TagPayloadReader`
- `com.google.android.exoplayer2.extractor.ts.DefaultTsPayloadReaderFactory`
- `com.google.android.exoplayer2.extractor.ts.TsPayloadReader`
- `com.google.android.exoplayer2.metadata.scte35.TimeSignalCommand`
- `com.google.android.exoplayer2.source.hls.FullSegmentEncryptionKeyCache`
- `com.google.android.exoplayer2.ui.WebViewSubtitleOutput`
- `com.google.common.collect.Synchronized`
- `com.google.common.primitives.SignedBytes`
- `com.google.common.primitives.UnsignedBytes`
- `com.google.common.primitives.UnsignedInteger`
- `com.google.common.primitives.UnsignedInts`
- `com.google.common.primitives.UnsignedLong`
- `com.google.common.primitives.UnsignedLongs`
- `com.google.common.reflect.TypeToken`
- `com.google.gson.reflect.TypeToken`
- `com.google.gson.stream.JsonToken`
- `com.google.webp.libwebpJNI`
- `com.googlecode.mp4parser.authoring.tracks.CencEncryptingTrackImpl`
- `com.j256.ormlite.sqlcipher.DatabaseEncrypted`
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
- `com.qiniu.android.http.request.IUploadServer`

