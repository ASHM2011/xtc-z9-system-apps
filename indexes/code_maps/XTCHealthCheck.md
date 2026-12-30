# CODE_MAP · XTCHealthCheck

- 包名：`com.xtc.healthcheck`
- 版本：`1.9.25.Develop_Qcom_AW_Health_J328_G185741b` ｜ 应用名：健康监测
- 源码目录：`sys/XTCHealthCheck/sources`
- java 文件数：5068

## 入口 / 组件
- **LAUNCHER Activity**：`com.xtc.healthcheck.activity.MainActivity`

### activity（29）
- 导出：10，其中无权限保护：10
- `com.xtc.web.client.activity.WebViewActivity` [exported] actions=browser
- `com.xtc.web.core.jump.JumpManager` [exported]
- `com.xtc.ui.widget.selfstart.SelfStartActivity`
- `com.xtc.ui.widget.privacy.PrivacyUriActivity`
- `com.xtc.architecture.mvp.PermissionListActivity`
- `com.xtc.healthcheck.activity.ShareActivity` [exported]
- `com.xtc.healthcheck.activity.SleepRecordActivity` [exported] actions=deeplink,action
- `com.xtc.healthcheck.activity.WebViewActivity`
- `com.xtc.healthcheck.activity.HeartrateHighActivity`
- `com.xtc.healthcheck.activity.HeartrateFailActivity`
- `com.xtc.healthcheck.activity.Spo2FailActivity`
- `com.xtc.healthcheck.activity.TempFailActivity`
- `com.xtc.healthcheck.activity.MeasureFailActivity`
- `com.xtc.healthcheck.activity.Spo2IntroduceActivity`
- `com.xtc.healthcheck.activity.Spo2MeasuringActivity` [exported] actions=BLOOD_OXYGEN_NOTIFY,deeplink
- `com.xtc.healthcheck.activity.HeartrateNotifyActivity` [exported] actions=HEARTRATE_NOTIFY
- `com.xtc.healthcheck.activity.HeartrateIntroduceActivity`
- `com.xtc.healthcheck.activity.BloodRecordActivity`
- `com.xtc.healthcheck.activity.HeartrateRecordActivity`
- `com.xtc.healthcheck.activity.HeartrateResultActivity` [exported] actions=deeplink
- `com.xtc.healthcheck.activity.TempIntroduceActivity`
- `com.xtc.healthcheck.activity.TempMeasuringActivity` [exported] actions=TEMPERATURE,deeplink
- `com.xtc.healthcheck.activity.MainActivity` [exported] actions=MAIN,action,action
- `com.xtc.healthcheck.activity.TempRecordActivity`
- `com.xtc.healthcheck.activity.BreatheDrillActivity` [exported] actions=deeplink
- `com.xtc.healthcheck.activity.AboutHealthActivity`
- `com.xtc.healthcheck.activity.SleepDetailReportActivity`
- `com.xtc.healthcheck.activity.AboutHealthActivity`
- `com.xtc.healthcheck.activity.LowBloodRecordActivity`

### service（4）
- 导出：0，其中无权限保护：0
- `com.xtc.bigdata.collector.exception.CrashIntentService`
- `androidx.room.MultiInstanceInvalidationService`
- `com.xtc.healthcheck.service.UploadService`
- `com.xtc.healthcheck.appWidget.FetchWidgetDataService`

### receiver（4）
- 导出：4，其中无权限保护：4
- `com.xtc.xtcoco.CodeCoverageReceiver` [exported] actions=ec
- `com.xtc.bigdata.monitor.receiver.MonitorStartReceiver` [exported] actions=watchdogs,ACTION_CHANGE_REGION
- `com.xtc.healthcheck.notification.PushReceiver` [exported] actions=data
- `com.xtc.healthcheck.appWidget.HealthAppWidget` [exported] actions=ACTION_NEGATIVE_FRAGMENT_IS_SHOW,APPWIDGET_UPDATE,WidgetProvider

### provider（7）
- 导出：6，其中无权限保护：6
- `com.xtc.web.core.provider.JumpContentProvider` [exported]
- `com.xtc.dns.provider.HttpDnsContentProvider` [exported]
- `com.xtc.healthcheck.cardWidget.listener.ClickDataProvider` [exported]
- `androidx.core.content.FileProvider`
- `com.xtc.healthcheck.cardWidget.SleepCardWidgetProvider` [exported]
- `com.xtc.healthcheck.cardWidget.SimpleHealthCardWidgetProvider` [exported]
- `com.xtc.healthcheck.cardWidget.HealthCardWidgetProvider` [exported]

## 包结构（Top 25）
- `g.w.v`：600
- `kotlin.reflect.jvm`：261
- `e.c.a`：236
- `com.xtc.healthcheck`：216
- `com.xtc.web`：135
- `e.b.a`：130
- `e.d.a`：123
- `e.e.a`：119
- `h.a`：103
- `androidx.paging`：99
- `e.a.a`：98
- `kotlinx.coroutines.flow`：95
- `h.a.c3`：72
- `com.xtc.ultraframework`：71
- `e.d.c`：71
- `e.h.l`：70
- `com.xtc.shareapi`：66
- `e.h.m`：63
- `com.google.android`：54
- `d.b.p`：54
- `io.reactivex.internal`：54
- `com.xtc.im`：53
- `e.h.t`：46
- `k.n.d`：45
- `com.google.protobuf`：42

## 关注类（按名字命中支付/安全/上传/安装/连接等关键词，前 60）
- `androidx.core.content.FileProvider`
- `androidx.loader.content.ModernAsyncTask$Status`
- `androidx.paging.AsyncPagingDataDiffer`
- `androidx.paging.AsyncPagingDataDiffer$differBase$1`
- `androidx.paging.AsyncPagingDataDiffer$differBase$1$presentNewList$1`
- `androidx.paging.AsyncPagingDataDiffer$differBase$1$presentNewList$diffResult$1`
- `androidx.paging.DiffingChangePayload`
- `com.google.gson.stream.JsonToken`
- `com.google.webp.libwebpJNI`
- `com.xtc.assistantapi.custom.message.ClickLinkPayload`
- `com.xtc.assistantapi.custom.message.RecoverClickLinkPayload`
- `com.xtc.assistantapi.message.Payload`
- `com.xtc.assistantapi.message.PayloadConfig`
- `com.xtc.bigdata.monitor.receiver.MonitorStartReceiver`
- `com.xtc.cardwidget.external.card.serviceLayer.AppCardWidgetProvider`
- `com.xtc.cardwidget.external.card.serviceLayer.BaseInterfaceLayerProvider`
- `com.xtc.cardwidget.external.card.serviceLayer.BaseInterfaceLayerProvider$cardDataTask$2`
- `com.xtc.compliance.privacy.entity.UpdateConfig`
- `com.xtc.dns.provider.HttpDnsContentProvider`
- `com.xtc.healthcheck.activity.BloodRecordActivity`
- `com.xtc.healthcheck.activity.HeartrateRecordActivity`
- `com.xtc.healthcheck.activity.LowBloodRecordActivity`
- `com.xtc.healthcheck.activity.SleepRecordActivity`
- `com.xtc.healthcheck.activity.SleepRecordActivity$Companion$queryWatchId$2`
- `com.xtc.healthcheck.activity.SleepRecordActivity$SleepSource$loadData$1`
- `com.xtc.healthcheck.activity.SleepRecordActivity$initData$1`
- `com.xtc.healthcheck.activity.SleepRecordActivity$initData$2`
- `com.xtc.healthcheck.activity.SleepRecordActivity$sleepReportDao$2`
- `com.xtc.healthcheck.activity.TempRecordActivity`
- `com.xtc.healthcheck.activity.WebViewActivity`
- `com.xtc.healthcheck.activity.WebViewActivity$initData$1`
- `com.xtc.healthcheck.activity.WebViewAop`
- `com.xtc.healthcheck.base.BasePagingSource$load$recordPage$1`
- `com.xtc.healthcheck.base.BasePagingSource$load$recordPage$1$async$1`
- `com.xtc.healthcheck.base.BasePagingSource$load$recordPage$1$delayDeffer$1`
- `com.xtc.healthcheck.cardWidget.BaseHealthCardWidgetProvider`
- `com.xtc.healthcheck.cardWidget.BaseHealthCardWidgetProvider$onPause$1`
- `com.xtc.healthcheck.cardWidget.BaseHealthCardWidgetProvider$onResume$1`
- `com.xtc.healthcheck.cardWidget.HealthCardWidgetProvider`
- `com.xtc.healthcheck.cardWidget.SimpleHealthCardWidgetProvider`
- `com.xtc.healthcheck.cardWidget.SleepCardWidgetProvider`
- `com.xtc.healthcheck.cardWidget.SleepCardWidgetProvider$onCardCreate$1`
- `com.xtc.healthcheck.cardWidget.SleepCardWidgetProvider$onConfigurationChanged$1`
- `com.xtc.healthcheck.cardWidget.SleepCardWidgetProvider$onResume$1`
- `com.xtc.healthcheck.cardWidget.SleepCardWidgetProvider$onSleepDataUpdate$1`
- `com.xtc.healthcheck.cardWidget.SleepCardWidgetProvider$sleepReportDao$2`
- `com.xtc.healthcheck.cardWidget.SleepCardWidgetProvider$updateSleepDetailData$1`
- `com.xtc.healthcheck.cardWidget.SleepCardWidgetProvider$updateSleepDetailData$2$1`
- `com.xtc.healthcheck.cardWidget.SleepCardWidgetProvider$updateSleepDetailData$2$2`
- `com.xtc.healthcheck.cardWidget.SleepCardWidgetProvider$updateSleepDetailData$3$1`
- `com.xtc.healthcheck.cardWidget.listener.ClickDataProvider`
- `com.xtc.healthcheck.databinding.ActivityLowBloodRecordBinding`
- `com.xtc.healthcheck.databinding.ActivitySleepRecordBinding`
- `com.xtc.healthcheck.databinding.ActivityTempRecordBinding`
- `com.xtc.healthcheck.databinding.ActivityWebviewBinding`
- `com.xtc.healthcheck.databinding.ItemLowBloodRecordTopBinding`
- `com.xtc.healthcheck.databinding.ItemRecordBottomBinding`
- `com.xtc.healthcheck.databinding.ItemRecordHeartrateBinding`
- `com.xtc.healthcheck.databinding.ItemRecordSleepNightBinding`
- `com.xtc.healthcheck.databinding.ItemRecordTempBinding`

