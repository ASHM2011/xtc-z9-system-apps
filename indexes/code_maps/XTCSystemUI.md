# CODE_MAP · XTCSystemUI

- 包名：`com.android.systemui`
- 版本：`1.8.00.Develop_AW_XtcSystemUI_J168_Gc23339b` ｜ 应用名：SystemUI
- 源码目录：`sys/XTCSystemUI/sources`
- java 文件数：5079

## 入口 / 组件
- LAUNCHER Activity：无（系统服务型/无界面，或静态注册被剥离）

### activity（6）
- 导出：1，其中无权限保护：1
- `com.xtc.ui.widget.selfstart.SelfStartActivity`
- `com.xtc.ui.widget.privacy.PrivacyUriActivity`
- `com.xtc.architecture.mvp.PermissionListActivity`
- `com.android.systemui.media.MediaProjectionPermissionActivity` [exported]
- `com.android.systemui.flashlight.FlashLightSOSDialog`
- `com.android.systemui.flashlight.FlashLightActivity`

### service（5）
- 导出：3，其中无权限保护：2
- `com.xtc.bigdata.collector.exception.CrashIntentService`
- `com.xtc.statusbar.XtcNotificationListenerService` [exported, perm=BIND_NOTIFICATION_LISTENER_SERVICE] actions=NotificationListenerService
- `com.android.systemui.screenrecord.RecordingService`
- `com.android.systemui.vassistant.SystemControlService` [exported] actions=directive
- `com.android.systemui.SystemUIService` [exported]

### receiver（2）
- 导出：2，其中无权限保护：2
- `com.xtc.bigdata.monitor.receiver.MonitorStartReceiver` [exported] actions=watchdogs,ACTION_CHANGE_REGION
- `com.xtc.xtcoco.CodeCoverageReceiver` [exported] actions=ec

### provider（3）
- 导出：2，其中无权限保护：1
- `com.xtc.dns.provider.HttpDnsContentProvider` [exported]
- `com.android.systemui.statusbar.provider.StatusBarProxyProvider` [exported, perm=StatusBarProxyProvider]
- `androidx.core.content.FileProvider`

## 包结构（Top 25）
- `com.xtc.ui`：262
- `com.googlecode.mp4parser`：222
- `com.android.systemui`：205
- `rx.internal.operators`：164
- `com.airbnb.lottie`：161
- `com.j256.ormlite`：159
- `kotlinx.coroutines.flow`：159
- `com.google.protobuf`：155
- `kotlinx.coroutines`：137
- `com.coremedia.iso`：114
- `org.mp4parser.aspectj`：113
- `com.xtc.ultraframework`：108
- `com.xtc.utils`：100
- `com.xtc.im`：98
- `kotlin`：96
- `com.xtc.bigdata`：92
- `com.xtc.httplib`：90
- `kotlin.jvm.internal`：83
- `kotlin.collections`：79
- `androidx.appcompat.widget`：75
- `kotlinx.coroutines.channels`：74
- `rx.internal.util`：68
- `com.google.gson`：63
- `androidx.core.view`：61
- `com.xtc.baseservice`：61

## 关注类（按名字命中支付/安全/上传/安装/连接等关键词，前 60）
- `androidx.appcompat.widget.ShareActionProvider`
- `androidx.constraintlayout.motion.widget.DesignTool`
- `androidx.core.content.ContentProviderCompat`
- `androidx.core.content.FileProvider`
- `androidx.core.location.LocationCompat`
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
- `androidx.loader.content.AsyncTaskLoader`
- `androidx.loader.content.ModernAsyncTask`
- `androidx.recyclerview.widget.AdapterListUpdateCallback`
- `androidx.recyclerview.widget.AsyncDifferConfig`
- `androidx.recyclerview.widget.AsyncListDiffer`
- `androidx.recyclerview.widget.AsyncListUtil`
- `androidx.recyclerview.widget.BatchingListUpdateCallback`
- `androidx.recyclerview.widget.ListUpdateCallback`
- `com.android.common.library.share.SharedKeyConstants_Location`
- `com.android.systemui.screenrecord.$$Lambda$RecordingFloatView$Mk3Cnf0kgOkJ0OTMTL_3t9KOQs`
- `com.android.systemui.screenrecord.$$Lambda$RecordingService$PIgvBeZ67apDwUvsbDuNp5nhai8`
- `com.android.systemui.screenrecord.$$Lambda$RecordingService$eA0a1FB8KJDziWyobdTb3h1_LDE`
- `com.android.systemui.screenrecord.$$Lambda$ScreenRecordAudioTipsLayout$woXqla_KVw0mdXwlnxHhvIwcrE`
- `com.android.systemui.screenrecord.RecordingFloatView`
- `com.android.systemui.screenrecord.RecordingService`
- `com.android.systemui.screenrecord.ScreenRecordAudioTipsLayout`
- `com.android.systemui.screenrecord.ScreenRecordingAudioSource`
- `com.android.systemui.screenrecord.config.RemoteRecordingConfig`
- `com.android.systemui.statusbar.provider.StatusBarProxyProvider`
- `com.android.systemui.vassistant.SwitchPayload`
- `com.coremedia.iso.boxes.ItemLocationBox`
- `com.coremedia.iso.boxes.RecordingYearBox`
- `com.coremedia.iso.boxes.SyncSampleBox`
- `com.coremedia.iso.boxes.threegpp26244.LocationInformationBox`
- `com.google.gson.reflect.TypeToken`
- `com.google.gson.stream.JsonToken`
- `com.googlecode.mp4parser.authoring.tracks.CencEncryptingTrackImpl$1`
- `com.googlecode.mp4parser.authoring.tracks.webvtt.sampleboxes.CuePayloadBox`
- `com.googlecode.mp4parser.boxes.AbstractSampleEncryptionBox`
- `com.googlecode.mp4parser.boxes.AbstractTrackEncryptionBox`
- `com.googlecode.mp4parser.boxes.apple.AppleRecordingYear2Box`
- `com.googlecode.mp4parser.boxes.apple.AppleRecordingYearBox`
- `com.googlecode.mp4parser.boxes.apple.AppleVariableSignedIntegerBox`
- `com.googlecode.mp4parser.boxes.dece.BaseLocationBox`
- `com.googlecode.mp4parser.boxes.dece.SampleEncryptionBox`
- `com.googlecode.mp4parser.boxes.piff.PiffSampleEncryptionBox`
- `com.googlecode.mp4parser.boxes.piff.PiffTrackEncryptionBox`
- `com.j256.ormlite.stmt.PreparedUpdate`
- `com.j256.ormlite.stmt.UpdateBuilder`
- `com.j256.ormlite.stmt.mapped.MappedUpdate`
- `com.j256.ormlite.stmt.mapped.MappedUpdateId`
- `com.mp4parser.iso23001.part7.TrackEncryptionBox`
- `com.tencent.mmkv.MMKVContentProvider`
- `com.xtc.assistantapi.custom.message.ClickLinkPayload`

