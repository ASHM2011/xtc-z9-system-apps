# CODE_MAP · XTCCloudService

- 包名：`com.xtc.cloudservice`
- 版本：`1.2.51.Develop_AW_CloudService_J87_Gb001caa_Da152d2fe` ｜ 应用名：天才云
- 源码目录：`sys/XTCCloudService/sources`
- java 文件数：5906

## 入口 / 组件
- LAUNCHER Activity：无（系统服务型/无界面，或静态注册被剥离）

### activity（13）
- 导出：2，其中无权限保护：2
- `com.xtc.ui.widget.selfstart.SelfStartActivity`
- `com.xtc.ui.widget.privacy.PrivacyUriActivity`
- `com.xtc.architecture.mvp.PermissionListActivity`
- `com.xtc.cloudservice.module.restore.view.CloudRestoreActivity` [exported] actions=restore
- `com.xtc.cloudservice.module.restore.view.CloudRestoreAppDetailActivity`
- `com.xtc.cloudservice.module.restore.view.CloudRestoreListActivity`
- `com.xtc.cloudservice.module.spacesave.view.SpaceDetailActivity`
- `com.xtc.cloudservice.module.backup.view.WatchAccountActivity`
- `com.xtc.cloudservice.module.spacesave.view.CloudSpaceActivity`
- `com.xtc.cloudservice.module.backup.view.InstalledAppActivity`
- `com.xtc.cloudservice.module.backup.view.AppBackupActivity`
- `com.xtc.cloudservice.module.main.view.AboutActivity`
- `com.xtc.cloudservice.module.main.view.CloudMainActivity` [exported] actions=CloudMainActivity

### service（5）
- 导出：2，其中无权限保护：2
- `com.xtc.bigdata.collector.exception.CrashIntentService`
- `com.xtc.downloadlib.service.NetworkMonitorService` [exported]
- `com.xtc.cloudservice.bussiness.restore.CloudSelfRestoreService` [exported] actions=RESTORE_ACTION
- `com.xtc.cloudservice.bussiness.restore.CloudRestoreService` actions=RESTORE_APP_ACTION
- `com.xtc.cloudservice.bussiness.backup.CloudBackupService`

### receiver（7）
- 导出：6，其中无权限保护：6
- `com.xtc.bigdata.monitor.receiver.MonitorStartReceiver` [exported] actions=watchdogs,ACTION_CHANGE_REGION
- `com.xtc.xtcoco.CodeCoverageReceiver` [exported] actions=ec
- `com.xtc.cloudservice.bussiness.receiver.CloudAppChangeReceiver` [exported] actions=ACTION_PACKAGE_CHANGED
- `com.xtc.cloudservice.bussiness.receiver.CloudUpdateAppReceiver` actions=UPDATE_APP_ACTION
- `com.xtc.cloudservice.bussiness.receiver.CloudRestoreReceiver` [exported] actions=STOP_RESTORE_ACTION,ACTION_CLOUD_SERVICE,ACTION_START_CLOUD_RESTORE_CHECK
- `com.xtc.cloudservice.bussiness.receiver.CloudBackupReceiver` [exported] actions=ACTION_POWER_CONNECTED,START_BACKUP,backup
- `com.xtc.cloudservice.receiver.CloudIMReceiver` [exported] actions=data

### provider（4）
- 导出：4，其中无权限保护：4
- `com.xtc.dns.provider.HttpDnsContentProvider` [exported]
- `com.xtc.cloudservice.bussiness.backup.UpdateBackupProvider` [exported]
- `com.xtc.cloudservice.bussiness.dao.RestoreAppProvider` [exported]
- `com.xtc.cloudservice.provider.BackupAppConfigProvider` [exported]

## 包结构（Top 25）
- `com.fasterxml.jackson`：586
- `com.volcengine.tos`：493
- `com.bumptech.glide`：290
- `com.xtc.ui`：262
- `com.xtc.cloudservice`：248
- `android.support.v4`：234
- `com.googlecode.mp4parser`：221
- `com.j256.ormlite`：179
- `android.support.v7`：177
- `rx.internal.operators`：163
- `com.airbnb.lottie`：161
- `com.google.protobuf`：151
- `com.coremedia.iso`：114
- `org.mp4parser.aspectj`：113
- `kotlin.collections`：100
- `com.xtc.ultraframework`：99
- `com.xtc.im`：98
- `com.xtc.utils`：97
- `kotlin`：96
- `com.xtc.httplib`：93
- `com.xtc.bigdata`：92
- `kotlin.jvm.internal`：83
- `com.google.gson`：73
- `rx.internal.util`：68
- `com.xtc.compliance`：56

## 关注类（按名字命中支付/安全/上传/安装/连接等关键词，前 60）
- `android.arch.lifecycle.ViewModelProvider`
- `android.support.v4.app.BackStackRecord`
- `android.support.v4.content.AsyncTaskLoader`
- `android.support.v4.content.FileProvider`
- `android.support.v4.content.ModernAsyncTask`
- `android.support.v4.net.DatagramSocketWrapper`
- `android.support.v4.os.CancellationSignal`
- `android.support.v4.view.ActionProvider`
- `android.support.v4.view.AsyncLayoutInflater`
- `android.support.v4.view.ViewPropertyAnimatorUpdateListener`
- `android.support.v4.view.accessibility.AccessibilityNodeProviderCompat`
- `android.support.v4.view.accessibility.AccessibilityRecordCompat`
- `android.support.v7.recyclerview.extensions.AsyncDifferConfig`
- `android.support.v7.recyclerview.extensions.AsyncListDiffer`
- `android.support.v7.util.AdapterListUpdateCallback`
- `android.support.v7.util.AsyncListUtil`
- `android.support.v7.util.BatchingListUpdateCallback`
- `android.support.v7.util.ListUpdateCallback`
- `android.support.v7.widget.ShareActionProvider`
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
- `com.coremedia.iso.boxes.ItemLocationBox`
- `com.coremedia.iso.boxes.RecordingYearBox`
- `com.coremedia.iso.boxes.SyncSampleBox`
- `com.coremedia.iso.boxes.threegpp26244.LocationInformationBox`
- `com.fasterxml.jackson.annotation.JsonRootName`
- `com.fasterxml.jackson.core.JsonLocation`
- `com.fasterxml.jackson.core.JsonToken`
- `com.fasterxml.jackson.core.JsonTokenId`
- `com.fasterxml.jackson.core.TokenStreamFactory`
- `com.fasterxml.jackson.core.filter.TokenFilter`
- `com.fasterxml.jackson.core.filter.TokenFilterContext`
- `com.fasterxml.jackson.core.util.RequestPayload`
- `com.fasterxml.jackson.databind.SerializerProvider`
- `com.fasterxml.jackson.databind.deser.NullValueProvider`
- `com.fasterxml.jackson.databind.deser.impl.NullsAsEmptyProvider`
- `com.fasterxml.jackson.databind.deser.impl.NullsConstantProvider`
- `com.fasterxml.jackson.databind.deser.impl.NullsFailProvider`
- `com.fasterxml.jackson.databind.deser.std.JsonLocationInstantiator`
- `com.fasterxml.jackson.databind.deser.std.TokenBufferDeserializer`
- `com.fasterxml.jackson.databind.jsonFormatVisitors.JsonFormatVisitorWithSerializerProvider`
- `com.fasterxml.jackson.databind.ser.DefaultSerializerProvider`
- `com.fasterxml.jackson.databind.ser.FilterProvider`
- `com.fasterxml.jackson.databind.ser.impl.SimpleFilterProvider`
- `com.fasterxml.jackson.databind.ser.std.InetSocketAddressSerializer`
- `com.fasterxml.jackson.databind.ser.std.TokenBufferSerializer`
- `com.fasterxml.jackson.databind.util.RootNameLookup`
- `com.fasterxml.jackson.databind.util.TokenBuffer`
- `com.fasterxml.jackson.databind.util.TokenBufferReadContext`
- `com.google.gson.internal.PreJava9DateFormatProvider`
- `com.google.gson.reflect.TypeToken`

