# CODE_MAP · XTCTimeManager

- 包名：`com.xtc.timemanager`
- 版本：`1.3.52.Develop_Qcom_AW_TimeManager_J34_G1727ab7_Da6765e37` ｜ 应用名：时间大师
- 源码目录：`sys/XTCTimeManager/sources`
- java 文件数：2524

## 入口 / 组件
- **LAUNCHER Activity**：`com.xtc.timemanager.activity.MainActivity`

### activity（35）
- 导出：7，其中无权限保护：7
- `com.xtc.ui.widget.selfstart.SelfStartActivity`
- `com.xtc.ui.widget.privacy.PrivacyUriActivity`
- `com.xtc.architecture.mvp.PermissionListActivity`
- `com.xtc.timemanager.activity.focusset.FocusFriendActivity`
- `com.xtc.timemanager.activity.RemindTimeActivity`
- `com.xtc.timemanager.activity.LockRemindActivity`
- `com.xtc.timemanager.activity.PrivacySetActivity`
- `com.xtc.timemanager.activity.TomatoRankActivity` [exported] actions=rank
- `com.xtc.timemanager.activity.todo.TodoDatePickActivity`
- `com.xtc.timemanager.activity.todo.TodoDateSelectActivity` [exported] actions=remind
- `com.xtc.timemanager.activity.todo.TodoDetailActivity`
- `com.xtc.timemanager.activity.focusset.FocusRingActivity`
- `com.xtc.timemanager.activity.focusset.FocusBgMusicActivity`
- `com.xtc.timemanager.activity.focusset.FocusLightActivity`
- `com.xtc.timemanager.activity.focusset.FocusAccompanyActivity`
- `com.xtc.timemanager.activity.focusset.FocusSettingActivity`
- `com.xtc.timemanager.activity.focusset.ClockMenuActivity` [exported] actions=deeplink
- `com.xtc.timemanager.activity.TestActivity`
- `com.xtc.timemanager.activity.AboutTimeManagerActivity`
- `com.xtc.timemanager.activity.FocusEmptyActivity`
- `com.xtc.timemanager.activity.ChooseBackgroundActivity`
- `com.xtc.timemanager.activity.DatePickActivity`
- `com.xtc.timemanager.activity.ImportDayAddActivity`
- `com.xtc.timemanager.activity.ImportDayActivity` [exported] actions=importday,directive,deeplink
- `com.xtc.timemanager.activity.TodoActivity` [exported] actions=todo,directive
- `com.xtc.timemanager.widge.CelebrateActivity`
- `com.xtc.timemanager.widge.AlreadyFocusActivity`
- `com.xtc.timemanager.widge.ReadyExitFocusActivity`
- `com.xtc.timemanager.activity.focusset.FocusDataActivity`
- `com.xtc.timemanager.activity.FocusHistoryActivity`
- `com.xtc.timemanager.activity.FocusHistoryLabelActivity`
- `com.xtc.timemanager.activity.MainActivity` [exported] actions=MAIN
- `com.xtc.timemanager.activity.PickActivity`
- `com.xtc.timemanager.activity.RestActivity`
- `com.xtc.timemanager.activity.ClockThemeActivity` [exported] actions=tomato,directive

### service（4）
- 导出：3，其中无权限保护：3
- `com.xtc.bigdata.collector.exception.CrashIntentService`
- `com.xtc.timemanager.service.ImportDayAssistantService` [exported] actions=directive
- `com.xtc.timemanager.service.TodoAssistantService` [exported] actions=directive
- `com.xtc.timemanager.service.TimeManagerDataService` [exported] actions=service

### receiver（7）
- 导出：6，其中无权限保护：6
- `com.xtc.xtcoco.CodeCoverageReceiver` [exported] actions=ec
- `com.xtc.bigdata.monitor.receiver.MonitorStartReceiver` [exported] actions=watchdogs,ACTION_CHANGE_REGION
- `com.xtc.timemanager.appwidget.TodoWidgetProvider` [exported] actions=APPWIDGET_UPDATE,WidgetProvider,action
- `com.xtc.timemanager.receiver.BootBroadcastReceiver` [exported] actions=BOOT_COMPLETED
- `com.xtc.timemanager.receiver.AlarmImportReceiver` [exported] actions=alarm,alarm_close
- `com.xtc.timemanager.receiver.AlarmTodoReceiver` [exported] actions=alarm
- `com.xtc.timemanager.manager.AlarmBroadcast`

### provider（7）
- 导出：7，其中无权限保护：7
- `com.xtc.xtcoco.EcFileProvider` [exported]
- `com.xtc.dns.provider.HttpDnsContentProvider` [exported]
- `com.xtc.timemanager.cardwidget.importday.ImportDayCardProvider` [exported]
- `com.xtc.timemanager.cardwidget.tomato.TomatoCardWidgetProvider` [exported]
- `com.xtc.timemanager.cardwidget.importday.ImportDayCardWidgetProvider` [exported]
- `com.xtc.timemanager.cardwidget.todo.TodoCardWidgetProvider` [exported]
- `com.xtc.timemanager.contentprovider.TimeManagerContentProvider` [exported]

## 包结构（Top 25）
- `e.a.a`：243
- `com.xtc.timemanager`：241
- `com.google.protobuf`：151
- `e.b.a`：125
- `android.support.v7`：109
- `com.xtc.im`：90
- `d.b.g`：79
- `android.support.v4`：70
- `kotlinx.coroutines`：69
- `e.c.j`：66
- `com.google.gson`：63
- `android.support.transition`：50
- `c.a.a`：38
- `com.xtc.ui`：38
- `okhttp3`：36
- `android.support.constraint`：35
- `i.n.e`：34
- `e.c.b`：32
- `g.p`：31
- `e.c.m`：30
- `android.support.design`：29
- `e.c.f`：29
- `kotlinx.coroutines.internal`：29
- `e.c.h`：28
- `e.c.e`：25

## 关注类（按名字命中支付/安全/上传/安装/连接等关键词，前 60）
- `android.support.v4.media.session.MediaSessionCompat$Token`
- `com.google.gson.reflect.TypeToken`
- `com.google.gson.stream.JsonToken`
- `com.xtc.assistantapi.message.Payload`
- `com.xtc.assistantapi.message.PayloadConfig`
- `com.xtc.bigdata.monitor.receiver.MonitorStartReceiver`
- `com.xtc.compliance.privacy.entity.UpdateConfig`
- `com.xtc.dns.provider.HttpDnsContentProvider`
- `com.xtc.httplib.bean.EncryptData`
- `com.xtc.im.core.common.request.EncryptWapper`
- `com.xtc.im.core.common.request.entity.AccountRequestEntity`
- `com.xtc.im.core.common.request.entity.EncryptSetRequestEntity`
- `com.xtc.im.core.common.request.entity.LoginRequestEntity`
- `com.xtc.im.core.common.request.entity.SyncFinishAckRequestEntity`
- `com.xtc.im.core.common.request.entity.SyncRequestEntity`
- `com.xtc.im.core.common.request.entity.SyncTriggerRequestEntity`
- `com.xtc.im.core.common.request.entity.third.ThirdSyncFinAckRequestEntity`
- `com.xtc.im.core.common.request.entity.third.ThirdSyncRequestEntity`
- `com.xtc.im.core.common.request.entity.third.ThirdSyncTriggerRequestEntity`
- `com.xtc.im.core.common.response.entity.AccountResponseEntity`
- `com.xtc.im.core.common.response.entity.EncryptSetResponseEntity`
- `com.xtc.im.core.common.response.entity.LoginResponseEntity`
- `com.xtc.im.core.common.response.entity.SyncFinishResponseEntity`
- `com.xtc.im.core.common.response.entity.SyncInformResponseEntity`
- `com.xtc.im.core.common.response.entity.SyncResponseEntity`
- `com.xtc.im.core.common.response.entity.SyncTriggerResponseEntity`
- `com.xtc.im.core.common.response.entity.third.ThirdSyncFinResponseEntity`
- `com.xtc.im.core.common.response.entity.third.ThirdSyncInformResponseEntity`
- `com.xtc.im.core.common.response.entity.third.ThirdSyncResponseEntity`
- `com.xtc.im.core.common.response.entity.third.ThirdSyncTriggerResponseEntity`
- `com.xtc.timemanager.appwidget.TodoWidgetProvider`
- `com.xtc.timemanager.assistant.bean.AlertStatusPayload`
- `com.xtc.timemanager.assistant.bean.ChangeTodoPayload`
- `com.xtc.timemanager.assistant.bean.DeleteImportDayPayload`
- `com.xtc.timemanager.assistant.bean.DeleteTodoPayload`
- `com.xtc.timemanager.assistant.bean.QueryImportDayPayload`
- `com.xtc.timemanager.assistant.bean.QueryTodoPayload`
- `com.xtc.timemanager.assistant.bean.SetImportDayPayload`
- `com.xtc.timemanager.assistant.bean.SetTodoPayload`
- `com.xtc.timemanager.assistant.bean.SetTomatoAlertPayload`
- `com.xtc.timemanager.backup.TimeManagerBackup`
- `com.xtc.timemanager.bean.UploadAccompanyBean`
- `com.xtc.timemanager.cardwidget.importday.ImportDayCardProvider`
- `com.xtc.timemanager.cardwidget.importday.ImportDayCardWidgetProvider`
- `com.xtc.timemanager.cardwidget.todo.TodoCardWidgetProvider`
- `com.xtc.timemanager.cardwidget.tomato.TomatoCardWidgetProvider`
- `com.xtc.timemanager.contentprovider.TimeManagerContentProvider`
- `com.xtc.timemanager.net.bean.UploadFocusBean`
- `com.xtc.timemanager.net.bean.UploadTomatoBean`
- `com.xtc.utils.security.XtcSecurity`
- `com.xtc.xtcoco.EcFileProvider`
- `okhttp3.WebSocket`
- `okhttp3.WebSocketListener`
- `okhttp3.internal.connection.StreamAllocation`
- `okhttp3.internal.tls.BasicTrustRootIndex`
- `okhttp3.internal.tls.TrustRootIndex`
- `okhttp3.internal.ws.RealWebSocket`
- `okhttp3.internal.ws.WebSocketProtocol`
- `okhttp3.internal.ws.WebSocketReader`
- `okhttp3.internal.ws.WebSocketWriter`

