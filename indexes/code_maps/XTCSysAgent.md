# CODE_MAP · XTCSysAgent

- 包名：`com.xtc.systemagent`
- 版本：`2.4.27.AW_SysAgent_J99_G97de394` ｜ 应用名：systemAgent
- 源码目录：`sys/XTCSysAgent/sources`
- java 文件数：2500

## 入口 / 组件
- LAUNCHER Activity：无（系统服务型/无界面，或静态注册被剥离）

### activity（1）
- 导出：0，其中无权限保护：0
- `com.xtc.systemagent.activity.LocalFetchSecretActivity`

### service（4）
- 导出：1，其中无权限保护：1
- `com.xtc.bigdata.collector.exception.CrashIntentService`
- `com.xtc.systemagent.service.CheckService` [exported]
- `com.xtc.systemagent.service.SysImService`
- `com.xtc.systemagent.service.LogStrategyService`

### receiver（9）
- 导出：9，其中无权限保护：9
- `com.xtc.bigdata.monitor.receiver.MonitorStartReceiver` [exported] actions=watchdogs
- `com.xtc.systemagent.receiver.AdspDumpReceiver` [exported] actions=end
- `com.xtc.systemagent.receiver.ModemDumpReceiver` [exported] actions=end
- `com.xtc.systemagent.receiver.SecretCodeReceiver` [exported] actions=SECRET_CODE
- `com.xtc.systemagent.receiver.AdbBroadcastReceiver` [exported] actions=START_BATTERY_MONITOR
- `com.xtc.systemagent.receiver.SystemCallFailureReceiver` [exported] actions=REPORT_CALL_FAIL_ACTION
- `com.xtc.systemagent.receiver.ImDataReceiver` [exported] actions=data
- `com.xtc.systemagent.receiver.PushDataReceiver` [exported] actions=push
- `com.xtc.systemagent.receiver.BootBroadcastReceiver` [exported] actions=BOOT_COMPLETED

### provider（1）
- 导出：1，其中无权限保护：1
- `com.xtc.dns.provider.HttpDnsContentProvider` [exported]

## 包结构（Top 25）
- `com.fasterxml.jackson`：491
- `android.support.v4`：440
- `rx.internal.operators`：163
- `com.j256.ormlite`：159
- `android.support.v7`：141
- `com.xtc.im`：98
- `com.xtc.bigdata`：87
- `com.xtc.systemagent`：86
- `com.xtc.utils`：78
- `rx.internal.util`：68
- `com.google.gson`：63
- `android.support.annotation`：51
- `com.qiniu.android`：44
- `com.xtc.httplib`：43
- `com.xtc.dns`：37
- `okhttp3`：36
- `okio`：28
- `rx.b`：27
- `retrofit2.http`：24
- `retrofit2`：22
- `com.xtc.system`：20
- `android.support.graphics`：15
- `com.xtc.database`：15
- `rx`：15
- `com.xtc.log`：14

## 关注类（按名字命中支付/安全/上传/安装/连接等关键词，前 60）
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
- `android.support.v7.widget.ShareActionProvider`
- `com.fasterxml.jackson.annotation.JsonRootName`
- `com.fasterxml.jackson.core.JsonLocation`
- `com.fasterxml.jackson.core.JsonToken`
- `com.fasterxml.jackson.databind.deser.impl.NullProvider`
- `com.fasterxml.jackson.databind.deser.std.TokenBufferDeserializer`
- `com.fasterxml.jackson.databind.ser.DefaultSerializerProvider`
- `com.fasterxml.jackson.databind.ser.impl.SimpleFilterProvider`
- `com.fasterxml.jackson.databind.ser.std.InetSocketAddressSerializer`
- `com.fasterxml.jackson.databind.ser.std.TokenBufferSerializer`
- `com.fasterxml.jackson.databind.util.RootNameLookup`
- `com.google.gson.reflect.TypeToken`
- `com.google.gson.stream.JsonToken`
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
- `com.xtc.bigdata.collector.encapsulation.entity.event.MonitorURLEvent`
- `com.xtc.bigdata.monitor.anr.ANRMonitor`
- `com.xtc.bigdata.monitor.anr.LooperMonitor`
- `com.xtc.bigdata.monitor.performance.PerfMonitor`
- `com.xtc.bigdata.monitor.receiver.MonitorStartReceiver`
- `com.xtc.dns.provider.HttpDnsContentProvider`
- `com.xtc.httplib.confupdate.ConfUpdatesInfoManager`
- `com.xtc.httplib.confupdate.HttpConfUpdate`

