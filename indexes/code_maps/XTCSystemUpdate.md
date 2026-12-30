# CODE_MAP · XTCSystemUpdate

- 包名：`com.xtc.systemupdate_i11`
- 版本：`5.8.51.Develop_Qcom_AW_SystemUpdate_J346_G4300435` ｜ 应用名：系统升级
- 源码目录：`sys/XTCSystemUpdate/sources`
- java 文件数：3633

## 入口 / 组件
- LAUNCHER Activity：无（系统服务型/无界面，或静态注册被剥离）

### activity（15）
- 导出：7，其中无权限保护：7
- `com.xtc.ui.widget.selfstart.SelfStartActivity`
- `com.xtc.ui.widget.privacy.PrivacyUriActivity`
- `com.xtc.systemupdate_i11.activity.LowPowerActivity`
- `com.xtc.systemupdate_i11.activity.WaitChargeInstallActivity` [exported] actions=WaitChargeInstallActivity
- `com.xtc.systemupdate_i11.activity.WaitInstallActivity` [exported] actions=WaitInstallActivity
- `com.xtc.systemupdate_i11.activity.DownloadingActivity` [exported] actions=DOWNLOADING,DownloadingActivity
- `com.xtc.systemupdate_i11.activity.InstallActivity` [exported] actions=installActivity
- `com.xtc.systemupdate_i11.activity.SendParentTrafficSuccessActivity`
- `com.xtc.systemupdate_i11.activity.SendParentTrafficUpdateActivity`
- `com.xtc.systemupdate_i11.activity.TrafficUpdateLimitedActivity`
- `com.xtc.systemupdate_i11.activity.TrafficUpdateTipActivity`
- `com.xtc.systemupdate_i11.activity.GuideWlanUpdateActivity`
- `com.xtc.systemupdate_i11.activity.CheckNewVersionActivity` [exported] actions=CheckNewVersionActivity,deeplink
- `com.xtc.systemupdate_i11.activity.OtaTipActivity` [exported] actions=tipActivity
- `com.xtc.systemupdate_i11.activity.HomeActivity` [exported] actions=MAIN

### service（4）
- 导出：0，其中无权限保护：0
- `com.xtc.bigdata.collector.exception.CrashIntentService`
- `com.xtc.systemupdate_i11.service.PackageInstallService`
- `com.xtc.systemupdate_i11.service.DownloadService`
- `com.xtc.systemupdate_i11.service.SystemUpdateService`

### receiver（11）
- 导出：11，其中无权限保护：10
- `com.xtc.bigdata.monitor.receiver.MonitorStartReceiver` [exported] actions=watchdogs,ACTION_CHANGE_REGION
- `com.xtc.systemupdate_i11.receiver.CodeCoverageReceiver` [exported] actions=ec
- `com.xtc.systemupdate_i11.broadcaster.ManualUpdateReceiver` [exported] actions=MANUAL_UPDATE
- `com.xtc.systemupdate_i11.broadcaster.NotificationReceiver` [exported] actions=ACTION_NOTIFICATION_CHANGED
- `com.xtc.systemupdate_i11.broadcaster.TimersReceiver` [exported] actions=ACTION_ALARM_TIME_OUT,ACTION_ALARM_NIGHT_CHECK_PARTITION
- `com.xtc.systemupdate_i11.broadcaster.ShutDownReceiver` [exported] actions=ACTION_SHUTDOWN
- `com.xtc.systemupdate_i11.broadcaster.BootCompleted` [exported] actions=BOOT_COMPLETED
- `com.xtc.systemupdate_i11.broadcaster.PowerDisconnectedReceiver` [exported] actions=ACTION_POWER_DISCONNECTED
- `com.xtc.systemupdate_i11.broadcaster.PlugInControlReceiver` [exported] actions=START_CHECK_NEW_VERSION,ACTION_OTA_RESET,SECRET_CODE
- `com.xtc.systemupdate_i11.broadcaster.IMReceiver` [exported, perm=SEND_PUSH_MESSAGE] actions=data,POST_AUTHORIZED_PARAMS
- `com.xtc.systemupdate_i11.broadcaster.AutoOpenWifiReceiver` [exported] actions=ACTION_OPEN_WIFI_ALARM_TIME_OUT,ACTION_CLOSE_WIFI_ALARM_TIME_OUT

### provider（2）
- 导出：2，其中无权限保护：2
- `com.xtc.dns.provider.HttpDnsContentProvider` [exported]
- `com.xtc.systemupdate_i11.provider.UpdateProgressProvider` [exported]

## 包结构（Top 25）
- `com.bumptech.glide`：328
- `com.xtc.ui`：257
- `rx.internal.operators`：163
- `com.j256.ormlite`：159
- `com.google.protobuf`：151
- `com.xtc.im`：106
- `com.xtc.systemupdate_i11`：97
- `kotlin.collections`：97
- `kotlin`：96
- `com.xtc.bigdata`：92
- `com.xtc.httplib`：91
- `com.xtc.ultraframework`：91
- `com.xtc.utils`：90
- `kotlin.jvm.internal`：83
- `androidx.appcompat.widget`：75
- `com.google.gson`：73
- `rx.internal.util`：68
- `androidx.annotation`：64
- `androidx.core.view`：61
- `kotlin.sequences`：54
- `androidx.recyclerview.widget`：43
- `kotlin.text`：42
- `androidx.fragment.app`：39
- `com.xtc.dns`：39
- `androidx.lifecycle`：36

## 关注类（按名字命中支付/安全/上传/安装/连接等关键词，前 60）
- `androidx.appcompat.widget.ShareActionProvider`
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
- `androidx.loader.content.AsyncTaskLoader`
- `androidx.loader.content.ModernAsyncTask`
- `androidx.recyclerview.widget.AdapterListUpdateCallback`
- `androidx.recyclerview.widget.AsyncDifferConfig`
- `androidx.recyclerview.widget.AsyncListDiffer`
- `androidx.recyclerview.widget.AsyncListUtil`
- `androidx.recyclerview.widget.BatchingListUpdateCallback`
- `androidx.recyclerview.widget.ListUpdateCallback`
- `com.bumptech.glide.load.resource.gif.GifBitmapProvider`
- `com.bumptech.glide.manager.ConnectivityMonitor`
- `com.bumptech.glide.manager.ConnectivityMonitorFactory`
- `com.bumptech.glide.manager.DefaultConnectivityMonitor`
- `com.bumptech.glide.manager.DefaultConnectivityMonitorFactory`
- `com.bumptech.glide.manager.NullConnectivityMonitor`
- `com.bumptech.glide.signature.AndroidResourceSignature`
- `com.bumptech.glide.signature.ApplicationVersionSignature`
- `com.bumptech.glide.signature.EmptySignature`
- `com.bumptech.glide.signature.MediaStoreSignature`
- `com.bumptech.glide.util.FixedPreloadSizeProvider`
- `com.bumptech.glide.util.ViewPreloadSizeProvider`
- `com.google.gson.internal.PreJava9DateFormatProvider`
- `com.google.gson.reflect.TypeToken`
- `com.google.gson.stream.JsonToken`
- `com.j256.ormlite.stmt.PreparedUpdate`
- `com.j256.ormlite.stmt.UpdateBuilder`
- `com.j256.ormlite.stmt.mapped.MappedUpdate`
- `com.j256.ormlite.stmt.mapped.MappedUpdateId`
- `com.tencent.mmkv.MMKVContentProvider`
- `com.tencent.mmkv.NativeBuffer`
- `com.xtc.bigdata.collector.encapsulation.entity.event.MonitorURLEvent`
- `com.xtc.bigdata.common.utils.AbsAsyncBroadcastReceiver`
- `com.xtc.bigdata.common.utils.ExecutorProvider`
- `com.xtc.bigdata.monitor.anr.ANRMonitor`
- `com.xtc.bigdata.monitor.anr.LooperMonitor`
- `com.xtc.bigdata.monitor.performance.PerfMonitor`
- `com.xtc.bigdata.monitor.receiver.MonitorStartReceiver`
- `com.xtc.dns.bean.HttpDnsInfo`
- `com.xtc.dns.bean.HttpDnsPack`
- `com.xtc.dns.client.HttpDnsManager`
- `com.xtc.dns.client.resolver.CourseProviders`
- `com.xtc.dns.dnsp.provider.IDnsProvider`
- `com.xtc.dns.dnsp.provider.LocalDnsProvider`
- `com.xtc.dns.dnsp.provider.TencentHttpDnsProvider`
- `com.xtc.dns.provider.CourseProviders`
- `com.xtc.dns.provider.HttpDnsContentProvider`
- `com.xtc.dns.util.DesEncryptUtil`

