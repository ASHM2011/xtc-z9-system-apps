# CODE_MAP · XTCMessage

- 包名：`com.xtc.message`
- 版本：`5.8.02.Develop_AW_Message_J134_G9ab3018` ｜ 应用名：短信
- 源码目录：`sys/XTCMessage/sources`
- java 文件数：4892

## 入口 / 组件
- **LAUNCHER Activity**：`com.xtc.message.module.contact.NavigationActivity`

### activity（17）
- 导出：4，其中无权限保护：4
- `com.xtc.ui.widget.selfstart.SelfStartActivity`
- `com.xtc.ui.widget.privacy.PrivacyUriActivity`
- `com.xtc.architecture.mvp.PermissionListActivity`
- `com.xtc.compliance.permission.view.manage.ManagePermissionActivity` actions=ACTION_MANAGE_PERMISSION
- `com.xtc.compliance.permission.view.request.RequestPermissionActivity` actions=ACTION_REQUEST_PERMISSION
- `com.xtc.message.module.setting.AboutMessageActivity`
- `com.xtc.message.module.msg.view.IdentityCodeActivity`
- `com.xtc.message.module.msg.view.SensitiveTipActivity`
- `com.xtc.message.module.setting.MessageSettingActivity` [exported] actions=action
- `com.xtc.message.module.msg.view.MessageListActivity`
- `com.xtc.message.module.contact.SendMessageActivity` [exported] actions=SEND,SENDTO
- `com.xtc.message.module.contact.RemindClearActivity`
- `com.xtc.message.module.contact.MessageSaveActivity`
- `com.xtc.message.module.editmsg.EditMsgActivity`
- `com.xtc.message.module.number.NumberActivity`
- `com.xtc.message.module.contact.ContactActivity` [exported] actions=START_CONTACT_ACTIVITY
- `com.xtc.message.module.contact.NavigationActivity` [exported] actions=MAIN

### service（8）
- 导出：3，其中无权限保护：2
- `com.xtc.bigdata.collector.exception.CrashIntentService`
- `com.xtc.message.service.SendMsgService` [exported]
- `com.xtc.message.service.ContactChangeService` [exported]
- `com.xtc.message.module.contact.service.HeadlessSmsSendService` [exported, perm=SEND_RESPOND_VIA_MESSAGE] actions=RESPOND_VIA_MESSAGE
- `com.xtc.message.service.UploadMessageService$InnerService`
- `com.xtc.message.service.SmsProcessService`
- `com.xtc.message.service.UploadMessageService`
- `com.xtc.message.service.AirPlaneRestartNetService`

### receiver（8）
- 导出：7，其中无权限保护：4
- `com.xtc.xtcoco.CodeCoverageReceiver` [exported] actions=ec
- `com.xtc.bigdata.monitor.receiver.MonitorStartReceiver` [exported] actions=watchdogs,ACTION_CHANGE_REGION
- `com.xtc.message.receiver.MessageIMReceiver` actions=data,QUERY_PHONE_BILL
- `com.xtc.message.receiver.ContactChangeReceiver` [exported] actions=update
- `com.xtc.message.receiver.MmsWapPushDeliverReceiver` [exported, perm=BROADCAST_WAP_PUSH] actions=WAP_PUSH_DELIVER
- `com.xtc.message.receiver.SmsDeliverReceiver` [exported, perm=BROADCAST_SMS] actions=SMS_DELIVER
- `com.xtc.message.receiver.SendMessageStateReceiver` [exported] actions=SEND_MESSAGE_STATE_CHANGE
- `com.xtc.message.receiver.SmsReceiver` [exported, perm=BROADCAST_SMS] actions=SMS_RECEIVED,MMS_DOWNLOADED,message

### provider（3）
- 导出：3，其中无权限保护：3
- `com.xtc.xtcoco.EcFileProvider` [exported]
- `com.xtc.dns.provider.HttpDnsContentProvider` [exported]
- `com.xtc.message.contentprovider.MessageProvider` [exported]

## 包结构（Top 25）
- `com.bumptech.glide`：282
- `com.xtc.ui`：264
- `com.j256.ormlite`：179
- `rx.internal.operators`：163
- `kotlinx.coroutines.flow`：161
- `com.google.protobuf`：151
- `kotlinx.coroutines`：137
- `com.xtc.message`：119
- `com.xtc.im`：106
- `com.xtc.utils`：99
- `kotlin`：95
- `com.xtc.bigdata`：92
- `com.xtc.httplib`：92
- `kotlin.jvm.internal`：82
- `kotlin.collections`：77
- `a.b.c`：76
- `androidx.appcompat.widget`：75
- `com.google.gson`：73
- `androidx.core.view`：69
- `rx.internal.util`：68
- `androidx.lifecycle`：67
- `androidx.annotation`：57
- `com.xtc.compliance`：56
- `kotlinx.coroutines.internal`：55
- `c.a.a`：53

## 关注类（按名字命中支付/安全/上传/安装/连接等关键词，前 60）
- `androidx.appcompat.widget.ShareActionProvider`
- `androidx.constraintlayout.motion.widget.DesignTool`
- `androidx.core.content.ContentProviderCompat`
- `androidx.core.content.FileProvider`
- `androidx.core.location.LocationCompat`
- `androidx.core.location.LocationKt`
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
- `androidx.lifecycle.ViewModelProviderKt`
- `androidx.loader.content.AsyncTaskLoader`
- `androidx.loader.content.ModernAsyncTask`
- `androidx.recyclerview.widget.AdapterListUpdateCallback`
- `androidx.recyclerview.widget.AsyncDifferConfig`
- `androidx.recyclerview.widget.AsyncListDiffer`
- `androidx.recyclerview.widget.AsyncListUtil`
- `androidx.recyclerview.widget.BatchingListUpdateCallback`
- `androidx.recyclerview.widget.ListUpdateCallback`
- `com.google.gson.internal.PreJava9DateFormatProvider`
- `com.google.gson.reflect.TypeToken`
- `com.google.gson.stream.JsonToken`
- `com.j256.ormlite.sqlcipher.DatabaseEncrypted`
- `com.j256.ormlite.stmt.PreparedUpdate`
- `com.j256.ormlite.stmt.UpdateBuilder`
- `com.j256.ormlite.stmt.mapped.MappedUpdate`
- `com.j256.ormlite.stmt.mapped.MappedUpdateId`
- `com.tencent.mmkv.MMKVContentProvider`
- `com.xtc.bigdata.collector.encapsulation.entity.event.MonitorURLEvent`
- `com.xtc.bigdata.common.utils.AbsAsyncBroadcastReceiver`
- `com.xtc.bigdata.common.utils.ExecutorProvider`
- `com.xtc.bigdata.monitor.anr.ANRMonitor`
- `com.xtc.bigdata.monitor.anr.LooperMonitor`
- `com.xtc.bigdata.monitor.performance.PerfMonitor`
- `com.xtc.bigdata.monitor.receiver.MonitorStartReceiver`
- `com.xtc.database.encrypt.observer.DataUpdateThreadMode`
- `com.xtc.dns.provider.HttpDnsContentProvider`
- `com.xtc.httplib.annotation.NoNeedToken`
- `com.xtc.httplib.annotation.ShutdownLocationAllow`
- `com.xtc.httplib.auth.HttpTokenExpireManager`
- `com.xtc.httplib.bean.EncryptData`
- `com.xtc.httplib.confupdate.ConfUpdatesInfoManager`
- `com.xtc.httplib.confupdate.HttpConfUpdate`
- `com.xtc.httplib.constant.HttpTokenState`
- `com.xtc.httplib.constant.RsaEncryptType`
- `com.xtc.httplib.okhttp.ConfUpdateInterceptor`
- `com.xtc.httplib.okhttp.LogInterceptor`
- `com.xtc.httplib.okhttp.MonitorInterceptor`
- `com.xtc.httplib.okhttp.OnHttpSuccessMonitorListener`
- `com.xtc.httplib.okhttp.ShutdownLocationInterceptor`
- `com.xtc.httplib.rxadapter.HttpTokenExpireException`
- `com.xtc.httplib.util.DesEncryptUtil`
- `com.xtc.im.core.common.request.EncryptWapper`

