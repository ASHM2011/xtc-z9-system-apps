# CODE_MAP · XTCAlarmClock

- 包名：`com.xtc.alarmclock`
- 版本：`5.4.60.Develop_Qcom_AW_AlarmClock_J368_G0bd64389` ｜ 应用名：闹钟
- 源码目录：`sys/XTCAlarmClock/sources`
- java 文件数：2786

## 入口 / 组件
- **LAUNCHER Activity**：`com.xtc.alarmclock.module.alarmlist.AlarmListActivity`

### activity（13）
- 导出：1，其中无权限保护：1
- `com.xtc.ui.widget.selfstart.SelfStartActivity`
- `com.xtc.ui.widget.privacy.PrivacyUriActivity`
- `com.xtc.architecture.mvp.PermissionListActivity`
- `com.xtc.compliance.permission.view.request.RequestPermissionActivity` actions=ACTION_REQUEST_PERMISSION
- `com.xtc.compliance.permission.view.manage.ManagePermissionActivity` actions=ACTION_MANAGE_PERMISSION
- `com.xtc.alarmclock.module.alarminfo.AboutAlarmActivity`
- `com.xtc.alarmclock.module.alarmsong.AlarmRingSetting`
- `com.xtc.alarmclock.module.alarmsong.AlarmSongActivity`
- `com.xtc.alarmclock.module.alarminfo.AlarmInfoActivity`
- `com.xtc.alarmclock.module.weekselect.WeekSelectActivity`
- `com.xtc.alarmclock.module.weekselect.AlarmTimeSelectActivity`
- `com.xtc.alarmclock.module.timeselect.TimeSelectActivity`
- `com.xtc.alarmclock.module.alarmlist.AlarmListActivity` [exported] actions=MAIN,AlarmListActivity,directive

### service（4）
- 导出：1，其中无权限保护：1
- `com.xtc.bigdata.collector.exception.CrashIntentService`
- `com.xtc.alarmclock.service.AlarmAssistantService` [exported] actions=directive
- `com.xtc.alarmclock.service.AlarmRingService$InnerService`
- `com.xtc.alarmclock.service.AlarmRingService`

### receiver（7）
- 导出：7，其中无权限保护：7
- `com.xtc.xtcoco.CodeCoverageReceiver` [exported] actions=ec
- `com.xtc.bigdata.monitor.receiver.MonitorStartReceiver` [exported] actions=watchdogs,ACTION_CHANGE_REGION
- `com.xtc.alarmclock.app_widget.AlarmClockWidgetProvider` [exported] actions=APPWIDGET_UPDATE,WidgetProvider,TIMEZONE_CHANGED
- `com.xtc.alarmclock.receiver.TimezoneChangedReceiver` [exported] actions=TIMEZONE_CHANGED
- `com.xtc.alarmclock.receiver.BootBroadcastReceiver` [exported] actions=BOOT_COMPLETED,ALARM_CLOCK_FUNCTION_SWITCH_ON
- `com.xtc.alarmclock.receiver.RecoverDbReceiver` [exported] actions=recoverdatabase
- `com.xtc.alarmclock.receiver.AlarmReceiver` [exported] actions=RING_ALARM,CANCEL_SNOOZE

### provider（3）
- 导出：3，其中无权限保护：3
- `com.xtc.xtcoco.EcFileProvider` [exported]
- `com.xtc.dns.provider.HttpDnsContentProvider` [exported]
- `com.xtc.alarmclock.provider.AlarmContentProvider` [exported]

## 包结构（Top 25）
- `com.xtc.ui`：262
- `android.support.v4`：254
- `android.support.v7`：172
- `rx.internal.operators`：163
- `com.j256.ormlite`：159
- `com.google.protobuf`：151
- `com.xtc.utils`：113
- `com.airbnb.lottie`：108
- `com.xtc.im`：98
- `com.xtc.httplib`：93
- `com.xtc.bigdata`：92
- `com.xtc.alarmclock`：90
- `com.google.gson`：73
- `rx.internal.util`：68
- `com.xtc.compliance`：56
- `com.xtc.assistantapi`：55
- `android.support.annotation`：51
- `com.xtc.funlist`：48
- `com.xtc.dns`：39
- `com.xtc.system`：39
- `okhttp3`：36
- `android.arch.lifecycle`：32
- `okio`：28
- `org.greenrobot.eventbus`：28
- `rx.functions`：27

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
- `com.google.gson.internal.PreJava9DateFormatProvider`
- `com.google.gson.reflect.TypeToken`
- `com.google.gson.stream.JsonToken`
- `com.j256.ormlite.stmt.PreparedUpdate`
- `com.j256.ormlite.stmt.UpdateBuilder`
- `com.j256.ormlite.stmt.mapped.MappedUpdate`
- `com.j256.ormlite.stmt.mapped.MappedUpdateId`
- `com.tencent.mmkv.MMKVContentProvider`
- `com.tencent.mmkv.NativeBuffer`
- `com.xtc.alarmclock.app_widget.AlarmClockWidgetProvider`
- `com.xtc.alarmclock.assistant.alarms.message.ChangeAlertPayload`
- `com.xtc.alarmclock.assistant.alarms.message.DeleteAlertPayload`
- `com.xtc.alarmclock.assistant.alarms.message.QueryAlertPayload`
- `com.xtc.alarmclock.assistant.alarms.message.SetAlertPayload`
- `com.xtc.alarmclock.assistant.alarms.message.ShowAlarmsPayload`
- `com.xtc.alarmclock.backup.ClockBackupAgent`
- `com.xtc.alarmclock.provider.AlarmClockProvider`
- `com.xtc.alarmclock.provider.AlarmContentProvider`
- `com.xtc.assistantapi.common.DefaultRootDirectiveHandler`
- `com.xtc.assistantapi.core.RootDirectiveHandler`
- `com.xtc.assistantapi.custom.message.ClickLinkPayload`
- `com.xtc.assistantapi.custom.message.RecoverClickLinkPayload`
- `com.xtc.assistantapi.message.Payload`
- `com.xtc.assistantapi.message.PayloadConfig`
- `com.xtc.bigdata.collector.encapsulation.entity.event.MonitorURLEvent`
- `com.xtc.bigdata.common.utils.AbsAsyncBroadcastReceiver`
- `com.xtc.bigdata.common.utils.ExecutorProvider`
- `com.xtc.bigdata.monitor.anr.ANRMonitor`
- `com.xtc.bigdata.monitor.anr.LooperMonitor`
- `com.xtc.bigdata.monitor.performance.PerfMonitor`
- `com.xtc.bigdata.monitor.receiver.MonitorStartReceiver`
- `com.xtc.compliance.permission.ILocalPermissionProvider`
- `com.xtc.compliance.privacy.AgreementsUpdateChecker`
- `com.xtc.compliance.privacy.IAgreementUpdateCheckedCallback`
- `com.xtc.compliance.privacy.IPrivacyStateProvider`
- `com.xtc.compliance.privacy.data.CachedAgreementsProvider`
- `com.xtc.compliance.privacy.data.DefaultAgreementsProvider`
- `com.xtc.compliance.privacy.data.IAgreementsProvider`
- `com.xtc.compliance.privacy.entity.UpdateConfig`
- `com.xtc.compliance.privacy.state.NewPrivacyStateProvider`
- `com.xtc.database.ormlite.DatabaseSyncUtils`

