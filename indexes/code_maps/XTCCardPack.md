# CODE_MAP · XTCCardPack

- 包名：`com.xtc.cardpack`
- 版本：`7.7.50.Develop_AW_CardPack_J196_Gf1153e2` ｜ 应用名：NFC公交地铁卡
- 源码目录：`sys/XTCCardPack/sources`
- java 文件数：5941

## 入口 / 组件
- **LAUNCHER Activity**：`com.xtc.cardpack.module.activity.AuthorityActivity`

### activity（19）
- 导出：7，其中无权限保护：7
- `com.xtc.ui.widget.selfstart.SelfStartActivity`
- `com.xtc.ui.widget.privacy.PrivacyUriActivity`
- `com.xtc.cardpack.module.activity.StudentInfoActivity`
- `com.xtc.cardpack.module.activity.QRCodeActivity`
- `com.xtc.cardpack.module.activity.RemindAddCardActivity` [exported] actions=deeplink
- `com.xtc.cardpack.module.activity.CreateEmptyCardActivity` [exported] actions=EMPTY_CARD_ACTIVITY
- `com.xtc.cardpack.module.activity.CreateEmulationCardActivity` [exported] actions=EMULATION_CARD_ACTIVITY
- `com.xtc.cardpack.module.activity.FixParamActivity`
- `com.xtc.cardpack.module.activity.CardResearchActivity`
- `com.xtc.cardpack.module.activity.CardGateStateActivity`
- `com.xtc.cardpack.module.activity.ReadEntranceDataActivity`
- `com.xtc.cardpack.module.activity.ComplianceActivity`
- `com.xtc.cardpack.module.activity.DebugActivity`
- `com.xtc.cardpack.module.activity.UserFeedBackActivity` [exported] actions=deeplink
- `com.xtc.cardpack.module.activity.MenuItemActivity`
- `com.xtc.cardpack.module.activity.CardDetailActivity` [exported] actions=CARD_DETAIL_ACTIVITY
- `com.xtc.cardpack.module.activity.AllCardActivity` [exported] actions=AllCardActivity,deeplink
- `com.xtc.cardpack.module.activity.AuthorityActivity` [exported] actions=AuthorityActivity,MAIN
- `com.xtc.cardpack.module.activity.SplashActivity`

### service（5）
- 导出：0，其中无权限保护：0
- `com.xtc.bigdata.collector.exception.CrashIntentService`
- `com.xtc.cardmanager.service.CardService`
- `com.xtc.cardpack.broadcast.NfcStateReceiver$ChangeCardService`
- `com.xtc.cardpack.module.service.ReportStatusService` actions=reportStatusService
- `com.xtc.cardpack.module.service.DealPowerOnService`

### receiver（11）
- 导出：11，其中无权限保护：10
- `com.xtc.bigdata.monitor.receiver.MonitorStartReceiver` [exported] actions=watchdogs,ACTION_CHANGE_REGION
- `com.xtc.carddata.receiver.OperationLockReceiver` [exported] actions=operation_lock_timeout,changing_card_lock_timeout
- `com.xtc.cardpush.broadcast.IMReceiver` [exported] actions=data
- `com.xtc.cardmanager.module.receiver.CardMigrationReceiver` [exported, perm=CARD_MIGRATION] actions=MIGRATION_DEAL
- `com.xtc.cardpack.broadcast.PowerOnReceiver` [exported] actions=MODULE_SWITCH
- `com.xtc.cardpack.broadcast.WatchLossReceiver` [exported] actions=LOSS
- `com.xtc.cardpack.broadcast.NfcStateReceiver` [exported] actions=ADAPTER_STATE_CHANGED
- `com.xtc.cardpack.broadcast.AlarmReceiver` [exported] actions=UPLOAD_CARD_LOCATION,RF_WAIT_OVER
- `com.xtc.cardpack.broadcast.ChargeOffReceiver` [exported] actions=ACTION_POWER_DISCONNECTED
- `com.xtc.cardpack.broadcast.CardChangeReceiver` [exported] actions=card_change
- `com.xtc.cardpack.broadcast.ReceiverListenerServer` [exported] actions=RF_FIELD_ON_DETECTED,RF_FIELD_OFF_DETECTED,SE_LISTEN_ACTIVATED

### provider（1）
- 导出：1，其中无权限保护：1
- `com.xtc.dns.provider.HttpDnsContentProvider` [exported]

## 包结构（Top 25）
- `kotlin.reflect.jvm`：875
- `com.bumptech.glide`：283
- `com.xtc.ui`：262
- `com.xtc.cardpack`：216
- `com.xtc.cardmanager`：183
- `rx.internal.operators`：163
- `com.airbnb.lottie`：161
- `kotlinx.coroutines.flow`：161
- `com.j256.ormlite`：159
- `com.google.protobuf`：151
- `kotlinx.coroutines`：140
- `kotlin.collections`：100
- `com.xtc.im`：98
- `com.xtc.utils`：96
- `kotlin`：95
- `com.xtc.bigdata`：92
- `com.xtc.httplib`：92
- `kotlin.jvm.internal`：81
- `kotlinx.coroutines.channels`：76
- `com.google.gson`：73
- `androidx.lifecycle`：72
- `com.xtc.ultraframework`：72
- `androidx.appcompat.widget`：71
- `com.xtc.web`：71
- `rx.internal.util`：68

## 关注类（按名字命中支付/安全/上传/安装/连接等关键词，前 60）
- `androidx.appcompat.widget.ShareActionProvider`
- `androidx.asynclayoutinflater.view.AsyncLayoutInflater`
- `androidx.core.content.FileProvider`
- `androidx.core.net.DatagramSocketWrapper`
- `androidx.core.os.CancellationSignal`
- `androidx.core.view.ActionProvider`
- `androidx.core.view.ViewPropertyAnimatorUpdateListener`
- `androidx.core.view.accessibility.AccessibilityNodeProviderCompat`
- `androidx.core.view.accessibility.AccessibilityRecordCompat`
- `androidx.fragment.app.BackStackRecord`
- `androidx.lifecycle.HasDefaultViewModelProviderFactory`
- `androidx.lifecycle.ViewModelProvider`
- `androidx.lifecycle.ViewModelProviderKt`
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
- `com.xtc.assistantapi.common.DefaultRootDirectiveHandler`
- `com.xtc.assistantapi.core.RootDirectiveHandler`
- `com.xtc.assistantapi.custom.message.ClickLinkPayload`
- `com.xtc.assistantapi.custom.message.RecoverClickLinkPayload`
- `com.xtc.assistantapi.message.Payload`
- `com.xtc.assistantapi.message.PayloadConfig`
- `com.xtc.bean.DealRecord`
- `com.xtc.bigdata.collector.encapsulation.entity.event.MonitorURLEvent`
- `com.xtc.bigdata.common.utils.AbsAsyncBroadcastReceiver`
- `com.xtc.bigdata.common.utils.ExecutorProvider`
- `com.xtc.bigdata.monitor.anr.ANRMonitor`
- `com.xtc.bigdata.monitor.anr.LooperMonitor`
- `com.xtc.bigdata.monitor.performance.PerfMonitor`
- `com.xtc.bigdata.monitor.receiver.MonitorStartReceiver`
- `com.xtc.cardStatus.service.ParamUpdateContext`
- `com.xtc.cardStatus.service.ParamUpdateContext$getParamManagerForJava$1`
- `com.xtc.cardStatus.service.ParamUpdateContext$printAllParam$1`
- `com.xtc.cardStatus.service.ParamUpdateContext$setConfigByParamManager$1`
- `com.xtc.cardStatus.service.ParamUpdateContext$updateParam$1`

