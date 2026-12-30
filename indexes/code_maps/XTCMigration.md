# CODE_MAP · XTCMigration

- 包名：`com.xtc.migration`
- 版本：`7.8.00.Develop_Qcom_AW_Migration_J384_Gcb82cab6` ｜ 应用名：换表助手
- 源码目录：`sys/XTCMigration/sources`
- java 文件数：2858

## 入口 / 组件
- **LAUNCHER Activity**：`com.xtc.migration.MainSplashActivity`

### activity（8）
- 导出：3，其中无权限保护：3
- `com.xtc.ui.widget.selfstart.SelfStartActivity`
- `com.xtc.ui.widget.privacy.PrivacyUriActivity`
- `com.xtc.compliance.permission.view.manage.ManagePermissionActivity` actions=ACTION_MANAGE_PERMISSION
- `com.xtc.compliance.permission.view.request.RequestPermissionActivity` actions=ACTION_REQUEST_PERMISSION
- `com.xtc.migration.out.view.migrate.MigrateOutActivity`
- `com.xtc.migration.in.view.migrate.MigrateInActivity` [exported]
- `com.xtc.migration.GuideSplashActivity` [exported] actions=MIGRATE_IN
- `com.xtc.migration.MainSplashActivity` [exported] actions=MAIN

### service（3）
- 导出：0，其中无权限保护：0
- `com.xtc.bigdata.collector.exception.CrashIntentService`
- `com.xtc.migration.in.service.MigrateInService`
- `com.xtc.migration.out.service.MigrateOutService`

### receiver（5）
- 导出：5，其中无权限保护：5
- `com.xtc.bigdata.monitor.receiver.MonitorStartReceiver` [exported] actions=watchdogs,ACTION_CHANGE_REGION
- `com.xtc.xtcoco.CodeCoverageReceiver` [exported] actions=ec
- `com.xtc.migration.common.receiver.WifiReceiver` [exported] actions=WIFI_NETWORK_DISCONNECTION
- `com.xtc.migration.common.DebugReceiver` [exported] actions=MIGRATE_DEBUG_DISCONNECT
- `com.xtc.migration.common.im.ImReceiver` [exported] actions=data

### provider（1）
- 导出：1，其中无权限保护：1
- `com.xtc.dns.provider.HttpDnsContentProvider` [exported]

## 包结构（Top 25）
- `com.xtc.migration`：460
- `b.e.k`：226
- `c.a.f`：150
- `b.a.a`：148
- `b.c.a`：125
- `com.xtc.ultraframework`：105
- `b.b.b`：103
- `c.a.c`：90
- `b.e.h`：66
- `a.b.p`：57
- `b.e.c`：52
- `b.b.a`：50
- `c.a.b`：48
- `a.f.l`：43
- `f.p.e`：42
- `b.e.a`：40
- `f.p.a`：40
- `a.e.b`：38
- `okhttp3`：36
- `b.e.n`：35
- `a.j.d`：30
- `a.b.o`：28
- `b.e.f`：27
- `com.google.protobuf`：27
- `com.xtc.ui`：26

## 关注类（按名字命中支付/安全/上传/安装/连接等关键词，前 60）
- `com.xtc.bigdata.monitor.receiver.MonitorStartReceiver`
- `com.xtc.dns.provider.HttpDnsContentProvider`
- `com.xtc.httplib.bean.EncryptData`
- `com.xtc.migration.common.service.UnDoneRecord`
- `com.xtc.migration.common.service.db.BatteryRecord`
- `com.xtc.migration.common.service.db.ConnectRecord`
- `com.xtc.migration.common.service.db.InstallLog`
- `com.xtc.migration.common.service.db.RecordAppInfo`
- `com.xtc.migration.common.service.message.BackupFinishedMessage`
- `com.xtc.migration.common.service.message.BackupProgressMessage`
- `com.xtc.migration.common.service.message.InstallThirdApkResponse`
- `com.xtc.migration.common.service.message.PrepareMigrateAccountRequestMessage`
- `com.xtc.migration.common.service.message.PrepareMigrateAccountResponseMessage`
- `com.xtc.migration.common.service.message.v10.RTOSZipBackupResultMessage`
- `com.xtc.migration.common.service.message.v3.BackupFailedRequestMessage`
- `com.xtc.migration.common.view.migrate.fragment.common.UploadSuccessFragment`
- `com.xtc.migration.in.service.handler.LastUnDoneLogInHandler`
- `com.xtc.migration.in.service.handler.LastUndoneUploadConfirmInHandler`
- `com.xtc.migration.in.service.handler.LastUndoneUploadLogInHandler`
- `com.xtc.migration.in.service.handler.UploadConfirmInHandler`
- `com.xtc.migration.in.service.handler.UploadLogInHandler`
- `com.xtc.migration.in.service.handler.transferred.v1.WaitingMigrateAccountV1InHandler`
- `com.xtc.migration.in.service.handler.transferring.v1.WaitingBackupV1InHandler`
- `com.xtc.migration.in.service.handler.transferring.v2.InstallingApkV2InHandler`
- `com.xtc.migration.in.view.migrate.fragment.LastUnDoneSendLogInFragment`
- `com.xtc.migration.in.view.migrate.fragment.UploadConfirmInFragment`
- `com.xtc.migration.out.service.handler.LastUndoneUploadConfirmOutHandler`
- `com.xtc.migration.out.service.handler.LastUndoneUploadLogOutHandler`
- `com.xtc.migration.out.service.handler.UploadConfirmOutHandler`
- `com.xtc.migration.out.service.handler.UploadLogOutHandler`
- `com.xtc.migration.out.service.handler.connecting.SendConnectRecordOutHandler`
- `com.xtc.migration.out.service.handler.transferred.AbsAccountMigratingHandler`
- `com.xtc.migration.out.service.handler.transferred.v0.AccountMigratingHandler`
- `com.xtc.migration.out.service.handler.transferred.v1.AccountMigratingV1OutHandler`
- `com.xtc.migration.out.service.handler.transferring.JumpBackupOutHandler`
- `com.xtc.migration.out.service.handler.transferring.v0.BackupOutV0Handler`
- `com.xtc.migration.out.service.handler.transferring.v1.ProgressBackupV1OutHandler`
- `com.xtc.migration.out.service.handler.transferring.v6.ProgressBackupV6OutHandler`
- `com.xtc.migration.out.view.migrate.fragment.UploadConfirmOutFragment`
- `com.xtc.ultraframework.antiaddiction.AntiAddictionImplV27`
- `com.xtc.ultraframework.antiaddiction.AntiAddictionManager`
- `com.xtc.ultraframework.app.apm.AppPerformanceMonitorManagerProxy`
- `com.xtc.ultraframework.app.apm.UIMonitorListener`
- `com.xtc.ultraframework.app.apm.UIMonitorParameters`
- `com.xtc.ultraframework.app.backup.FullBackupAgentEx`
- `com.xtc.ultraframework.backup.BackupManagerEx`
- `com.xtc.ultraframework.camera.CameraServiceProxyEx`
- `com.xtc.ultraframework.hardware.CameraParametersEx`
- `com.xtc.ultraframework.location.LocationManagerEx`
- `com.xtc.ultraframework.location.OrigLocationManagerEx`
- `com.xtc.ultraframework.location.XTCLocationManager`
- `com.xtc.ultraframework.security.AppSignatureManager`
- `com.xtc.ultraframework.security.AppStoreEncryptManager`
- `com.xtc.ultraframework.security.SecurityKeyManager`
- `com.xtc.ultraframework.systemui.screenrecord.ScreenInternalAudioRecorderEx`
- `com.xtc.ultraframework.systemui.screenrecord.ScreenMediaRecorderEx`
- `com.xtc.ultraframework.xtcloc.bean.GpsLocation`
- `com.xtc.utils.security.XtcSecurity`
- `okhttp3.WebSocket`
- `okhttp3.WebSocketListener`

