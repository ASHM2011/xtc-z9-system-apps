# CODE_MAP · XTCAppUpdate

- 包名：`com.xtc.appupdate`
- 版本：`5.7.81.Develop_Qcom_AW_AppUpdate_J453_Gf51e81c2_D8fd5bc17` ｜ 应用名：应用中心
- 源码目录：`sys/XTCAppUpdate/sources`
- java 文件数：3761

## 入口 / 组件
- **LAUNCHER Activity**：`com.xtc.watchappstore.module.view.MainActivity`

### activity（22）
- 导出：5，其中无权限保护：5
- `com.xtc.web.client.activity.WebViewActivity` [exported] actions=browser
- `com.xtc.ui.widget.selfstart.SelfStartActivity`
- `com.xtc.ui.widget.privacy.PrivacyUriActivity`
- `com.xtc.compliance.permission.view.request.RequestPermissionActivity` actions=ACTION_REQUEST_PERMISSION
- `com.xtc.compliance.permission.view.manage.ManagePermissionActivity` actions=ACTION_MANAGE_PERMISSION
- `com.xtc.watchappstore.module.view.AccountPrivacyActivity`
- `com.xtc.watchappstore.module.view.SendInstallApplyActivity`
- `com.xtc.watchappstore.module.view.MarketLinkActivity` [exported] actions=VIEW
- `com.xtc.watchappstore.module.view.ExpectedAppActivity`
- `com.xtc.watchappstore.module.view.DownloadApplyActivity`
- `com.xtc.watchappstore.module.view.ComplaintActivity`
- `com.xtc.watchappstore.module.view.ClassifyActivity`
- `com.xtc.watchappstore.module.view.LookPictureActivity`
- `com.xtc.watchappstore.module.view.PermissionExplainActivity`
- `com.xtc.watchappstore.module.view.QrCodeActivity`
- `com.xtc.watchappstore.module.view.OneClickUpdateActivity` [exported]
- `com.xtc.watchappstore.module.view.AppDetailActivity`
- `com.xtc.watchappstore.module.view.AppDownloadActivity`
- `com.xtc.watchappstore.module.view.PrivacyPermissionActivity` [exported] actions=permission
- `com.xtc.watchappstore.module.view.MainActivity` [exported] actions=MAIN
- `com.xtc.watchappstore.module.view.UnderAppActivity`
- `com.xtc.watchappstore.module.view.SearchAppActivity`

### service（7）
- 导出：2，其中无权限保护：2
- `com.xtc.bigdata.collector.exception.CrashIntentService`
- `com.xtc.downloadlib.service.NetworkMonitorService` [exported]
- `com.xtc.appupdate.service.AppInstallerService` [exported] actions=service
- `com.xtc.appupdate.service.SystemAppService`
- `com.xtc.appupdate.service.SyncAppDataService`
- `com.xtc.appupdate.service.UninstallService`
- `com.xtc.appupdate.service.ThirdAppService`

### receiver（14）
- 导出：11，其中无权限保护：11
- `com.xtc.xtcoco.CodeCoverageReceiver` [exported] actions=ec
- `com.xtc.bigdata.monitor.receiver.MonitorStartReceiver` [exported] actions=watchdogs,ACTION_CHANGE_REGION
- `com.xtc.watchappstore.receiver.AppChangeReceiver` [exported] actions=PACKAGE_REMOVED,PACKAGE_ADDED,PACKAGE_REPLACED
- `com.xtc.appupdate.receiver.MigrationReceiver` [exported] actions=MIGRATING_STATE
- `com.xtc.appupdate.receiver.AppInstallBackReceiver` [exported] actions=download
- `com.xtc.appupdate.receiver.LanguageChangeReceiver` actions=LANGUAGE_CHANGE_ACTION
- `com.xtc.appupdate.receiver.HighTemperatureReceiver` [exported] actions=KILL_APP,HIGH_TEMPERATURE_END
- `com.xtc.appupdate.receiver.SyncAppDataReceiver` [exported] actions=FIRST_BIND_WATCH,CHECK_NORMAL_APP,REPORT_APP
- `com.xtc.appupdate.receiver.CancelAppReceiver` actions=app
- `com.xtc.appupdate.receiver.UpdateAppReceiver` actions=APP_STORE
- `com.xtc.appupdate.receiver.PushReceiver` [exported] actions=data
- `com.xtc.appupdate.receiver.StopUpdateReceiver` [exported] actions=STOP_APP_UPDATE
- `com.xtc.appupdate.receiver.StartUpdateReceiver` [exported] actions=START_APP_UPDATE,START_SYSTEM_APP,REQUEST_DOWNLOAD
- `com.xtc.appupdate.receiver.ShutDownReceiver` [exported] actions=ACTION_SHUTDOWN

### provider（4）
- 导出：4，其中无权限保护：4
- `com.xtc.xtcoco.EcFileProvider` [exported]
- `com.xtc.dns.provider.HttpDnsContentProvider` [exported]
- `com.xtc.appupdate.manager.AppInfoProvider` [exported]
- `com.xtc.appupdate.manager.AppUpdateProvider` [exported]

## 包结构（Top 25）
- `android.support.v4`：440
- `com.bumptech.glide`：290
- `com.xtc.ui`：262
- `com.j256.ormlite`：179
- `android.support.v7`：177
- `rx.internal.operators`：163
- `com.google.protobuf`：151
- `com.xtc.watchappstore`：149
- `com.xtc.utils`：112
- `com.airbnb.lottie`：108
- `com.xtc.im`：102
- `com.xtc.ultraframework`：102
- `com.xtc.httplib`：93
- `com.xtc.bigdata`：92
- `com.xtc.appupdate`：84
- `rx.internal.util`：68
- `com.google.gson`：63
- `com.xtc.compliance`：56
- `net.lingala.zip4j`：55
- `com.xtc.downloadlib`：52
- `android.support.annotation`：51
- `com.xtc.funlist`：49
- `com.qiniu.android`：44
- `com.xtc.web`：44
- `com.xtc.database`：42

## 关注类（按名字命中支付/安全/上传/安装/连接等关键词，前 60）
- `android.content.pm.IPackageInstallObserver`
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
- `com.bbk.bspatch.BBKPackageInstall`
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
- `com.google.gson.reflect.TypeToken`
- `com.google.gson.stream.JsonToken`
- `com.j256.ormlite.sqlcipher.DatabaseEncrypted`
- `com.j256.ormlite.stmt.PreparedUpdate`
- `com.j256.ormlite.stmt.UpdateBuilder`
- `com.j256.ormlite.stmt.mapped.MappedUpdate`
- `com.j256.ormlite.stmt.mapped.MappedUpdateId`
- `com.qiniu.android.collect.UploadInfoCollector`
- `com.qiniu.android.storage.FormUploader`
- `com.qiniu.android.storage.Recorder`
- `com.qiniu.android.storage.ResumeUploader`
- `com.qiniu.android.storage.UpCancellationSignal`
- `com.qiniu.android.storage.UpToken`
- `com.qiniu.android.storage.UploadManager`
- `com.qiniu.android.storage.UploadOptions`
- `com.qiniu.android.storage.persistent.FileRecorder`
- `com.qiniu.android.utils.AsyncRun`
- `com.tencent.mmkv.MMKVContentProvider`

