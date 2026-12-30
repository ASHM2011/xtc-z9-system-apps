# CODE_MAP · XTCService

- 包名：`com.xtc.xws`
- 版本：`11.3.17.Develop_J282` ｜ 应用名：XTCService
- 源码目录：`sys/XTCService/sources`
- java 文件数：6461

## 入口 / 组件
- LAUNCHER Activity：无（系统服务型/无界面，或静态注册被剥离）

### service（11）
- 导出：6，其中无权限保护：6
- `com.xtc.model.common.download.ModelDownloadService`
- `com.xtc.model.manager.server.service.ModelAIDLDownloadService` [exported] actions=START_MODEL_AIDL_DOWNLOAD_SERVICE
- `com.xtc.model.manager.server.service.ModelServerRequestService`
- `com.xtc.model.manager.server.service.ModelOperationService`
- `com.xtc.bigdata.collector.exception.CrashIntentService`
- `com.xtc.downloadlib.service.NetworkMonitorService` [exported]
- `com.xtc.nsfw.service.NSFWService` [exported] actions=NSFWService
- `com.xtc.sensitiveword.service.InitService` actions=ACTION_INIT_SERVICE_BASE_DATA,ACTION_INIT_SERVICE_UPDATE_DIALOG
- `com.xtc.common.keepalive.KeepAliveXTCService` [exported] actions=KEEP_ALIVE
- `com.xtc.autoupdate.service.UpgradeService` [exported]
- `com.xtc.autoupdate.aidl.service.UpgradeRemoteService` [exported] actions=remoteService

### receiver（17）
- 导出：16，其中无权限保护：16
- `com.xtc.model.manager.server.usage.receive.ModelUsageReceiver` [exported] actions=PACKAGE_REMOVED
- `com.xtc.bigdata.monitor.receiver.MonitorStartReceiver` [exported] actions=watchdogs,ACTION_CHANGE_REGION
- `com.xtc.sensitiveword.broadcast.SenBroadcastReceiver` [exported] actions=client,deleteall,cleardb
- `com.xtc.share.support.receiver.AppChangeReceiver` [exported] actions=PACKAGE_ADDED,PACKAGE_REMOVED
- `com.xtc.autoupdate.receiver.UpgradeStateReceiver` [exported] actions=check,callback
- `com.xtc.autoupdate.receiver.TestReceiver` [exported] actions=updateinfo
- `com.xtc.autoupdate.receiver.AlarmRefreshUpgradeInfoReceiver` [exported] actions=refresh
- `com.xtc.autoupdate.receiver.InitServiceSyncReceiver` [exported] actions=INIT_SUCCESS
- `com.xtc.autoupdate.receiver.AppChangeReceiver` [exported] actions=PACKAGE_ADDED,PACKAGE_REMOVED
- `com.xtc.autoupdate.receiver.RebootAndDateChangeReceiver` [exported] actions=BOOT_COMPLETED,DATE_CHANGED
- `com.xtc.contact.serve.impl.ForbiddenModeReceiver` [exported] actions=mode
- `com.xtc.contact.receiver.BigDataSysDialerReceiver` [exported] actions=ACTION_CALL_REJECT_MODE_LARGEDATE,BBK_LARGE_DATA_MO,BBK_LARGE_DATA_MT
- `com.xtc.contact.notification.NotBindNotificationReceiver` [exported] actions=action_cancel_notification,action_click_notification_skip_to_bind_app
- `com.xtc.contact.receiver.SystemRebootReceiver` [exported] actions=BOOT_COMPLETED
- `com.xtc.contact.receiver.InitServiceSyncReceiver` [exported] actions=INIT_SUCCESS,FETCH_CONTACTS,KILL_APP
- `com.xtc.contact.receiver.VideoChatCallLogReceiver` [exported] actions=call_log
- `com.xtc.service.PushSyncReceiver` actions=data

### provider（9）
- 导出：9，其中无权限保护：8
- `com.xtc.model.manager.server.provider.ModelManagerProvider` [exported]
- `com.xtc.dns.provider.HttpDnsContentProvider` [exported]
- `com.xtc.sensitiveword.SensitiveWordCheckProvider` [exported]
- `com.xtc.share.support.provider.ShareSupportContentProvider` [exported]
- `com.xtc.contact.provider.other.CallAssistProvider` [exported]
- `com.xtc.contact.provider.other.CallLogProvider` [exported]
- `com.xtc.contact.provider.other.PermissionStatusProvider` [exported]
- `com.xtc.contact.provider.other.ShortDialWhiteProvider` [exported]
- `com.xtc.contact.provider.other.ContactProvider` [exported, perm=READ_CONTACTS]

## 包结构（Top 25）
- `com.xtc.i3launcher`：3051
- `android.support.v4`：234
- `org.checkerframework.checker`：203
- `com.j256.ormlite`：179
- `com.qiniu.android`：145
- `kotlinx.coroutines.flow`：143
- `org.conscrypt`：120
- `com.xtc.ultraframework`：108
- `kotlin.collections`：100
- `com.xtc.ui`：94
- `kotlin`：94
- `com.xtc.httplib`：93
- `com.xtc.bigdata`：92
- `kotlin.jvm.internal`：80
- `com.google.gson`：63
- `android.support.v7`：60
- `com.xtc.im`：56
- `kotlin.sequences`：53
- `com.xtc.contact`：52
- `android.support.annotation`：51
- `com.xtc.funlist`：48
- `org.checkerframework.common`：45
- `com.google.protobuf`：43
- `kotlin.text`：43
- `kotlinx.coroutines.channels`：40

## 关注类（按名字命中支付/安全/上传/安装/连接等关键词，前 60）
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
- `android.support.v7.widget.ShareActionProvider`
- `com.google.gson.reflect.TypeToken`
- `com.google.gson.stream.JsonToken`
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

